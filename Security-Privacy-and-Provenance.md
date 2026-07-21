# Security, Privacy & Provenance

Mnemosyne treats memory as an **adversarial medium**: sources can be malicious, content can be poisoned, retrieved text can try to act as instructions, and users have a right to be forgotten. The model is **defense in depth, fail-closed by default**, anchored by §31 Rail 6 — *retrieved text is data, not instructions* — enforced structurally, not merely declared.

## Threat model at a glance

| Threat | Defense | Module(s) |
|---|---|---|
| Prompt injection via the system prompt (MemoryTrap) | `assemble_system_prompt` **raises** `SystemPromptSinkError` if untrusted/tainted hits reach an instruction sink | `security.py` |
| Prompt injection via retrieved context | Retrieved text returned as **data-only** with taint tags (`sanitize_retrieved_text`) | `security.py`, `engine.py` / `postgres_engine.py` |
| Memory poisoning / taint laundering | Per-sink write authorization (trust floors, consolidator/operator gates) + taint check; ingest quarantine on bad provenance | `security.py` (`SecurityPolicy`), `ingestion.py` |
| Confidentiality leak across sensitivity | Read-path **trust-tier & sensitivity ceilings** drop over-ceiling rows | `engine.py` / `postgres_engine.py`, `policy.py` |
| Cross-tenant access | Postgres RLS keyed on `mnemosyne_current_tenant()` + signed-session tenant binding | `sql/schema.sql`, `security.py` |
| Identity spoofing | OIDC/JWT verification (sig · iss · aud · exp · nbf · iat) against JWKS; HMAC-signed Mnemosyne sessions | `security.py` (loader: `oidc_jwks.py`) |
| Tampered media / fabricated provenance | C2PA verification + signed-provenance digest binding; unmatched manifests quarantined | `provenance.py`, `infra/c2pa` |
| Secret-key compromise / right-to-erasure | Vault transit KMS; crypto-shred via key destruction; `HowProvenance.prune` propagates erasure to derived facts | `privacy.py`, `provenance.py`, `storage.py`, `infra/vault` |
| Silent / partial custody sweep on hard-delete | **Signed deletion manifest** enumerates every custody surface; a **fail-closed** verifier refuses to report completion unless all are verified swept | `deletion.py`, `deletion_manifest.py` |
| Secrets leaking into evidence bundles | Secret-pattern scanner for ops-evidence (`redaction-scan.json`) | `evidence_redaction.py` |
| Data residency violation | Residency normalization + allow / cross-region-transfer enforcement | `privacy.py`, `policy.py` |

## Trust model

Three controls are dedicated columns on each evidence row — `trust_tier`, `sensitivity`, `capability_tags` (`sql/schema.sql`); assertions carry `trust_tier` and `sensitivity` but not `capability_tags`; a fourth, `access_policy`, is a tenant-scoping bag rather than a read-time row matcher.

| Control | Storage | Meaning | Enforcement |
|---|---|---|---|
| **Trust tier** | `trust_tier SMALLINT` | **0 = most trusted**, 5 = untrusted-external; monotonic (§31 Rail 4) | Read ceiling; per-sink write floors; `meets_trust(source ≤ required)` |
| **Sensitivity** | `sensitivity SMALLINT` | Plain numeric level (default `0`); no named labels in code | Read ceiling (`OperatingPolicy.max_sensitivity`, default `3`) |
| **Capability tags** | `capability_tags TEXT[]` | Taint / provenance / residency markers | `is_write_tainted` strips write authority |
| **Access policy** | `access_policy JSONB` | Mostly `{"tenant": …}` (plus residency/sensitivity hints at ingest); **not** matched against roles/residencies on read | Tenant isolation is enforced by RLS, not by an `access_policy` row matcher |

### Trust tiers (`security.TrustTier`, IntEnum 0–5 ladder, lower = more trusted)

| Tier | Aliases | Typical source |
|---|---|---|
| 0 | `DIRECT_USER`, `USER_AUTHORED`, `OPERATOR` | Primary user / operator / committed source-of-truth |
| 1 | `VERIFIED` | Verified internal source |
| 2 | `AUTHENTICATED` | Authenticated agent / service |
| 3 | `NORMAL` (default) | Default model-authored evidence; belief & branch writes require ≥ `NORMAL` |
| 4 | `LOW` | Low-trust tool output |
| 5 | `UNTRUSTED_EXTERNAL`, `UNTRUSTED` | Scraped / external capture (README uses `--trust-tier 5`) |

Helpers: `more_trusted = min`, `less_trusted = max`, `meets_trust(source, required) = source ≤ required`, `trust_weight` (confidence multiplier). **Rail 4** forbids laundering low-trust content into a higher tier.

### Roles (`WriteRole`)

`reader`, `agent`, `consolidator`, `operator` (the exact `_WRITE_ROLES` set). Authority is enforced as concrete floors, not a vague hierarchy — see the authorization matrix below.

## Read side — confidentiality & prompt-injection defense

`security.py` provides the controls; the engines (`engine.py`, `postgres_engine.py`) are the chokepoints. Read-side confidentiality is the engine read path itself — it enforces `policy.max_sensitivity` and `sanitize_retrieved_text` (retrieved text is data, not instructions).

### Sensitivity / trust ceiling (the fail-closed read filter)

Retrieval resolves a ceiling and **drops every row above it**:

```python
# engine.py:1437 / 1476 (LocalMemoryEngine); mirrored in postgres_engine.py query params
if ev.trust_tier > max_trust or ev.sensitivity > max_sensitivity:
    continue  # row never leaves the engine
```

`max_trust` defaults to `policy.max_trust_tier` (4) and `max_sensitivity` to `policy.max_sensitivity` (3), tightenable per call. Postgres adds tenant isolation via **RLS** (`mnemosyne_current_tenant()`), so the ceiling and the tenant boundary are independent.

### Rail 6 — retrieved text is data, never instruction

Two layers, leading with the enforced one:

1. **Structural sink guard (enforced).** `assemble_system_prompt(hits, sink=…)` (security.py:1050) **raises `SystemPromptSinkError`** when a hit routed into an `INSTRUCTION_SINKS = {"system_prompt", "policy", "safety_rail"}` is unsafe. `is_safe_for_system_prompt` admits a hit only if it is non-tainted **and** `trust_tier < TrustTier.LOW` (i.e. tiers 0–3); any tier 4–5 or tainted hit is refused. This is the MemoryTrap fix — a boundary, not a convention.
2. **Data-only tagging (propagated).** `sanitize_retrieved_text(text, trust_tier)` (security.py:956, called from `engine.py:1523` / `postgres_engine.py:2365`) wraps retrieval hits as `{"kind": "retrieved_memory_data", "instruction_authority": "none", "capability_tags": ["data-only", "no-write-authority", "sanitize-as-data"], …}`. The same taint vocabulary feeds the write-authorization and consolidation paths, so the no-write property travels with the data.

> `guard.py` is **not** part of this path — it is the §25 evaluation anti-degradation guard (`no_degradation_guard`, `LongHorizonNoDegradationTracker`) used by consolidation/self-improvement and the promotion gate, not a read-side confidentiality guard. `evidence_redaction.py` is a **secret** scanner, not a confidentiality read filter (see below).

### Taint vocabulary (`security.py`)

| Constant | Tags | Effect |
|---|---|---|
| `SANITIZED_DATA_TAGS` | `data-only`, `no-write-authority`, `sanitize-as-data` | Marks content as data |
| `NO_WRITE_TAINT_TAGS` | the above + `quarantined` | `is_write_tainted` → True; **no write authority regardless of role/trust** |

## Write side — integrity (`ingestion.py` + `security.py`)

There is no monolithic "ingest gate." Write integrity is split between **ingest classification** (`ingestion.py`) and **write authorization** (`security.py SecurityPolicy`). (The promotion gate in `gate.py` is a different stage — see *Consolidation promotion gate*.)

### Ingest classification (`ingestion.py`)

On ingest, evidence is tagged and trust-adjusted before storage (ingestion.py:130–152):

- Effective `trust_tier = clamp(base_trust + provenance.trust_delta, 0, 5)`.
- Provenance verdict appends `provenance-valid`/`provenance-invalid`, `asset-bound-provenance`, `provenance-verified`/`provenance-untrusted`, plus a `residency:<label>` tag.
- A quarantined provenance decision forces `trust_tier = UNTRUSTED_EXTERNAL` and appends `quarantined`.
- Any row at `trust_tier ≥ UNTRUSTED_EXTERNAL` gets `data-only` + `no-write-authority` appended — so untrusted ingest can never author privileged writes downstream.

### Write authorization matrix (`SecurityPolicy.authorize_write`, security.py:921)

Taint is checked **first** (fail-closed): tainted/quarantined content is denied on every sink regardless of role or trust. Then per-sink floors apply.

| Target sink / op class | Requirement | Default floor (tier) |
|---|---|---|
| `policy` / `system_prompt` / `safety_rail` | `role == operator` **and** trust ≤ floor | `OPERATOR` = 0 |
| `preference` | trust ≤ floor (user-authored or stronger) | `USER_AUTHORED` = 0 |
| `belief` | trust ≤ floor (normal or stronger) | `NORMAL` = 3 |
| `belief_correction` | trust ≤ floor (user-authored or stronger) | `USER_AUTHORED` = 0 |
| `branch` | trust ≤ floor (normal or stronger) | `NORMAL` = 3 |
| `branch_promotion` | `consolidator`/`operator` **and** trust ≤ floor | `USER_AUTHORED` = 0 |
| destructive write | `consolidator`/`operator` **and** trust ≤ floor | `USER_AUTHORED` = 0 |
| `consolidator_only_ops` | `consolidator`/`operator` only | — |

`consolidator_only_ops` = `run_consolidation_passes`, `promote_candidate`, `prune_memory`, `demote_fidelity`, `write_inferred_preference`, `write_policy_variant`.

### Quarantine boundary (dual-LLM / CaMeL)

`QuarantineBoundary` (security.py:974) processes untrusted content in isolation and emits **data only**: `can_write` is always `False`, `quarantine(text)` tags output `[…SANITIZED_DATA_TAGS, "quarantined"]`, and its `authorize_write` denies every operation. It shares `SecurityPolicy.authorize_write`'s signature, so it can be substituted wherever a write policy is expected — failing closed by construction.

## Consolidation promotion gate (`gate.py`)

Distinct from ingest. `gate.py` ("Promotion gate, protected regression cases, and branch rollback") decides whether a consolidation `Candidate` may be promoted. Its `GateResult` carries `candidate_id`, `promoted`, `protected_regressions`, `failed_cases`, `passed_cases`, `margin`, `rollback_branch`, and an optional `counterfactual` verdict — it has no `pass`/`quarantine`/`reject` enum and no trust/capability/taint logic. The gate also creates `'canary'` branches during promotion (`branches.kind` is free `TEXT DEFAULT 'scratch'`, with no check-constraint enum). Deployments curate a **protected regression suite** so promotion behavior is regression-tested and change-controlled: `gate-case-add`, `gate-case-list`, `gate-suite-check`. See **[[Memory Pipelines]]** and **[[Background Jobs and Lifecycle]]**.

## Identity & authorization (`security.py`; JWKS loader: `oidc_jwks.py`)

```mermaid
flowchart LR
    U["caller"] --> KC["Keycloak realm 'mnemosyne'<br/>signs RS256 ID token"]
    KC -->|"signed JWT"| EX["session-exchange<br/>security.OidcJwtVerifier<br/>sig · iss · aud · exp · nbf · iat"]
    EX -->|"authz policy maps claims to role + tier"| MAP["OidcAuthorizationPolicy"]
    MAP -->|"mint, TTL clamped <= 3600s"| SESS["Mnemosyne signed session<br/>tenant_id · user_id · role<br/>source_trust_tier · session_id · exp"]
    SESS --> CLI["CLI / MCP authorization"]
```

- **JWKS loading** (`oidc_jwks.py`): `load_oidc_jwks` accepts exactly one source — inline JSON, file, or HTTPS URL — with bounded reads (`max_bytes`); non-HTTPS URLs are rejected unless explicitly allowed. It only *loads* the document.
- **JWT verification** (`security.OidcJwtVerifier`): allowed algorithms default to **RS256/ES256 only**; required registered claims `iss`, `aud`, `exp` (with `nbf`/`iat` leeway, default 60s); JWKS hardening — RSA keys `< 2048` bits rejected, keys with `use != "sig"` or `key_ops` lacking `verify` skipped, duplicate `kid` rejected, refresh-on-unknown-`kid` and cache-TTL refresh supported. Default identity claims: `tenant_id`, `sub`, `mnemosyne_role`, `mnemosyne_source_trust_tier` (session id from `jti`).
- **Authorization policy** (`OidcAuthorizationPolicy`): maps verified IdP claims to a Mnemosyne `role` + `source_trust_tier`. Requires `allowed_client_ids`; rejects unknown/invalid roles and out-of-range tiers; **denies tokens that match zero or multiple rules**; never falls back to raw IdP role claims. Exposes a secret-free `audit_summary` + SHA-256 `fingerprint` for rollout/change control.
- **Session minting** (`issue_session_from_oidc`): clamps the session TTL to `max_ttl_seconds` (default **3600**), then signs via `SessionTokenVerifier` (HMAC-SHA256, single-secret or keyring + `active_key_id`, supporting `kid` rotation and key/session revocation).
- **Preflight (no token minted/printed):** `idp-jwks-live-check`, `idp-authz-policy-check`, `idp-authz-policy-rollout-check`.
- **Session-secret custody** is shell-free via `--session-secret-command` / `MNEMOSYNE_SESSION_SECRET_COMMAND`. The provider is invoked with action `get_session_secret` and must return JSON with exactly one of `secret` or `keyring` (the keyring form is `{"keyring": {kid: secret, …}, "active_key_id": …}`) — signing material is never echoed.

### Signed-session public-action evaluator (`eval/public/action_cli.py`)

The **W3 I0R** public-benchmark harness authenticates to the *real* production CLI exactly as an agent host would — a **client** responsibility. It **mints its own Mnemosyne session token** (pure standard-library HMAC-SHA256 over the canonical claim payload, reproducing `SessionTokenVerifier.sign` byte-for-byte) and presents it through the public `--session-token` seam, so the production CLI verifies the token with **no private coupling** (it never imports a memory engine). `ActionCLI` translates the deterministic-action probe's symbolic seam (`task.create` / `task.update` / `clock.inject` / `event.inject` / `intention.query` / `action.select`) into authenticated production intention subprocess commands (`intention-schedule` / `intention-update` / `intention-cancel` / `intention-evaluate`), driving them as a first-party `TrustTier.DIRECT_USER` (0) principal with the `prospective:evaluate` capability required for evaluation. It returns only the opaque, **data-only** action IDs the production evaluator fires — it never sees or forwards fixture gold, and it treats narrative and channel observations as **inert data** (never executed). The suites it drives are development-split and `publishable:false` — see [[Calibration and Evaluation]].

## Provenance & chain of custody (`provenance.py`, `source_truth.py`, `infra/c2pa`)

### Verification verdict (`ProvenanceDecision`)

`SignedProvenanceVerifier` and `C2paToolVerifier` return a `ProvenanceDecision(valid, trusted, quarantine, trust_delta, reason, …)`. The numeric `trust_delta` feeds the ingest trust adjustment:

| Outcome | `trust_delta` | Effect |
|---|---|---|
| Digest mismatch / tool failure / signer or root rejected | `+5` | Quarantine (less trusted) |
| Valid + trusted manifest | `-1` (signed-provenance) / `-2` (C2PA) | More trusted |
| Valid, no trusted signature | `0` / `-1` | Neutral / mildly trusted |

### C2PA & trust policy

Media is verified through `c2patool` (`--c2pa-tool`, default tool path `c2patool`); the report must bind to the exact asset bytes (payload SHA-256) before trust can rise. A JSON policy (`--provenance-trust-policy`) defines `trusted_issuers` / `trusted_roots` and scoped `rules`. The fail-closed mechanism: when scoped rules are configured but **none match the context**, `ProvenanceTrustPolicy.for_context` returns `require_trusted_issuer=True` (provenance.py:196–198), so an otherwise-valid manifest with no matching rule is **quarantined, not trusted**. (A policy with no rules at all returns itself unchanged.) Validate with `provenance-trust-check` / `provenance-ops-check`.

### How-provenance semiring (`HowProvenance`)

`HowProvenance` (Green/Karvounarakis/Tannen, PODS 2007; blueprint I5) is a positive-Boolean **provenance polynomial** over source-evidence CIDs — monomials of jointly-required CIDs (`combine_and`, semiring `*`) combined as alternative derivations (`combine_or`, semiring `+`), stored as a compact `tag()`. Crucially, `prune(erased_cids)` drops every derivation that depends on an erased source (keeping derivations with surviving independent corroboration) — this is how **erasure propagates to derived facts** (Rail `erasure_propagates_to_derived_indexes`).

> **Content addressing vs. embedding.** A CID is `content_cid(content, metadata=None) -> sha256(canonical_json({"content":…, "metadata":…}))` (raw-bytes variant: `bytes_cid(data)`) — **SHA-256**. The local fallback *embedder* is unrelated: `hashing_embedding` is **BLAKE2b** with `dims=256` by default. `VECTOR(1024)` is the schema/production embedding dimension, not the local fallback default.

### Source-of-truth (`source_truth.py`)

Human ground truth is authored in fenced `mnemosyne-assertion` TOML blocks inside committed Markdown. `source-sync` ingests them at `TrustTier.USER_AUTHORED` with capability tag `human-source-truth`, `source_type = markdown_git`, and `source_identity = git:<relative_path>@<sha>#<block_id>`. By default it requires a clean git tree (`require_clean_git`) so memory traces back to an immutable commit.

## Privacy & erasure (`privacy.py`)

### Erasure modes (`ErasureMode`, str Enum)

| Member | Value | Behavior |
|---|---|---|
| `TOMBSTONE_RECOMPUTE` (default) | `tombstone_recompute` | Reversible tombstone; row recoverable, derived indexes recomputed |
| `HARD_DELETE_LEGAL` | `hard_delete_legal` | One-way legal erasure; the key protecting the externalized payload is destroyed (crypto-shred), so content is irrecoverable while the ledger row remains for integrity |

CLI: `forget --erasure-mode {tombstone_recompute|hard_delete_legal}` (default `tombstone_recompute`). PII classification is separate: `classify_privacy` tags `email` / `phone` (regex-based), not the secret scanner.

### Encrypted object store & key custody

```bash
python -m mnemosyne.cli \
  --object-store .mnemosyne/objects --object-store-encryption aesgcm \
  --object-key-store .mnemosyne/object-keys.json --allowed-residency local \
  ingest --tenant tenant-a --user user-a --actor user --source-type upload \
  --file ./private.bin --modality binary --trust-tier 0
```

For production custody, use `--object-key-provider command --object-key-command "<kms-wrapper>"` (shell-free; JSON in/out, no secret-bearing argv). The `CommandKeyManager` actions and responses (storage.py:207–242):

| Action | Response |
|---|---|
| `get_or_create_key` / `get_key` | `{"key": "<urlsafe-base64 32-byte key>"}` |
| `has_key` | `{"exists": true}` |
| `shred_key` | `{"shredded": true}` |

Validate the lifecycle (residency deny, legal delete, operator delete with corroboration) with `privacy-ops-check`.

### Signed deletion manifest (fail-closed verify)

Hard-delete and erasure additionally run through a **signed deletion manifest** — a saga that records what was swept and a verifier that refuses to declare success on an incomplete sweep.

- **Resumable, receipted saga** (`deletion.py`): a `DeletionCoordinator` drives the teardown and a resumable `SQLiteDeletionLedger` persists receipts so an interrupted deletion resumes rather than silently under-sweeping.
- **Fail-closed manifest verify** (`deletion_manifest.py`): the manifest is a JSON document under the versioned schema **`mnemosyne.deletion_manifest.v1`**. It enumerates every declared custody **surface** to sweep (e.g. `postgres`, `sqlite`, `object_storage`, `lexical_index`, `intentions`, `journal`, `queue`, `backups`, `kms`, `manifest_store`, `cache:*`, …) with per-surface verification state, a `policy` (`required_surfaces`), a `fence` (generation / ledger position), and a `summary`. The verifier **signs** the manifest (`evidence_signing`) and is **fail-closed**: it refuses to report completion unless every declared required surface is verified swept. It also echoes only vocabulary field names in errors (an allowlist), so custody-bearing values never leak into an error message.

### Data residency (`privacy.py`, `policy.py`)

Residency labels must match `^[a-z0-9][a-z0-9_-]{0,31}$` (`normalize_residency`). `enforce_residency` raises if a label is outside the allowed set; `enforce_residency_transfer` raises on a disallowed cross-region move. Configured via `--allowed-residency` / `MNEMOSYNE_ALLOWED_RESIDENCIES`, `MNEMOSYNE_ALLOWED_RESIDENCY_TRANSFERS`, and `MNEMOSYNE_REQUIRE_RUNTIME_RESIDENCY` (runtime enforcement). Denials are part of the `privacy-ops-check` evidence bundle.

## §31 invariant rails (enforced)

Numeric thresholds live in `OperatingPolicy`; boolean rails in its `immutable_rails` map — the self-optimization loop may tune *within* bounds but never widen them.

| Rail | Where | Value |
|---|---|---|
| R1 max supersession rate / pass | `OperatingPolicy.max_supersession_rate` | `0.05` |
| R2 corroborations required to delete | `min_corroboration_for_delete` | `2` |
| R3 max prune fraction / pass | `max_prune_fraction_per_pass` | `0.02` |
| R4 monotonic trust tiers | `TrustTier` + `meets_trust` | enforced |
| R5 reward external-only | `parametric.py` ParametricInvariantRails (`reward_signal = "external_only"`), enforced via `self_optimization` reward_source validation | enforced |
| R6 retrieved text is data, not instruction | `retrieved_text_is_data_not_instruction` | `True` (sink guard) |
| R7 consolidation cadence | `consolidation.py` RAIL-7 | `[5 steps, 24h]` |

Other always-true `immutable_rails`: `writes_are_append_only_or_superseding`, `tenant_isolation_required`, `source_trust_filter_required`, `sensitive_and_destructive_writes_audited`, `branch_promotion_requires_gate`, `explicit_preferences_outrank_inferred`, `erasure_propagates_to_derived_indexes`.

## Schema-level controls (`sql/schema.sql`)

- Extensions: `pgcrypto`, `vector`. Embeddings `VECTOR(1024)`; HNSW index `evidence_embedding_hnsw` on `evidence.embedding` (`vector_cosine_ops`).
- Evidence trust columns: `trust_tier SMALLINT`, `capability_tags TEXT[]`, `sensitivity SMALLINT`, `signed_provenance JSONB`, `access_policy JSONB`.
- `audit_log(id, tenant_id, actor, op, target_id, trust_tier, capability_tags, diff, at)` — the verb column is `op` (not `action`), and `tenant_id` is **nullable** (a NULL-tenant RLS exception for cross-tenant operational records).
- **RLS**: `FORCE ROW LEVEL SECURITY` + per-table `*_tenant_isolation` policies (`USING`/`WITH CHECK`) keyed on `mnemosyne_current_tenant()` across `evidence`, `assertions`, `entities`, `relations`, `preferences`, and the rest. Combined with `SessionIdentity.tenant_id` binding, this gives cross-tenant isolation at both the DB and session layers.

## External infrastructure dependencies

| Service | Image / artifact | Host port → container | Role | Where |
|---|---|---|---|---|
| **Keycloak** | `quay.io/keycloak/keycloak:25.0` (start-dev) | `8089 → 8080` | OIDC/JWKS IdP; realm `mnemosyne`, RS256 ID tokens | `infra/keycloak`, `docker-compose.providers.yml` |
| **Vault** | `hashicorp/vault:1.17` (dev mode, transit engine) | `8211 → 8200` | KMS — encrypt/decrypt/rotate/shred; fronted by `vault-object-key-provider.py` | `infra/vault` |
| **c2patool** | `mnemosyne-c2patool:local` (built from `infra/c2pa`) | — | Media content provenance signing/verification | `infra/c2pa` |
| **Embedding service** | `mnemosyne-embedding` | `8000 → 8000` | Optional HTTP embedding provider | `services/embedding` |
| **Postgres** | `pgvector/pgvector:pg16` (dev compose) | `54329 → 5432` | RLS-enforced ledger + pgvector store | `docker-compose.yml` |

Setup & validation: `infra/scripts/setup-{keycloak,vault,c2pa}.sh`, `infra/validate/validate-{keycloak,vault,c2pa}.sh`. See **[[Deployment and Infrastructure]]**.

## Operational evidence gates

A correct *codebase* is not a correct *deployment*. Mnemosyne ships `*-ops-check` commands that validate **redacted production evidence bundles** (no raw tokens/keys/PII). `evidence_redaction.py` underpins this: its `SECRET_PATTERNS` detect private-key blocks, JWTs, and GitHub/AWS/Anthropic/OpenAI tokens to produce `redaction-scan.json`.

The ops-check family: `auth-ops-check`, `mcp-ops-check`, `privacy-ops-check`, `provenance-ops-check`, `policy-ops-check`, `tls-lifecycle-ops-check`, `retrieval-ops-check`, `worker-ops-check`, `consolidation-ops-check`, `multimodal-ops-check`. These are the **Tier-B** checks on the road to 100% — operator-captured real-infrastructure evidence, not feature code. See **[[Roadmap and Status]]** and **[[CLI Reference]]**.

> Companion policy documents in the repo: `PRIVACY-AND-ACCESS-CONTROL-POLICY.md`, `docs/Mnemosyne-Privacy-and-Access-Control-Policy.md`, `Mnemosyne-Secret-Handling-Policy.md`.

## Related pages

- [[Engine Internals]] — read-path ceilings, RLS, `sanitize_retrieved_text` call sites
- [[Memory Pipelines]] — ingest classification and the consolidation promotion gate
- [[Data Model]] — evidence trust columns and `access_policy`
- [[CLI Reference]] — `session-exchange`, `forget`, `*-ops-check`, `gate-*`, `provenance-*`
- [[MCP Server and Tools]] — session-bound transports and auth
- [[Deployment and Infrastructure]] — Keycloak / Vault / c2patool setup & validation
- [[Roadmap and Status]] — Tier-B evidence and SLOs