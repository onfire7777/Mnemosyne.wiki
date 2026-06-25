# Deployment & Infrastructure

Mnemosyne runs as a single process and scales by adding optional services. Everything in `infra/` exists to produce **production-parity evidence** — real OIDC, real KMS, real provenance — not just to "run the app."

## Container topology

```mermaid
flowchart TB
    subgraph host["Operator host"]
        APP["mneme / mneme-mcp (python)"]
    end
    subgraph base["docker-compose.yml"]
        PG[("postgres · pgvector/pgvector:pg16<br/>:54329→5432<br/>vol mnemosyne-postgres<br/>auto-loads sql/schema.sql")]
    end
    subgraph prov["infra/docker-compose.providers.yml"]
        KC["keycloak 25.0 · :8089"]
        VA["vault · :8200"]
        C2["c2pa builder (c2patool)"]
    end
    subgraph svc["services/embedding"]
        EMB["app.py · /embed /rerank /health · :8000"]
    end
    APP --> PG
    APP --> EMB
    APP -. OIDC .-> KC
    APP -. KMS .-> VA
    APP -. verify .-> C2
```

## Base stack — PostgreSQL (`docker-compose.yml`)

```bash
docker compose up -d postgres
```

- Image `pgvector/pgvector:pg16`; DB/user/password `mnemosyne` / `mnemosyne` / `mnemosyne-local-dev`.
- Host port **54329 → 5432**; persistent volume `mnemosyne-postgres`.
- `sql/schema.sql` mounts to `/docker-entrypoint-initdb.d/001-schema.sql` and loads on first start (creates `pgcrypto` + `vector`, all tables, the HNSW index, and RLS).
- Healthcheck: `pg_isready -U mnemosyne -d mnemosyne`.

```bash
export MNEMOSYNE_POSTGRES_DSN=postgresql://mnemosyne:mnemosyne-local-dev@127.0.0.1:54329/mnemosyne
```

## Provider stack (`infra/docker-compose.providers.yml`)

Three real services satisfy FR-7 (OIDC), FR-9 (KMS), FR-19 (provenance):

| Service | Image | Port | Mnemosyne contract |
|---|---|---|---|
| **keycloak** | `quay.io/keycloak/keycloak:25.0` | `8089:8080` | `session-exchange` + `idp-jwks-live-check`; realm `mnemosyne`, JWKS at `/realms/mnemosyne/protocol/openid-connect/certs`; claims `tenant_id`, `sub`, `mnemosyne_role`, `mnemosyne_source_trust_tier`, `jti` |
| **vault** | `hashicorp/vault` | `8200:8200` | `CommandKeyManager` / object-key provider — transit wrap/unwrap/rotate/shred (crypto-erase) |
| **c2pa** (builder) | custom `Dockerfile` (builds `c2patool` from crates.io) | internal | `C2paToolVerifier` — media provenance chain |

### Lifecycle scripts (`infra/scripts/`)
| Script | Purpose |
|---|---|
| `up.sh` / `down.sh` | Bring the provider stack up / down |
| `setup-all.sh` | Idempotently seed all three providers |
| `setup-keycloak.sh` | Seed realm `mnemosyne`, clients, claim mappers |
| `setup-vault.sh` | Enable transit engine + `mnemosyne-transit-policy.hcl` |
| `setup-c2pa.sh` | Build image, generate test cert root/leaf, sign a deterministic test asset |
| `keycloak-token.sh` | Fetch an OIDC token for testing |
| `render-production-soak-manifest.sh` | Render a soak manifest from `infra/templates/` |
| `capture-local-evidence.sh` / `capture-production-evidence.sh` | Capture redacted evidence bundles |

### Validation (`infra/validate/`)
`validate-all.sh` runs health + JWKS fetch + Vault transit round-trip + C2PA verify; `validate-{keycloak,vault,c2pa}.sh` are the per-provider checks.

## Embedding & reranker service (`services/embedding/`)

A standalone HTTP service providing `POST /embed`, `POST /rerank`, `GET /health`.

```bash
# zero-dependency deterministic fallback (no torch needed)
EMBEDDING_SERVICE_FORCE_FALLBACK=1 python services/embedding/app.py
# → http://127.0.0.1:8000
```

- Optional real model backend (lazy; needs `torch`/`transformers` from `requirements.txt`).
- A deterministic fallback encoder makes it runnable offline and in CI.
- `serve_instrumented.py` adds metrics; `selftest.py` validates the contract; `Dockerfile` packages it.
- Point Mnemosyne at it with `--embedding-provider http --embedding-url …` and `--reranker-provider http --reranker-url …`.

## Production lexical/graph backends

Default retrieval uses native Postgres FTS + recursive PPR. For scale, route through shell-free command adapters while keeping the native path as fallback:

```bash
--lexical-provider command --lexical-command <adapter> --lexical-backend paradedb-bm25
--graph-provider   command --graph-command   <adapter> --graph-backend apache-age
```

## Provider smoke-check before traffic

```bash
python -m mnemosyne.cli provider-check --provider-manifest ./providers.json
```
Exits nonzero if any required embedding, reranker, media, object-key/KMS, parametric, candidate-extractor, summarizer, entity-resolver, lesson-distiller, skill-inducer, OIDC/JWKS, authz-policy, session-secret, or residency contract fails.

## Two-stage production release gate

Mnemosyne separates *"the code is correct"* from *"this deployment is correctly wired against real infrastructure"*:

```mermaid
flowchart LR
    SOAK["deployment-soak<br/>--soak-manifest ./deployment-soak.json<br/>--evidence-dir ./soak-evidence"] --> AUDIT["release-audit<br/>--evidence-manifest ./soak-evidence/manifest.json<br/>--require-production-validated"]
    AUDIT --> SIGN["v1.0 sign-off"]
```

1. **`deployment-soak`** runs an **allowlisted** manifest of preflights (`provider-check`, `idp-jwks-live-check`, `tls-cert-check`, `tls-lifecycle-ops-check`, `mcp-http-soak`, `mcp-sse-soak`, `worker-run`, `worker-ops-check`) via shell-free subprocesses, parses their JSON, omits arguments, and fails closed on required-check failures, timeouts, non-JSON, or disallowed commands.
2. **`release-audit`** requires the production command profile, provider subchecks, **non-local** retrieval/provider evidence, redaction flags, and an optional expected fingerprint before marking a bundle release-ready.

Subsystem evidence bundles validated by dedicated checks: `auth-ops-check`, `mcp-ops-check`, `retrieval-ops-check`, `privacy-ops-check`, `provenance-ops-check`, `consolidation-ops-check`, `multimodal-ops-check`, `worker-ops-check`, `tls-lifecycle-ops-check`, `ops-dashboard-check`. All operate on **redacted** evidence (no raw tokens/keys/PII).

> See `infra/README.md` and `infra/PRODUCTION-EVIDENCE.md` for the operator runbook, and **[[Roadmap and Status]]** for how these Tier-B checks close the last ~18 %.

## Container hygiene

`tests/test_infra_docker_context_hygiene.py` and `tests/test_infra_script_hardening.py` enforce `.dockerignore`/`infra/.gitignore` discipline and shell-free, hardened infra scripts so build contexts never leak secrets or evidence outputs.
