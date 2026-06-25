# Security, Privacy & Provenance

Mnemosyne treats memory as an **adversarial** medium: sources can be malicious, content can be poisoned, retrieved text can try to act as instructions, and users have a right to be forgotten. The security model is **defense in depth** with a fail-closed default.

## Threat model at a glance

| Threat | Defense | Module |
|---|---|---|
| Memory poisoning / taint injection | Write gate (trust ceiling, capability check, quarantine) | `gate.py` |
| Prompt injection via retrieved text | Read guard marks retrieved text **data-only**, never instructions | `guard.py`, `security.py` |
| Confidentiality leak across sensitivity levels | Read guard sensitivity ceiling + `access_policy` (fail-closed) | `guard.py`, `policy.py` |
| Cross-tenant access | Postgres RLS + signed-session tenant binding | schema, `security.py` |
| Identity spoofing | OIDC/JWT verification against JWKS; signed Mnemosyne sessions | `oidc_jwks.py` |
| Tampered media / fabricated provenance | C2PA verification + signed provenance | `provenance.py`, `infra/c2pa` |
| Key compromise / erasure | Vault transit KMS, crypto-shred | `privacy.py`, `providers` |
| PII in logs / explanations | Redaction before audit/explain | `evidence_redaction.py` |
| Data residency violations | Residency allow/deny enforcement | `policy.py` |

## Trust model

Four orthogonal controls travel with every evidence/projection row (stored in the schema, enforced in code):

- **Trust tier** (`security.TrustTier`, monotonic): **T0 = most trusted** (e.g. the primary user/system) → higher numbers = less trusted (tools, external sources, scraped content). A camera capture from an external source is ingested at a high tier (the README uses `--trust-tier 5`). Trust tiers are **monotonic** — Rail 4 forbids laundering low-trust content into high-trust status.
- **Sensitivity** (S0 public → S4 secret): a **read ceiling** mapped from the caller's role. Retrieval never returns rows above the caller's ceiling.
- **Capability tags**: a per-row write-capability whitelist; a writer must hold the matching capability.
- **Access policy** (JSONB): fine-grained allow rules (tenant IDs, roles, residencies) evaluated by the read guard.

**Roles** (mapped from the IdP via authz policy): `reader`, `agent`, `consolidator`, `operator`. Higher roles get higher write authority and read ceilings; `operator` actions (e.g. hard deletes, trainer calls) require operator-grade authorization.

## Write side — integrity (`gate.py`)

Before any evidence is stored, the **write gate** returns a `GateResult` verdict:

```
pass        → store + enqueue consolidation
quarantine  → store but hide from default retrieval (suspected poison/taint)
reject      → drop
```

It validates the writer's role and source trust tier against the target's ceiling, checks `capability_tags`, and tracks taint so injected "instructions" embedded in content cannot escalate. Deployments can curate a **protected gate suite** (`gate-case-add`, `gate-case-list`, `gate-suite-check`) so the write/promotion behavior is regression-tested and change-controlled.

## Read side — confidentiality (`guard.py`, `policy.py`, `security.py`)

Retrieval ends at a **single fail-closed chokepoint**:
- Enforces the **sensitivity ceiling** (`policy.max_sensitivity`) for the caller's role.
- Evaluates each row's `access_policy` (tenant / role / residency); a non-match drops the row.
- Runs `security.sanitize_retrieved_text` to mark retrieved low-trust content as **data, never instructions** (§31 Rail 6) — the core prompt-injection defense.
- Redacts PII via `evidence_redaction.py` before anything reaches logs, audit, or `explain`.

## Identity & authorization (`oidc_jwks.py`)

```mermaid
flowchart LR
    U["caller"] --> KC["Keycloak realm 'mnemosyne'"]
    KC -->|signed JWT| EX["session-exchange<br/>oidc_jwks.py verify: sig · iss · aud · exp"]
    EX -->|mint| SESS["Mnemosyne signed session<br/>tenant_id · user_id · role<br/>source_trust_tier · jti · exp"]
    SESS --> CLI["CLI / MCP authorization"]
```

- **`session-exchange`** validates an external OIDC/JWT identity token against a configured JWKS (inline JSON, file, or HTTPS URL — insecure URLs rejected unless explicitly allowed) and mints a **bounded Mnemosyne signed-session token** used by both CLI and MCP.
- By default the verifier requires `iss`, `aud`, `exp`, and the claims `tenant_id`, `sub`, `mnemosyne_role`, `mnemosyne_source_trust_tier`. An **authz policy** can instead map IdP client/tenant/claim rules to Mnemosyne roles (`reader`/`agent`/`consolidator`/`operator`) + a trust tier; policy mode requires `allowed_client_ids`, rejects unknown/invalid roles, denies ambiguous matches, and never falls back to raw IdP claims.
- JWKS sources support bounded reads, cache-TTL refresh, and refresh-on-unknown-`kid` rotation.
- Preflight commands (no token minted/printed): `idp-jwks-live-check`, `idp-authz-policy-check`, `idp-authz-policy-rollout-check`.
- Session secret custody is shell-free via `--session-secret-command` / `MNEMOSYNE_SESSION_SECRET_COMMAND` (returns `{"secret":…}` or a keyring `{kid}`), so signing material is never echoed.

## Provenance & chain of custody (`provenance.py`, `source_truth.py`, `infra/c2pa`)

- **Signed provenance**: evidence can carry a `signed_provenance` JSONB (manifest + signer + signature + timestamp).
- **C2PA**: media is verified through `c2patool` (`--c2pa-tool c2patool`). Trust can be scoped by a JSON policy (`--provenance-trust-policy`) defining `trusted_issuers` / `trusted_roots` and scoped `rules`; when scoped rules are present, an otherwise-valid manifest with **no matching rule is quarantined**, not trusted. Validate with `provenance-trust-check` / `provenance-ops-check`.
- **Source truth** (`source_truth.py`): git history is the human source-of-record for certain ground-truth statements; `source-sync` reconciles them.

## Privacy & erasure (`privacy.py`)

Two erasure modes (`ErasureMode`):
- **Logical** — reversible soft delete (hidden, recoverable).
- **Crypto-shred** — one-way: the key protecting the externalized payload is destroyed (via Vault transit or the local key store), so the content is irrecoverable while the ledger row (`evidence.erased = true`) remains for integrity.

Encrypted local object storage for legal erasure:
```bash
python -m mnemosyne.cli \
  --object-store .mnemosyne/objects --object-store-encryption aesgcm \
  --object-key-store .mnemosyne/object-keys.json --allowed-residency local \
  ingest --tenant tenant-a --user user-a --actor user --source-type upload \
  --file ./private.bin --modality binary --trust-tier 0
```
For production key custody use `--object-key-provider command --object-key-command "<kms-wrapper>"` (shell-free; actions `get_or_create_key`, `get_key`, `has_key`, `shred_key`). Validate the full privacy lifecycle with `privacy-ops-check` (residency deny, legal delete, operator delete with corroboration).

## Data residency (`policy.py`)

`--allowed-residency` / `MNEMOSYNE_ALLOWED_RESIDENCIES` and `MNEMOSYNE_ALLOWED_RESIDENCY_TRANSFERS` constrain where data may live and move; `MNEMOSYNE_REQUIRE_RUNTIME_RESIDENCY` enforces it at runtime. Residency denials are part of the `privacy-ops-check` evidence bundle.

## External infrastructure dependencies

| Service | Role | Where |
|---|---|---|
| **Keycloak** (`quay.io/keycloak/keycloak:25.0`) | OIDC/JWKS identity provider; realm `mnemosyne` | `infra/keycloak`, `infra/docker-compose.providers.yml` |
| **Vault** (`hashicorp/vault`) | Transit KMS — wrap/unwrap/rotate/shred keys; crypto-erase | `infra/vault` |
| **c2patool** | Media content provenance signing/verification | `infra/c2pa` |

Setup & validation: `infra/scripts/setup-{keycloak,vault,c2pa}.sh`, `infra/validate/validate-{keycloak,vault,c2pa}.sh`. See **[[Deployment and Infrastructure]]**.

## Operational evidence gates

Because the *code* being correct is not the same as the *deployment* being correct, Mnemosyne ships a family of `*-ops-check` commands that validate **redacted production evidence bundles** (no raw tokens/keys/PII): `auth-ops-check`, `mcp-ops-check`, `privacy-ops-check`, `provenance-ops-check`, `policy-ops-check`, `tls-lifecycle-ops-check`, `retrieval-ops-check`, `worker-ops-check`, `consolidation-ops-check`, `multimodal-ops-check`. These are the **Tier-B** checks on the road to 100 % — see **[[Roadmap and Status]]** and **[[CLI Reference]]**.

> Companion policy documents in the repo: `PRIVACY-AND-ACCESS-CONTROL-POLICY.md`, `docs/Mnemosyne-Privacy-and-Access-Control-Policy.md`, and `Mnemosyne-Secret-Handling-Policy.md`.
