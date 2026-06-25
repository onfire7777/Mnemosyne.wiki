# Configuration

Mnemosyne is configured through **CLI flags**, **environment variables**, and a small set of **committed policy files** — but every runtime value is resolved through a fixed precedence in which **immutable safety rails (§31) always win** and a human override always beats a machine-tuned one. Behavior is **local-first**: every provider has a deterministic local fallback, so an unset variable degrades gracefully — except where a *configured* remote provider must **fail closed** rather than silently fall back.

> **Two prefixes, not one.** Almost every variable is `MNEMOSYNE_*`, but the single most important runtime switch — the backend selector — is `MNEME_BACKEND` (no `SYNE`). A `grep` for `MNEMOSYNE_*` alone will miss it. See [Core / backend (topology)](#core--backend-topology).

---

## Resolution precedence

The authoritative model lives in `CONFIG-DRIFT-CHECKS.md` (§ Precedence). To resolve a **tunable** value, layers are consulted **most-authoritative first**, and a higher layer **rejects** (does not merge) any lower layer that would breach it:

| # | Layer | Role | Source |
|---|-------|------|--------|
| 1 | **Immutable rails (§31)** | Hard ceiling/floor. A value that would exceed a rail is *refused*, not clamped or merged. | Rail definitions in `policy.py` / `security.py`; the refusal predicate `within_invariant_rails(...)` in `self_optimization.py`. |
| 2 | **Operator / committed config + explicit CLI flags** | "Human always wins" (§4, principle 12) — a human override beats any machine-written value. | Repo config, `--flags` |
| 3 | **Explicit environment** | Connection/secret **injection** only (e.g. `MNEMOSYNE_POSTGRES_DSN`). Not a generic config tier. | `MNEMOSYNE_*` env |
| 4 | **Cold-loop tuned value** | Machine-written tunable adjustment; applied **only if within rails** and not contradicted above. | `self_optimization.py` |
| 5 | **Shipped default** | `local` backend + bundled defaults. | `cli.py`, `providers/__init__.py` |

Two **orthogonal axes** sit beside this stack:

- **Topology** — `--backend` / `MNEME_BACKEND` selects the *expectation set* (`local` vs `postgres`) **before** any value resolves; it does not "win" a value contest.
- **User-model preference precedence** — explicit-beats-inferred (§14 FR-5) governs *memory content*, not environment config; named here only to keep the two systems unconflated.

### What `drift-baseline.toml` actually is

`config/drift-baseline.toml` is **not** the runtime "declared default" source. It is the **expected-shape mirror** the drift test compares the running code surface against. Its own header states it records the *shape* of configuration and "does NOT define rail/guardrail VALUES, tuning ranges, or schemas" — those stay in `policy.py` / `security.py` and the blueprint (§19, §31, §23.5). It *does* pin numeric rail values and tunable **defaults** so the test can detect an un-mirrored change.

`tests/test_config_drift.py` enforces the mirror. Its assertions cover: rail-name and security-rail mirroring, numeric rail **values**, tunable-name and tunable-**default** mirroring (within rails), the authority contract, reward-external-only, schema-table presence (no undocumented stores), and exactly **one** env override — `test_backend_env_overrides_default`, which exercises `topology.backend_env` (= `MNEME_BACKEND`). It does **not** assert general flag-vs-env precedence. The checklist + CI mapping is in `CONFIG-DRIFT-CHECKS.md`.

```mermaid
flowchart TD
    R["1 · Immutable rails §31<br/>(reject if breached)"]
    O["2 · Operator config +<br/>explicit CLI flags"]
    E["3 · Explicit env<br/>(connection / secret injection)"]
    C["4 · Cold-loop tuned value<br/>(only if within rails)"]
    D["5 · Shipped default<br/>(local backend + bundled)"]
    R --> O --> E --> C --> D
    B["Topology axis<br/>(--backend / MNEME_BACKEND)"] -.->|"selects expectation set first"| R
```

### Notation

Throughout the tables, a leading-underscore suffix (`_URL`, `_TIMEOUT`, `_REQUIRE_SESSION`) is shorthand for the full variable formed by prepending the row's **family stem**. The stem is the group name *minus* the `_PROVIDER` suffix — `_PROVIDER` is itself one of the sibling suffixes, not a prefix the others hang off. So in the `MNEMOSYNE_EMBEDDING_PROVIDER · _URL · _MODEL · _DIMS · _API_KEY` row, the stem is `MNEMOSYNE_EMBEDDING_`, and `_URL` means **`MNEMOSYNE_EMBEDDING_URL`** (not `MNEMOSYNE_EMBEDDING_PROVIDER_URL`, which does not exist). The same rule applies to the reranker, lexical, graph, media, consolidation-provider, object-key, and session families. Where ambiguity is possible (e.g. the MCP SDK streamable family), the full names are spelled out.

---

## Core / backend (topology)

The backend is chosen by `--backend {local,postgres}`, whose default comes from `default_backend()` = `os.environ.get("MNEME_BACKEND", "local")` (`cli.py:222`). The DSN is **necessary but not sufficient** for Postgres: `--backend postgres` with no DSN raises `SystemExit("--backend postgres requires --postgres-dsn or MNEMOSYNE_POSTGRES_DSN.")` (in `load_runtime_state`, `cli.py:602`).

| Variable / flag | Default | Purpose |
|---|---|---|
| `--backend {local,postgres}` / `MNEME_BACKEND` | `local` | **Topology selector.** Chooses single-binary JSON state vs multi-tenant RLS Postgres. |
| `--postgres-dsn` / `MNEMOSYNE_POSTGRES_DSN` | *(unset)* | **Supplies** the Postgres connection string. Does not by itself select the backend. |
| `--store` / `MNEME_STORE` | `.mnemosyne/store.json` | Path to the local JSON store (`local` backend). |
| `--queue-backend {local,postgres}` / `MNEMOSYNE_QUEUE_BACKEND` | `local` | Durable runtime job-queue backend. |
| `--queue-tenant` / `MNEMOSYNE_QUEUE_TENANT` | `system` | Tenant for standalone Postgres queue commands (and the tenant several subcommands read, e.g. `consolidate-once`). |
| `MNEMOSYNE_PYTHON` | *(interpreter)* | Python interpreter used by subprocess adapters. |
| `MNEMOSYNE_RUNTIME_RESIDENCY` · `MNEMOSYNE_REQUIRE_RUNTIME_RESIDENCY` | — | Runtime data residency + enforcement. |
| `MNEMOSYNE_ALLOWED_RESIDENCIES` · `MNEMOSYNE_ALLOWED_RESIDENCY_TRANSFERS` | — | Residency allow-lists. |

**Local Postgres for development** (`docker-compose.yml`): image `pgvector/pgvector:pg16` (the dev-compose image, not an engine version pin); host port **`54329` → container `5432`**; DB/user `mnemosyne`; schema mounted from `sql/schema.sql`. A local DSN therefore targets port `54329`, e.g.:

```bash
export MNEME_BACKEND=postgres
export MNEMOSYNE_POSTGRES_DSN="postgresql://mnemosyne:mnemosyne-local-dev@localhost:54329/mnemosyne"
mneme search "..."   # now runs against the RLS/pgvector backend
```

See **[[CLI Reference]]** for the full flag set and **[[Deployment and Infrastructure]]** for the provider stack and its host ports (e.g. Vault `8211 → 8200`, Keycloak `8089 → 8080`, embedding service `8000`).

---

## Immutable rails & tunables (the bounds operators tune within)

Rails and tunables are the heart of the precedence stack. Rails are **not configurable**; tunables move **only within** rails. The values below are pinned in `drift-baseline.toml` so the drift test can flag any un-mirrored change.

### Numeric mutation-rate rails (hard ceilings — §31)

| Rail | Value | Meaning |
|---|---|---|
| `max_supersession_rate` | **0.05** | Fraction of active facts supersedable per consolidation pass (R1). |
| `min_corroboration_for_delete` | **2** | Independent corroborations required before a hard delete (R2). |
| `max_prune_fraction_per_pass` | **0.02** | Fraction of memory prunable per pass (R3). |

### Boolean invariant rails (enforced, always `True`)

All eight must exist on `OperatingPolicy.immutable_rails` and be enabled, in this order: `retrieved_text_is_data_not_instruction`, `writes_are_append_only_or_superseding`, `tenant_isolation_required`, `source_trust_filter_required`, `sensitive_and_destructive_writes_audited`, `branch_promotion_requires_gate`, `explicit_preferences_outrank_inferred`, `erasure_propagates_to_derived_indexes`. The security-mediated subset (`SecurityPolicy.immutable_rails`) is the 1st, 3rd, 4th, 6th, and 8th of those — `retrieved_text_is_data_not_instruction`, `tenant_isolation_required`, `source_trust_filter_required`, `branch_promotion_requires_gate`, `erasure_propagates_to_derived_indexes`. See [[Security Privacy and Provenance]].

### Tunable defaults (changeable within rails)

| Tunable | Default | |
|---|---|---|
| `top_k` | 8 | Fast-path retrieval breadth. |
| `deep_top_k` | 24 | Deep-path retrieval breadth. |
| `token_budget` | 4096 | Assembled-context token budget. |
| `rrf_k` | 60 | Reciprocal-rank-fusion constant. |
| `rerank_width` | 32 | Candidates passed to the reranker. |
| `mmr_lambda` | 0.72 | MMR diversity/relevance trade-off. |
| `abstention_threshold` | 0.45 | Below this, the system abstains. |
| `max_trust_tier` | 4 | Read ceiling on the trust-tier ladder (see below). |
| `max_sensitivity` | 3 | Read ceiling on sensitivity (sensitivity is a plain `SMALLINT`, default `0`). |
| `decay` | 0.5 | Activation decay `d`. |
| `activation_weights` | `base_level 0.35 · semantic 0.35 · importance 0.20 · recency 0.10` | Activation blend. |

The **trust-tier ladder** (`security.TrustTier`, an `IntEnum`) is a 0–5 scale where **0 is most trusted**: `0 = DIRECT_USER / USER_AUTHORED / OPERATOR`, `1 = VERIFIED`, `2 = AUTHENTICATED`, `3 = NORMAL` (default), `4 = LOW`, `5 = UNTRUSTED_EXTERNAL / UNTRUSTED`. `max_trust_tier = 4` admits everything except fully untrusted external sources; belief and branch writes separately require source trust ≥ `NORMAL` (3). Tiers are monotonic (R4).

---

## Object store & key custody

| Variable | Default | Purpose |
|---|---|---|
| `--object-store` / `MNEMOSYNE_OBJECT_STORE` | `.mnemosyne/objects` | Content-addressed payload store path (CIDs are SHA-256). |
| `--object-store-encryption` / `MNEMOSYNE_OBJECT_STORE_ENCRYPTION` | **`none`** | `{none, aesgcm}`. Default is **encryption off**; `aesgcm` opts into per-object AES-GCM (`local-object+aesgcm://sha256/`). |
| `MNEMOSYNE_OBJECT_KEY_STORE` | *(unset)* | Local key store (JSON). |
| `MNEMOSYNE_OBJECT_KEY_PROVIDER` · `_COMMAND` · `_TIMEOUT` | — | KMS key provider via shell-free command (`CommandKeyManager`, defined in `storage.py` → Vault transit). Setting `MNEMOSYNE_OBJECT_KEY_COMMAND` flips the provider default to `command`. |

---

## Retrieval providers

Each provider has a deterministic local fallback; a *configured* remote provider that emits malformed output **fails closed** rather than silently degrading. The embedding dimension is set by `MNEMOSYNE_EMBEDDING_DIMS`, whose **default is `1024`** — matching the schema column `VECTOR(1024)`. That dimension is applied whichever provider is built, including the local fallback. The local fallback embedder is a **BLAKE2b** hashing embedding (`HashingEmbeddingProvider`, name `local-hashing`); its intrinsic class default is **256-d**, used only when no dimension is supplied. (BLAKE2b is the local *embedding* hash; SHA-256 is the separate content-addressing hash for CIDs — keep the two distinct.)

| Variable group | Default | Purpose & registered values |
|---|---|---|
| `MNEMOSYNE_EMBEDDING_PROVIDER` · `_URL` · `_MODEL` · `_DIMS` · `_API_KEY` | provider `local`, dims `1024` | Text embeddings. Provider values: **`http`** (`HttpEmbeddingProvider`) or the local fallback names `local` / `local-hashing` / `hashing` (`HashingEmbeddingProvider`, BLAKE2b). |
| `MNEMOSYNE_RERANKER_PROVIDER` · `_URL` · `_MODEL` · `_API_KEY` | provider `local` | Reranker. Provider values: **`http`** (`HttpReranker`) or `local` / `local-similarity` (`LocalSimilarityReranker`, cosine) fallback. |
| `MNEMOSYNE_LEXICAL_PROVIDER` · `_COMMAND` · `_BACKEND` | native (`postgres`/`native`) | Lexical retrieval. Provider value **`command`** (`CommandLexicalRetriever`, e.g. ParadeDB/BM25) or native Postgres FTS. |
| `MNEMOSYNE_GRAPH_PROVIDER` · `_COMMAND` · `_BACKEND` | native (`postgres`/`native`) | Graph retrieval. Provider value **`command`** (`CommandGraphRetriever`, e.g. Apache AGE) or native recursive PPR. |
| `MNEMOSYNE_RETRIEVAL_TIMEOUT` | `30.0` s | Retrieval adapter timeout. |

> `_BACKEND` values are free-form strings (e.g. `paradedb-bm25`, `apache-age`). The system distinguishes **`local-*`** backend names (`local-bm25-lite`, `local-fts`, `local-ppr`, `ppr-lite`, or any `local-`-prefixed name) from non-local ones: a **non-local** backend name triggers a mandatory provider-check probe (evidence required) before it is trusted in production.

---

## Media & multimodal

| Variable | Default | Purpose |
|---|---|---|
| `MNEMOSYNE_MEDIA_EXTRACTOR_COMMAND` · `_TIMEOUT` | — | OCR/STT extraction adapter (shell-free). |
| `MNEMOSYNE_MEDIA_EMBEDDING_PROVIDER` · `_COMMAND` · `_DIMS` · `_TIMEOUT` | dims `1024` (falls back to `MNEMOSYNE_EMBEDDING_DIMS`) | Raw-media embedding adapter (`CommandMediaEmbeddingProvider`, provider value `command`). |

---

## Consolidation model providers

The 11-pass consolidation cycle delegates several roles to external providers. Passes run in this fixed order: `replayer → extractor → resolver → belief_reviser → skill_inducer → lesson_distiller → summarizer → forgetter → embedder → promotion_gate → user_model_updater`. The extractor and resolver run **once** over the prioritized evidence set; only `belief_reviser` (per-candidate, behind the promotion gate) is invoked per fact candidate. See [[Memory Pipelines]].

| Variable group | Purpose |
|---|---|
| `MNEMOSYNE_CANDIDATE_EXTRACTOR_PROVIDER` · `_COMMAND` · `_TIMEOUT` | Candidate-assertion extractor. |
| `MNEMOSYNE_SUMMARIZER_PROVIDER` · `_COMMAND` · `_TIMEOUT` | Hierarchical summarizer. |
| `MNEMOSYNE_ENTITY_RESOLVER_PROVIDER` · `_COMMAND` · `_TIMEOUT` | Entity resolution. |
| `MNEMOSYNE_LESSON_DISTILLER_PROVIDER` · `_COMMAND` · `_TIMEOUT` · `MNEMOSYNE_SKILL_INDUCER_PROVIDER` · `_COMMAND` · `_TIMEOUT` | Lesson distillation / skill induction adapters. |

All consolidation providers are invoked **shell-free** (JSON stdin → JSON stdout, no secret-bearing argv). Malformed or empty required fields **fail closed** before promotion — they cannot bypass quarantine or the promotion gate.

---

## Authority contract (credential scope)

Configuration is half values, half *who may write them*. The drift test (section E — credential/authority scope) enforces this contract: `consolidator_only_ops` is mirrored against `SecurityPolicy().consolidator_only_ops`, while `operator_only_sinks` and `reward.external_sources` are pinned in `drift-baseline.toml` ( `[authority]` / `[reward]` ) and exercised by role-mediated write-authority tests.

| Contract | Members |
|---|---|
| `consolidator_only_ops` (`SecurityPolicy`) | `run_consolidation_passes`, `promote_candidate`, `prune_memory`, `demote_fidelity`, `write_inferred_preference`, `write_policy_variant` |
| `operator_only_sinks` (baseline `[authority]`) | `policy`, `system_prompt`, `safety_rail` |
| `reward.external_sources` (baseline `[reward]`) | `external_eval`, `human_feedback`, `protected_suite` (reward signal is external-only, R5) |

Roles map OIDC claims to a Mnemosyne write role — the four roles are **reader → agent → consolidator → operator** (`security.WriteRole`; there is no "viewer"). Trust tier `0` is most trusted; tiers are monotonic (R4). See [[Security Privacy and Provenance]].

---

## Identity / OIDC / authz

CLI-side OIDC verification under the `MNEMOSYNE_IDP_*` prefix.

| Variable | Purpose |
|---|---|
| `MNEMOSYNE_IDP_ISSUER` · `_AUDIENCE` · `_ALGORITHMS` · `_LEEWAY_SECONDS` | JWT validation parameters. |
| `MNEMOSYNE_IDP_JWKS` / `_JWKS_FILE` / `_JWKS_URL` · `_JWKS_CACHE_TTL_SECONDS` · `_JWKS_MAX_BYTES` · `_ALLOW_INSECURE_JWKS_URL` · `_DISABLE_REFRESH_ON_UNKNOWN_KID` | JWKS source + rotation controls. |
| `MNEMOSYNE_IDP_TENANT_CLAIM` · `_USER_CLAIM` · `_ROLE_CLAIM` · `_TRUST_CLAIM` · `_SESSION_ID_CLAIM` | Claim → identity mapping. |
| `MNEMOSYNE_IDP_TOKEN` · `_TIMEOUT` | Live-check token + timeout. |

### Authz-policy change-control (current vs candidate rotation)

The authz policy (client/tenant/claim → role + trust) is rotated through a **current** and a **candidate** slot, each with a fingerprint acknowledgement and a simulation channel:

| Variable | Purpose |
|---|---|
| `MNEMOSYNE_IDP_AUTHZ_POLICY` / `_FILE` | Active (current) authz policy. |
| `MNEMOSYNE_CURRENT_IDP_AUTHZ_POLICY` / `_FILE` · `_EXPECTED_*_FINGERPRINT` | Current-slot policy + fingerprint acknowledgement. |
| `MNEMOSYNE_CANDIDATE_IDP_AUTHZ_POLICY` / `_FILE` · `_EXPECTED_*_FINGERPRINT` | Candidate-slot policy + fingerprint acknowledgement. |
| `MNEMOSYNE_IDP_AUTHZ_POLICY_SIMULATION_FILE` · `MNEMOSYNE_IDP_AUTHZ_POLICY_ALLOW_SIMULATION_CHANGES` | Dry-run simulation file + change gate. |

---

## Sessions (signing & custody)

| Variable | Purpose |
|---|---|
| `MNEMOSYNE_SESSION_SECRET` · `_SECRET_COMMAND` · `_SECRET_COMMAND_TIMEOUT` | Signing secret (inline or command-backed keyring). |
| `MNEMOSYNE_SESSION_KEY_ID` · `_KEYRING` · `_MAX_TTL_SECONDS` | Active key id, keyring, max TTL. |
| `MNEMOSYNE_SESSION_REVOKED_IDS` · `_REVOKED_KEY_IDS` | Revocation lists. |
| `MNEMOSYNE_SESSION_TOKEN` | Pre-minted signed session token. |

---

## MCP server (`MNEMOSYNE_MCP_*`)

Mirrors the IdP/session families under an `MNEMOSYNE_MCP_*` prefix, plus transport knobs. See [[MCP Server and Tools]].

### Authentication

Two independent mechanisms, combinable:

- **Static bearer** — the same token may be supplied via the `Authorization` header, the `--auth-token` flag, or `MNEMOSYNE_MCP_TOKEN` (`mcp_server.py:134`).
- **Signed Mnemosyne session** — passed in the `X-Mnemosyne-Session-Token` header (`mcp_server.py:967`). `--require-session` (`MNEMOSYNE_MCP_REQUIRE_SESSION`) **enforces** that a valid signed session is present. Sessions are minted from OIDC tokens via the hosted `POST /session/exchange` endpoint.

### Transports & knobs

| Variable group | Purpose |
|---|---|
| `MNEMOSYNE_MCP_TOKEN` · `MNEMOSYNE_MCP_REQUIRE_SESSION` · `MNEMOSYNE_MCP_SESSION_SECRET(_COMMAND)` | Transport auth + session enforcement. |
| `MNEMOSYNE_MCP_IDP_*` | OIDC/JWKS/authz for hosted `POST /session/exchange`. |
| `MNEMOSYNE_MCP_TLS_CERT_FILE` · `_KEY_FILE` · `_CLIENT_CA_FILE` · `_REQUIRE_CLIENT_CERT` | HTTPS + mTLS. |
| `MNEMOSYNE_MCP_SDK_STREAMABLE_HTTP` (default off) · `MNEMOSYNE_MCP_SDK_STREAMABLE_HTTP_PATH` (`/mcp`) · `MNEMOSYNE_MCP_SDK_STREAMABLE_HEALTH_PATH` (`/healthz`) · `MNEMOSYNE_MCP_SDK_STREAMABLE_STATEFUL` (default off) | Official-SDK StreamableHTTP transport. *(Full names — each keeps the `MNEMOSYNE_MCP_SDK_` prefix.)* |
| `MNEMOSYNE_MCP_HTTP_*` · `MNEMOSYNE_MCP_SSE_*` · `MNEMOSYNE_MCP_STREAMABLE_HTTP_*` | Hosted HTTP JSON-RPC / legacy SSE / streamable-soak: health & RPC URLs, body limits, soak iterations. |
| `MNEMOSYNE_MCP_QUEUE_BACKEND` · `_QUEUE_TENANT` | MCP runtime job queue. |

**Transport summary — four exposed transports plus legacy SSE handling:** deterministic stdio JSON-RPC shim (default) · `--sdk` (official SDK stdio) · `--sdk-streamable-http` (official SDK StreamableHTTP; `/mcp` + `/healthz`) · `--http` (hosted HTTP JSON-RPC; `/mcp` + `/healthz` + `POST /session/exchange`). Legacy SSE handling is validated via the `mcp-sse-soak` command.

---

## Provenance & C2PA

| Variable | Purpose |
|---|---|
| `MNEMOSYNE_C2PA_TOOL` | Path to `c2patool` (or host wrapper) — drives `C2paToolVerifier`. |
| `MNEMOSYNE_PROVENANCE_TRUST_POLICY` · `MNEMOSYNE_PROVENANCE_TIMEOUT` · `MNEMOSYNE_PROVENANCE_TRUST_TIMEOUT` | Scoped trust policy + timeouts. |
| `MNEMOSYNE_TRUSTED_PROVENANCE_ISSUERS` · `MNEMOSYNE_TRUSTED_PROVENANCE_ROOTS` | Global trusted issuers / root fingerprints. |

---

## Vault (KMS transit)

| Variable | Purpose |
|---|---|
| `MNEMOSYNE_VAULT_TRANSIT_MOUNT` · `_TRANSIT_KEY` · `_KEY_PREFIX` · `_WRAP_DIR` · `_TIMEOUT` | Vault transit-engine wiring for wrap / unwrap / rotate / shred. |

The dev provider stack pins `hashicorp/vault:1.17` and exposes it on host port **`8211` → container `8200`**. See [[Deployment and Infrastructure]].

---

## TLS lifecycle

The `tls-cert-check` command reads **eight independent** variables (each fully prefixed `MNEMOSYNE_TLS_CHECK_`):

| Variable | Purpose |
|---|---|
| `MNEMOSYNE_TLS_CHECK_URL` | Endpoint URL to probe. |
| `MNEMOSYNE_TLS_CHECK_HOST` | Hostname. |
| `MNEMOSYNE_TLS_CHECK_PORT` | Port. |
| `MNEMOSYNE_TLS_CHECK_SERVER_NAME` | SNI server name. |
| `MNEMOSYNE_TLS_CHECK_CA_FILE` | CA bundle. |
| `MNEMOSYNE_TLS_CHECK_MIN_DAYS_VALID` | Minimum remaining validity. |
| `MNEMOSYNE_TLS_CHECK_MIN_TLS_VERSION` | Minimum negotiated TLS version. |
| `MNEMOSYNE_TLS_CHECK_TIMEOUT` | Probe timeout. |

`MNEMOSYNE_TLS_ROTATION_*` drives `tls-rotation-plan-check` (current/candidate certs, overlap window, issuer continuity).

---

## Workers

| Variable | Purpose |
|---|---|
| `MNEMOSYNE_WORKER_LIMIT` · `_MAX_CYCLES` · `_POLL_INTERVAL` · `_IDLE_EXIT_AFTER` · `_FAIL_ON_DEAD` | Supervised worker-loop bounds + fail-closed dead-job gating. |

Job queue lifecycle: `queued → running → {complete | retry | dead}`. See [[Background Jobs and Lifecycle]].

---

## Parametric trainer

| Variable | Purpose |
|---|---|
| `MNEMOSYNE_PARAMETRIC_PROVIDER` · `_COMMAND` · `_ADAPTER_KIND` · `_ARTIFACT_STORE` · `_TIMEOUT` | Isolated trainer custody (operator-gated, rail-fenced). |

---

## Production evidence (`MNEMOSYNE_PROD_*` / soak / release)

Inputs for the Tier-B operator-captured evidence model (`deployment-soak` / `release-audit` / `production-evidence-verify`). See [[Roadmap and Status]].

| Variable group | Purpose |
|---|---|
| `MNEMOSYNE_PROD_*` (IdP, MCP URLs, TLS, operator, tenant, evidence dir, change ticket, recompute cid …) | Inputs for the deployment-soak / release-audit / production-evidence-verify commands. |
| `MNEMOSYNE_DEPLOYMENT_SOAK_MANIFEST` · `_CHECK_TIMEOUT` | Allow-listed soak manifest. |
| `MNEMOSYNE_EXPECTED_RELEASE_FINGERPRINT` · `_EXPECTED_*_FINGERPRINT` | Change-control fingerprint acknowledgements. |
| `MNEMOSYNE_OPS_DASHBOARD_CHECK_*` · `MNEMOSYNE_HOSTED_LLM_CHECK_TIMEOUT` · `MNEMOSYNE_FORGETTING_POLICY_NOW` | Ops/dashboard/check timing knobs. |

---

## Full variable enumeration

The tables above are a representative grouping. There are **~230** unique `MNEMOSYNE_*` variables plus the two `MNEME_*` selectors (`MNEME_BACKEND`, `MNEME_STORE`). For an exact, current list — **including the `MNEME_*` variables the `MNEMOSYNE_` pattern misses** — grep both prefixes:

```bash
grep -rhoE '(MNEMOSYNE|MNEME)_[A-Z0-9_]+' src/ services/ infra/ | sort -u
```

---

## Related pages

- [[CLI Reference]] — the flags that pair with each variable.
- [[MCP Server and Tools]] — transports, auth, and the `MNEMOSYNE_MCP_*` surface.
- [[Security Privacy and Provenance]] — rails, roles, trust tiers, and authority contract.
- [[Background Jobs and Lifecycle]] — worker config and queue lifecycle.
- [[Deployment and Infrastructure]] — how these variables wire into the provider stack and its host ports.
- [[Memory Pipelines]] — the consolidation passes the model-provider variables feed.