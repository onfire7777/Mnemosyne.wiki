# Deployment and Infrastructure

Mnemosyne ships as a single process (`mneme` CLI, `mneme-mcp` server) and scales by attaching optional services. Everything under `infra/` exists to produce **production-parity evidence** — real OIDC, real KMS, real provenance — captured by a fail-closed, two-stage release gate, not merely to "run the app." See [[Configuration]] for the full flag surface and [[Roadmap and Status]] for how this evidence closes the last ~18%.

## Container topology

```mermaid
flowchart TB
    subgraph host["Operator host"]
        APP["mneme / mneme-mcp (python 3.12+)"]
    end
    subgraph base["docker-compose.yml"]
        PG[("postgres · pgvector/pgvector:pg16<br/>host 54329 → container 5432<br/>vol mnemosyne-postgres<br/>auto-loads sql/schema.sql")]
    end
    subgraph prov["infra/docker-compose.providers.yml"]
        KC["keycloak:25.0<br/>host 8089 → container 8080<br/>(health 9000)"]
        VA["vault:1.17<br/>host 8211 → container 8200"]
        C2["c2pa helper<br/>(profile: c2pa, no ports)"]
    end
    subgraph svc["services/embedding"]
        EMB["app.py<br/>POST /embed · POST /rerank · GET /health<br/>host 8000"]
    end
    APP --> PG
    APP --> EMB
    APP -. OIDC/JWKS .-> KC
    APP -. KMS/transit .-> VA
    APP -. exec c2patool .-> C2
```

> **Port reminder:** every provider port is deliberately offset from its upstream default. Vault's host port is **8211**; `:8200` is only the in-container listen address. Keycloak is on **8089**; `:8080`/`:9000` are container-internal. Postgres is on **54329** (→ `5432`).

## Base stack — PostgreSQL (`docker-compose.yml`)

```bash
docker compose up -d postgres
export MNEMOSYNE_POSTGRES_DSN=postgresql://mnemosyne:mnemosyne-local-dev@127.0.0.1:54329/mnemosyne
```

| Property | Value |
|---|---|
| Image | `pgvector/pgvector:pg16` (dev-compose image; the engine pins no PG version) |
| DB / user / password | `mnemosyne` / `mnemosyne` / `mnemosyne-local-dev` |
| Port | host **54329** → container **5432** |
| Volume | `mnemosyne-postgres` → `/var/lib/postgresql/data` |
| Schema bootstrap | `sql/schema.sql` mounted read-only at `/docker-entrypoint-initdb.d/001-schema.sql`, loaded on first start |
| Healthcheck | `pg_isready -U mnemosyne -d mnemosyne` (5s interval, 10 retries) |

On first start the schema creates extensions `pgcrypto` + `vector`, all **24** tables (`tenants`, `branches`, `evidence`, `entities`, `entity_aliases`, `relations`, `assertions`, `justifications`, `preferences`, `contradictions`, `procedures`, `lessons`, `trajectories`, `user_latent`, `self_model`, `runtime_jobs`, `runtime_state`, `audit_log`, …), the HNSW index on `evidence.embedding` (`vector_cosine_ops`, `VECTOR(1024)`), and per-tenant RLS via `mnemosyne_current_tenant()` (every table except the `tenants` registry, which has no `tenant_id`). `VECTOR(1024)` is the production embedding dimension; the in-process local fallback embedder is unrelated (BLAKE2b, 256-d). See [[Data Model]] for the full schema.

## Provider stack (`infra/docker-compose.providers.yml`)

Three real services satisfy FR-7 / FR-9 (OIDC), KMS (object-key), and FR-19 (provenance). Compose project name is `mnemosyne-providers`.

| Service | Image | Ports (host → container) | Profile | Mnemosyne contract |
|---|---|---|---|---|
| **keycloak** | `quay.io/keycloak/keycloak:25.0` | `8089 → 8080` (health `9000`, internal) | default | `OidcJwtVerifier` / `session-exchange` / `idp-jwks-live-check` — real RS256 ID tokens + JWKS |
| **vault** | `hashicorp/vault:1.17` | `8211 → 8200` | default | `CommandKeyManager` object-key provider — transit wrap / unwrap / rotate / shred (crypto-erase) |
| **c2pa** | `mnemosyne-c2patool:local` (built from `infra/c2pa/Dockerfile`) | **none** (exec-only) | `c2pa` | `C2paToolVerifier` — real C2PA manifest signing + verification with a test cert root |

**Bring up the stack:**

```bash
./infra/scripts/up.sh          # starts keycloak + vault, builds + starts the c2pa helper (--profile c2pa)
# or manually:
docker compose -f infra/docker-compose.providers.yml up -d keycloak vault
docker compose -f infra/docker-compose.providers.yml --profile c2pa up -d --build c2pa
```

> **The `c2pa` service is profile-gated.** A plain `docker compose -f infra/docker-compose.providers.yml up -d` starts **only keycloak + vault** — c2pa is intentionally skipped unless you pass `--profile c2pa`. `up.sh` always passes it. The c2pa container is a long-running helper (`command: ["tail", "-f", "/dev/null"]`), not a one-shot build step: `setup-c2pa.sh` execs into it repeatedly to mint certs and sign assets.

### Keycloak — real OIDC / JWKS

- `start-dev` mode; admin **`admin` / `admin`** (`KC_BOOTSTRAP_ADMIN_USERNAME` / `KC_BOOTSTRAP_ADMIN_PASSWORD`); `KC_HEALTH_ENABLED=true` exposes `/health/ready` on the management port **9000**.
- Realm **`mnemosyne`**; JWKS at `/realms/mnemosyne/protocol/openid-connect/certs`; tokens signed **RS256**.
- Confidential client **`mnemosyne-cli`** (direct-access grant, so scripts mint ID tokens without a browser).
- Seeded users: **`agent-a`** (`mnemosyne_role=agent`, trust tier **3** = `NORMAL`) and **`analyst-a`** (`mnemosyne_role=operator`, trust tier **0** = most-trusted/operator). `TrustTier` is the 0–5 `IntEnum` ladder (0 most trusted → 5 untrusted; `NORMAL=3` is the default).
- Protocol mappers emit exactly the verifier's default claims: `tenant_id`, `sub`, `mnemosyne_role`, `mnemosyne_source_trust_tier`, `jti` (→ Mnemosyne `session_id`), plus `aud=mnemosyne`.
- Dev mode serves JWKS over **http**, so the generated env sets `MNEMOSYNE_IDP_ALLOW_INSECURE_JWKS_URL=1`; production uses the HTTPS issuer and drops that flag.

### Vault — real KMS via the transit engine

- Dev mode; root token **`mnemosyne-dev-root`** (`VAULT_DEV_ROOT_TOKEN_ID`); listens on `0.0.0.0:8200` inside the container, published on host **8211**; `cap_add: IPC_LOCK`.
- `setup-vault.sh` enables the **transit** engine, creates KEK **`mnemosyne-objects`** (`deletion_allowed=true`), installs least-privilege policy **`mnemosyne-transit`** (`vault/mnemosyne-transit-policy.hcl`), and mints a scoped 24h token.
- The command-backed provider (`vault/vault-object-key-provider.py`) implements `mnemosyne.storage.CommandKeyManager`. Each object gets its own transit key; only Vault ciphertext rests on disk (`vault/out/wrapped-keys/`). Crypto-shred deletes the per-object KEK, making the wrapped DEK permanently unrecoverable.

| Action | Vault operation | Response |
|---|---|---|
| `get_or_create_key` | generate a 32-byte DEK, **wrap** under a per-object transit key | `{"key":"<b64-32>"}` |
| `get_key` | **unwrap** the stored ciphertext | `{"key":"<b64-32>"}` |
| `has_key` | check sidecar + transit key existence | `{"exists":true\|false}` |
| `shred_key` | **delete** the per-object transit key (crypto-erase) | `{"shredded":true\|false}` |
| `rotate` | advance transit key version + rewrap | `{"rotated":true,…}` |

### c2patool — real C2PA provenance

- `infra/c2pa/Dockerfile` is a two-stage build: `FROM rust:1.81-slim-bookworm` compiles a **pinned** `c2patool` (`ARG C2PATOOL_VERSION=0.9.12`, `cargo install --locked`, `OPENSSL_NO_VENDOR=1`), then drops to `debian:bookworm-slim` with `openssl`/`jq`/`python3`. First build needs network plus a working Rust/OpenSSL toolchain.
- `setup-c2pa.sh` generates a test certificate **root** + leaf, signs a deterministic test asset, and writes the trust policy. `up.sh` normally builds the image; `setup-c2pa.sh` builds it only as a fallback.
- `c2pa-verify-host.sh` (what `MNEMOSYNE_C2PA_TOOL` points at) runs the real c2patool, then enriches the report (`c2pa-enrich.py`) with the asset SHA-256 and trust-root DER SHA-256 so it binds to the Mnemosyne contract. Trust decisions are made by `mnemosyne.provenance.ProvenanceTrustPolicy`; the hermetic proof is `tests/completion/provenance/test_c2pa_infra_trust_policy.py` (no Docker required). See [[Security Privacy and Provenance]].

### Lifecycle scripts (`infra/scripts/`)

| Script | Purpose |
|---|---|
| `up.sh` / `down.sh` | Bring the provider stack up (keycloak + vault + c2pa helper) / down (`--volumes` for full reset) |
| `setup-all.sh` | Idempotently seed all three providers (keycloak → vault → c2pa) |
| `setup-keycloak.sh` | Import realm `mnemosyne`, client, users, claim mappers → `keycloak/out/oidc.env` |
| `setup-vault.sh` | Enable transit, create KEK `mnemosyne-objects`, install policy `mnemosyne-transit` → `vault/out/vault.env` |
| `setup-c2pa.sh` | Build image (fallback), generate test cert root/leaf, sign a deterministic asset → `c2pa/out/provenance.env` |
| `keycloak-token.sh` | Mint a fresh OIDC ID token on demand |
| `render-production-soak-manifest.sh` | Render a production soak manifest from `infra/templates/` (fail-closed; see below) |
| `capture-local-evidence.sh` | **Scoped local** evidence into `/tmp/…`; runs `release-audit --allow-provider-local` — **NOT** production parity |
| `capture-production-evidence.sh` | **Fail-closed production** runner; `release-audit --require-production-validated --require-provider-forbid-local` |

### Validation (`infra/validate/`)

`validate-all.sh` runs health + JWKS fetch + Vault transit round-trip + C2PA verify. `validate-keycloak.sh` / `validate-vault.sh` / `validate-c2pa.sh` are the per-provider checks, each including a fail-closed negative test (wrong audience rejected; tampered asset quarantined; key unrecoverable after shred).

## Embedding & reranker service (`services/embedding/`)

A standalone HTTP service implementing the exact contract Mnemosyne's `HttpEmbeddingProvider` / `HttpReranker` adapters speak (`src/mnemosyne/retrieval.py`). FastAPI + uvicorn when installed, otherwise the identical routes on the stdlib `http.server` — so it runs with **zero third-party dependencies**.

```bash
# Zero-dependency deterministic fallback (no torch needed):
EMBEDDING_SERVICE_FORCE_FALLBACK=1 python services/embedding/app.py   # → http://127.0.0.1:8000
```

| Route | Request | Response |
|---|---|---|
| `POST /embed` | `{"input": "<text>"}` or batch `{"input": ["t1","t2"]}`; optional `model` | `{"embedding":[…],"model","dimensions"}` (single) or OpenAI-style `{"data":[{"index","embedding"}],"model"}` (batch) |
| `POST /rerank` | `{"query","documents":[…]}`; optional `top_n`, `model` | `{"results":[{"index","score"}],"model"}` |
| `GET /health` | — | `{"status":"ok","embedding":{…},"reranker":{…}}` |

**Backends.** The real path uses **sentence-transformers / torch**: embeddings via `SentenceTransformer` (default `BAAI/bge-small-en-v1.5`, 384-dim, projected to 1024 by a seeded random projection), reranking via `CrossEncoder` (`cross-encoder/ms-marco-MiniLM-L-6-v2`). The fallback path is a contract-correct deterministic encoder producing dense non-zero 1024-dim vectors and a lexical-overlap reranker — the adapter contract still passes offline. (This service-side fallback is distinct from the engine's in-process BLAKE2b/256-d fallback embedder; it always emits the configured `EMBEDDING_SERVICE_DIMS`, default 1024.)

| Env var | Default | Purpose |
|---|---|---|
| `EMBEDDING_SERVICE_DIMS` | `1024` | Output dimension (must match `VECTOR(1024)`) |
| `EMBEDDING_SERVICE_MODEL` | `BAAI/bge-small-en-v1.5` | Real embedding model |
| `RERANKER_SERVICE_MODEL` | `cross-encoder/ms-marco-MiniLM-L-6-v2` | Real cross-encoder reranker |
| `EMBEDDING_SERVICE_HOST` / `EMBEDDING_SERVICE_PORT` | `127.0.0.1` / `8000` | Bind address |
| `EMBEDDING_SERVICE_FORCE_FALLBACK` | unset | Force the deterministic fallback even if torch is importable |

Supporting files: `serve_instrumented.py` (metrics), `Dockerfile` (packaging), and **`selftest.py`** — which boots the service on a free port and drives the *real* Mnemosyne `HttpEmbeddingProvider` / `HttpReranker` adapters end-to-end (reproducing `provider-check` offline), falling back to raw-JSON shape checks only if `mnemosyne` is not importable.

```bash
python -m mnemosyne.cli \
  --embedding-provider http --embedding-url http://127.0.0.1:8000/embed \
  --reranker-provider  http --reranker-url  http://127.0.0.1:8000/rerank  <cmd>
```

## Production lexical / graph backends

Default retrieval uses native Postgres FTS + recursive PPR. For scale, route through shell-free command adapters (`CommandLexicalRetriever`, `CommandGraphRetriever`) while keeping the native path as fallback. Only the **provider** is an enforced enum (`postgres` | `command`); the **backend** strings are free-form metadata labels (defaults below), so `paradedb-bm25` / `apache-age` are illustrative operator tags, not defined identifiers.

| Flag | Choices / default | Meaning |
|---|---|---|
| `--lexical-provider` | `postgres` \| `command` (default `postgres`) | Enforced enum |
| `--lexical-command` | path | Adapter the `command` provider execs |
| `--lexical-backend` | free-form (default `postgres-fts`) | Metadata label, e.g. operator-chosen `paradedb-bm25` |
| `--graph-provider` | `postgres` \| `command` (default `postgres`) | Enforced enum |
| `--graph-command` | path | Adapter the `command` provider execs |
| `--graph-backend` | free-form (default `postgres-recursive-ppr`) | Metadata label, e.g. operator-chosen `apache-age` |

All command adapters are shell-free: JSON on stdin, JSON on stdout, no secret-bearing argv. See [[Engine Internals]].

## Provider smoke-check before traffic

```bash
python -m mnemosyne.cli provider-check --provider-manifest ./providers.json
```

`provider-check` exits nonzero if any required provider contract fails. The canonical required set is `PRODUCTION_RELEASE_REQUIRED_PROVIDER_CHECKS` — **15 keys**:

| | | |
|---|---|---|
| `embedding` | `reranker` | `retrieval_backends` |
| `media_extractor` | `media_embedding` | `object_key_manager` |
| `parametric` | `candidate_extractor` | `summarizer` |
| `entity_resolver` | `lesson_distiller` | `skill_inducer` |
| `oidc` | `session_secret` | `residency_policy` |

> Note: `media_extractor` and `media_embedding` are **two separate keys**; OIDC is checked under `oidc` (not a "JWKS" key); authz-policy is **not** a provider-check key — it is verified by the `idp-authz-policy-check` / `idp-authz-policy-rollout-check` commands, not `provider-check`.

## Two-stage production release gate

Mnemosyne separates *"the code is correct"* from *"this deployment is correctly wired against real infrastructure."*

```mermaid
flowchart LR
    RENDER["render-production-soak-manifest.sh<br/>(fail-closed; rejects placeholders,<br/>secret-bearing options, non-prod scope)"] --> SOAK
    SOAK["deployment-soak<br/>--soak-manifest …<br/>--evidence-dir …"] --> AUDIT["release-audit<br/>--evidence-manifest …<br/>--require-production-validated<br/>--require-provider-forbid-local"]
    AUDIT --> VERIFY["production-evidence-verify<br/>(offline custody recheck)"]
    VERIFY --> SIGN["release sign-off"]
```

**1. `deployment-soak`** runs an **allowlisted** manifest of preflights (`DEPLOYMENT_SOAK_COMMANDS`, **29 commands**) via shell-free subprocesses, parses their JSON, omits args, and fails closed on required-check failures, timeouts, non-JSON output, or any command outside the allowlist. (This is the larger set; the release-audit profile below is **one smaller** — 28 — because it drops the legacy `mcp-sse-soak` entry.)

| | | | |
|---|---|---|---|
| `belief-revision-check` | `auth-ops-check` | `calibration-tune` | `forgetting-policy-check` |
| `hosted-llm-check` | `policy-ops-check` | `privacy-ops-check` | `provenance-ops-check` |
| `provenance-trust-check` | `provider-check` | `retrieval-ops-check` | `idp-jwks-live-check` |
| `idp-authz-policy-rollout-check` | `tls-cert-check` | `tls-lifecycle-ops-check` | `tls-rotation-plan-check` |
| `mcp-http-soak` | `mcp-ops-check` | `mcp-streamable-http-soak` | `mcp-sse-soak` |
| `consolidation-ops-check` | `multimodal-ops-check` | `ops-dashboard-check` | `parametric-trainer-check` |
| `worker-ops-check` | `worker-run` | `projection-recompute-once` | `gate-suite-check` |
| `ops-report` | | | |

**2. `release-audit`** requires the **frozen production command profile** (`PRODUCTION_RELEASE_REQUIRED_COMMANDS`, a **28**-command tuple enforced exactly — no missing, duplicate, or unknown commands), the 15 provider subchecks above, **non-local** retrieval/provider evidence, redaction flags, and an optional expected fingerprint before marking a bundle release-ready. This tuple is the soak allowlist minus `mcp-sse-soak` (legacy SSE is still soaked but not required for sign-off).

**Evidence custody.** The deployment evidence manifest binds report/check artifacts with **SHA-256 digests**; `release-audit` verifies those digests, rejects any artifact path resolving outside the bundle, and confirms retained check JSON matches the audited report. The production wrapper also snapshots manifest-referenced input artifacts under `OUT_ROOT/input-artifacts/`, records per-file size/SHA-256 metadata, and rewrites the copied operator manifest to those staged paths. A successful capture writes `bundle-manifest.json` (per-artifact hashes) and surfaces its `bundle_fingerprint` in `summary.json` as the chain-of-custody record.

**3. `production-evidence-verify`** (offline) rechecks a completed bundle's custody metadata, `redaction-scan.json`, staged input artifact metadata, every retained artifact hash/size, the captured `release-audit.json`, and a fresh offline **replay** of `release-audit` against `evidence/manifest.json` — **without contacting production or rerunning the soak**. It cannot flip a strict-audit row to Done unless the bundle was originally captured against deployed infrastructure.

### Local vs. production capture (do not conflate)

| Runner | Audit invocation | Output | Parity claim |
|---|---|---|---|
| `capture-local-evidence.sh` | `release-audit --allow-provider-local` | timestamped `/tmp/mnemosyne-tierb-local-evidence-*` | **Setup proof only.** Validates Keycloak/Vault/retrieval-metadata/C2PA mechanics; does **not** prove live ParadeDB/AGE/pgvector or claim production validation. |
| `capture-production-evidence.sh` | `release-audit --require-production-validated --require-provider-forbid-local` | absolute external custody path (new/empty) | **Tier-B production parity.** Requires an operator-asserted, production-scoped manifest. |

The renderer/wrapper is fail-closed: it rejects unresolved `MNEMOSYNE_PROD_*` placeholders (filled outside the repo from `infra/templates/production-render.env.example`), secret-bearing CLI options (`--idp-token`, `--session-secret`, `--auth-token`, `--password`), high-confidence secret material, repo-local or non-empty output roots, missing/symlinked/unscanned input artifacts, and any manifest not asserting `validation_scope.production_validated=true` / `target_environment="production"` / `operator_asserted=true`. Accepted input artifacts are copied to immutable staged snapshots before capture. Put secrets in env vars, files, or command-backed providers — never in manifest `args`.

### Subsystem ops-checks

Ten subsystem checks validate **redacted** evidence bundles (no raw tokens/keys/PII) and are members of the deployment-soak allowlist:

`auth-ops-check`, `mcp-ops-check`, `retrieval-ops-check`, `privacy-ops-check`, `provenance-ops-check`, `consolidation-ops-check`, `multimodal-ops-check`, `worker-ops-check`, `tls-lifecycle-ops-check`, `ops-dashboard-check`.

> See [[Operations and Production Preflight]] for the operator runbook, `infra/README.md` / `infra/PRODUCTION-EVIDENCE.md` for the repository source files, and **[[Roadmap and Status]]** for how these Tier-B checks close the last ~18%.

## Container hygiene

`tests/test_infra_docker_context_hygiene.py` and `tests/test_infra_script_hardening.py` enforce `.dockerignore` / `infra/.gitignore` discipline and shell-free, hardened infra scripts, so build contexts never leak secrets or evidence outputs. All generated material (certs, keys, tokens, wrapped DEKs) lands under `*/out/` directories that are git-ignored. See [[Development Guide]].

## Related pages

- [[Configuration]] — every flag and env var referenced above
- [[Security Privacy and Provenance]] — OIDC sessions, KMS crypto-erase, C2PA trust policy
- [[Background Jobs and Lifecycle]] — `consolidate`, `calibrate`, `projection_recompute`, and the other job kinds the ops-checks exercise
- [[MCP Server and Tools]] — `mcp-http-soak` / `mcp-streamable-http-soak` / `mcp-sse-soak` transports
- [[CLI Reference]] — `deployment-soak`, `release-audit`, `provider-check`, `production-evidence-verify`
- [[Roadmap and Status]] — Tier-B evidence and the path to 100%
