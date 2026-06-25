# Configuration

Mnemosyne is configured through **CLI flags** and **`MNEMOSYNE_*` environment variables** (flags take precedence). Behavior is **local-first**: every provider has a deterministic local fallback, so an unset variable degrades gracefully (except where a configured remote provider must **fail closed**). A declared baseline lives in `config/drift-baseline.toml` and is enforced by config-drift checks.

## Precedence & drift

1. Explicit CLI flag →
2. `MNEMOSYNE_*` environment variable →
3. Declared default (`config/drift-baseline.toml`).

`tests/test_config_drift.py` compares the *declared* view against the *implemented* configuration, precedence, and invariant rails; the checklist + CI mapping is in `CONFIG-DRIFT-CHECKS.md`. This prevents silent drift of safety-relevant settings.

## Core / backend

| Variable | Purpose |
|---|---|
| `MNEMOSYNE_POSTGRES_DSN` | PostgreSQL connection string (enables `--backend postgres`) |
| `MNEMOSYNE_QUEUE_BACKEND` · `MNEMOSYNE_QUEUE_TENANT` | Durable runtime job queue backend + tenant |
| `MNEMOSYNE_PYTHON` | Python interpreter used by subprocess adapters |
| `MNEMOSYNE_RUNTIME_RESIDENCY` · `MNEMOSYNE_REQUIRE_RUNTIME_RESIDENCY` | Runtime data residency + enforcement |
| `MNEMOSYNE_ALLOWED_RESIDENCIES` · `MNEMOSYNE_ALLOWED_RESIDENCY_TRANSFERS` | Residency allow-lists |

## Object store & key custody

| Variable | Purpose |
|---|---|
| `MNEMOSYNE_OBJECT_STORE` · `MNEMOSYNE_OBJECT_STORE_ENCRYPTION` | Content store path + encryption (`aesgcm`) |
| `MNEMOSYNE_OBJECT_KEY_STORE` | Local key store (JSON) |
| `MNEMOSYNE_OBJECT_KEY_PROVIDER` · `MNEMOSYNE_OBJECT_KEY_COMMAND` · `MNEMOSYNE_OBJECT_KEY_TIMEOUT` | KMS key provider (shell-free command) |

## Retrieval providers

| Variable group | Purpose |
|---|---|
| `MNEMOSYNE_EMBEDDING_PROVIDER` · `_URL` · `_MODEL` · `_DIMS` · `_API_KEY` | Embedding provider (`http`/`command`); local hashing fallback otherwise |
| `MNEMOSYNE_RERANKER_PROVIDER` · `_URL` · `_MODEL` · `_API_KEY` | Reranker (cross-encoder); local cosine fallback |
| `MNEMOSYNE_LEXICAL_PROVIDER` · `_COMMAND` · `_BACKEND` | Lexical retrieval (e.g. `paradedb-bm25`); native FTS default |
| `MNEMOSYNE_GRAPH_PROVIDER` · `_COMMAND` · `_BACKEND` | Graph retrieval (e.g. `apache-age`); native recursive-PPR default |
| `MNEMOSYNE_RETRIEVAL_TIMEOUT` | Retrieval adapter timeout |

## Media & multimodal

| Variable | Purpose |
|---|---|
| `MNEMOSYNE_MEDIA_EXTRACTOR_COMMAND` · `_TIMEOUT` | OCR/STT extraction adapter |
| `MNEMOSYNE_MEDIA_EMBEDDING_PROVIDER` · `_COMMAND` · `_DIMS` · `_TIMEOUT` | Raw-media embedding adapter |

## Consolidation model providers

| Variable group | Purpose |
|---|---|
| `MNEMOSYNE_CANDIDATE_EXTRACTOR_PROVIDER` · `_COMMAND` · `_TIMEOUT` | Candidate-assertion extractor |
| `MNEMOSYNE_SUMMARIZER_PROVIDER` · `_COMMAND` · `_TIMEOUT` | Hierarchical summarizer |
| `MNEMOSYNE_ENTITY_RESOLVER_PROVIDER` · `_COMMAND` · `_TIMEOUT` | Entity resolution |
| `MNEMOSYNE_LESSON_DISTILLER_*` · `MNEMOSYNE_SKILL_INDUCER_*` | Lesson / skill induction adapters |

All consolidation providers are invoked **shell-free** (JSON stdin → JSON stdout); malformed/empty required fields **fail closed** before promotion and cannot bypass quarantine or the promotion gate.

## Identity / OIDC / authz (CLI side: `MNEMOSYNE_IDP_*`)

| Variable | Purpose |
|---|---|
| `MNEMOSYNE_IDP_ISSUER` · `_AUDIENCE` · `_ALGORITHMS` · `_LEEWAY_SECONDS` | JWT validation parameters |
| `MNEMOSYNE_IDP_JWKS` / `_JWKS_FILE` / `_JWKS_URL` · `_JWKS_CACHE_TTL_SECONDS` · `_JWKS_MAX_BYTES` · `_ALLOW_INSECURE_JWKS_URL` · `_DISABLE_REFRESH_ON_UNKNOWN_KID` | JWKS source + rotation controls |
| `MNEMOSYNE_IDP_TENANT_CLAIM` · `_USER_CLAIM` · `_ROLE_CLAIM` · `_TRUST_CLAIM` · `_SESSION_ID_CLAIM` | Claim mapping |
| `MNEMOSYNE_IDP_AUTHZ_POLICY` / `_FILE` · `_SIMULATION_FILE` · `_ALLOW_SIMULATION_CHANGES` | Authz policy (client/tenant/claim → role + trust) |
| `MNEMOSYNE_IDP_TOKEN` · `_TIMEOUT` | Live-check token + timeout |

## Sessions (signing/custody)

| Variable | Purpose |
|---|---|
| `MNEMOSYNE_SESSION_SECRET` · `_SECRET_COMMAND` · `_SECRET_COMMAND_TIMEOUT` | Session signing secret (inline or command-backed keyring) |
| `MNEMOSYNE_SESSION_KEY_ID` · `_KEYRING` · `_MAX_TTL_SECONDS` | Active key id, keyring, max TTL |
| `MNEMOSYNE_SESSION_REVOKED_IDS` · `_REVOKED_KEY_IDS` | Revocation lists |
| `MNEMOSYNE_SESSION_TOKEN` | Pre-minted signed session |

## MCP server (`MNEMOSYNE_MCP_*`)

Mirrors the IdP/session variables under an `MNEMOSYNE_MCP_*` prefix, plus transport-specific knobs:

| Variable group | Purpose |
|---|---|
| `MNEMOSYNE_MCP_TOKEN` · `_REQUIRE_SESSION` · `_SESSION_SECRET(_COMMAND)` | Transport auth + session enforcement |
| `MNEMOSYNE_MCP_IDP_*` | OIDC/JWKS/authz for hosted `POST /session/exchange` |
| `MNEMOSYNE_MCP_TLS_CERT_FILE` · `_KEY_FILE` · `_CLIENT_CA_FILE` · `_REQUIRE_CLIENT_CERT` | HTTPS + mTLS |
| `MNEMOSYNE_MCP_SDK_STREAMABLE_HTTP(_PATH)` · `_STREAMABLE_HEALTH_PATH` · `_STREAMABLE_STATEFUL` | SDK StreamableHTTP transport |
| `MNEMOSYNE_MCP_HTTP_*` · `MNEMOSYNE_MCP_SSE_*` · `MNEMOSYNE_MCP_STREAMABLE_HTTP_*` | Hosted HTTP / legacy SSE / streamable soak + health/RPC URLs, body limits, soak iterations |
| `MNEMOSYNE_MCP_QUEUE_BACKEND` · `_QUEUE_TENANT` | MCP runtime queue |

## Provenance & C2PA

| Variable | Purpose |
|---|---|
| `MNEMOSYNE_C2PA_TOOL` | Path to `c2patool` (or host wrapper) |
| `MNEMOSYNE_PROVENANCE_TRUST_POLICY` · `_TIMEOUT` · `_TRUST_TIMEOUT` | Scoped trust policy + timeouts |
| `MNEMOSYNE_TRUSTED_PROVENANCE_ISSUERS` · `_ROOTS` | Global trusted issuers / root fingerprints |

## Vault (KMS transit)

| Variable | Purpose |
|---|---|
| `MNEMOSYNE_VAULT_TRANSIT_MOUNT` · `_TRANSIT_KEY` · `_KEY_PREFIX` · `_WRAP_DIR` · `_TIMEOUT` | Vault transit engine wiring for wrap/unwrap/rotate/shred |

## TLS lifecycle

| Variable group | Purpose |
|---|---|
| `MNEMOSYNE_TLS_CHECK_URL/HOST/PORT/SERVER_NAME/CA_FILE/MIN_DAYS_VALID/MIN_TLS_VERSION/TIMEOUT` | `tls-cert-check` parameters |
| `MNEMOSYNE_TLS_ROTATION_*` | `tls-rotation-plan-check` (current/candidate certs, overlap, issuer continuity) |

## Workers

| Variable | Purpose |
|---|---|
| `MNEMOSYNE_WORKER_LIMIT` · `_MAX_CYCLES` · `_POLL_INTERVAL` · `_IDLE_EXIT_AFTER` · `_FAIL_ON_DEAD` | Supervised worker loop bounds & fail-closed dead-job gating |

## Parametric trainer

| Variable | Purpose |
|---|---|
| `MNEMOSYNE_PARAMETRIC_PROVIDER` · `_COMMAND` · `_ADAPTER_KIND` · `_ARTIFACT_STORE` · `_TIMEOUT` | Isolated trainer custody (operator-gated, rail-fenced) |

## Production evidence (`MNEMOSYNE_PROD_*` / soak / release)

| Variable group | Purpose |
|---|---|
| `MNEMOSYNE_PROD_*` (IdP, MCP URLs, TLS, operator, tenant, evidence dir, change ticket, recompute cid…) | Inputs for `deployment-soak` / `release-audit` / `production-evidence-verify` |
| `MNEMOSYNE_DEPLOYMENT_SOAK_MANIFEST` · `_CHECK_TIMEOUT` | Allowlisted soak manifest |
| `MNEMOSYNE_EXPECTED_RELEASE_FINGERPRINT` · `_EXPECTED_*_FINGERPRINT` | Change-control fingerprint acknowledgements |
| `MNEMOSYNE_OPS_DASHBOARD_CHECK_*` · `MNEMOSYNE_HOSTED_LLM_CHECK_TIMEOUT` · `MNEMOSYNE_FORGETTING_POLICY_NOW` | Ops/dashboard/check timing knobs |

> This is a representative grouping of ~200 variables. For an exact, current list, grep the source:
> ```bash
> grep -rhoE 'MNEMOSYNE_[A-Z0-9_]+' src/ services/ infra/ | sort -u
> ```

See **[[CLI Reference]]** for the matching flags and **[[Deployment and Infrastructure]]** for how these wire into the provider stack.
