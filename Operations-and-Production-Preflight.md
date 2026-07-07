# Operations and Production Preflight

This page is the GitHub-wiki operator reference for Tier-B evidence capture and
recapture. It mirrors the current repository runbook at
`infra/PRODUCTION-EVIDENCE.md`.

## Current Status

As of 2026-07-07, Tier-B production evidence is attested by `capture-bc10`.
Tier-A source wiring and local readiness are closed, and all 10 strict-audit
rows are `Done` because an operator captured real production-infrastructure
evidence.

Preflight and local staging remain setup proof only. The accepted production
surface is the retained `capture-bc10` bundle plus offline custody verification:
fingerprint `sha256:6dc117d6bb95e7a683915d432b2d2b21997133e9bfbd53624427a7317eeb2271`.

## Acceptance Path

The only sanctioned path for flipping or re-flipping a Tier-B row is:

1. An operator runs the existing gate against real infrastructure.
2. Evidence is captured through `deployment-soak --evidence-dir` with:
   - `validation_scope.production_validated: true`
   - `validation_scope.target_environment: "production"`
   - `validation_scope.operator_asserted: true`
3. `release-audit --require-production-validated --require-provider-forbid-local`
   passes with the required command output shape present and findings empty.
4. `production-evidence-verify` rechecks the completed bundle offline for
   custody integrity.

No new `*-ops-check` gate is needed to close these rows. Future recaptures
should reuse the same production evidence path rather than adding local tests as
a substitute.

## Required External Inputs

Use external custody paths outside the repository:

- `MNEMOSYNE_PROD_EVIDENCE_DIR`: production input-artifact directory consumed by
  manifest checks.
- `PREFLIGHT_OUT_ROOT`: optional preflight output bundle root.
- `OUT_ROOT`: full capture output bundle root.

All output roots must be new or empty and must not live inside the Mnemosyne
repository.

Copy `infra/templates/production-render.env.example` outside the repository,
fill the blank non-secret `MNEMOSYNE_PROD_*` values there, then source that
external copy before rendering the manifest.

Keep raw secrets out of `args`, `global_args`, and `MNEMOSYNE_PROD_*` values.
Provide secrets through environment variables, provider files, Vault/KMS/IdP
custody, or command-backed providers. Common runtime handles include:

- `MNEMOSYNE_POSTGRES_DSN`
- `MNEMOSYNE_IDP_TOKEN`
- `MNEMOSYNE_MCP_TOKEN`
- `MNEMOSYNE_MCP_SESSION_TOKEN`

The production wrapper rejects secret-bearing options such as `--idp-token`,
`--session-secret`, `--auth-token`, and `--password`, and it fails closed on
high-confidence secret-shaped material.

## Render the Production Manifest

From the repository root:

```bash
cp infra/templates/production-render.env.example \
  /secure/path/to/production-render.env
# Fill /secure/path/to/production-render.env outside this repository.

set -a
. /secure/path/to/production-render.env
set +a

infra/scripts/render-production-soak-manifest.sh \
  --output /secure/path/to/production-soak-manifest.json
```

The renderer fails closed on:

- missing `MNEMOSYNE_PROD_*` placeholders
- unresolved placeholders in the rendered manifest
- repository-local output paths, unless explicitly overridden for non-production
  testing
- manifests whose command set does not match the frozen production release
  profile

## Preflight

Run preflight first when preparing an operator handoff:

```bash
PREFLIGHT_OUT_ROOT=/secure/path/to/preflight-bundle \
infra/scripts/capture-production-evidence.sh \
  --preflight-only \
  /secure/path/to/production-soak-manifest.json \
  "$PREFLIGHT_OUT_ROOT"
```

Preflight validates production scope, exact command coverage, absence of
unresolved placeholders, absence of secret-bearing CLI options, absolute
external custody paths, and manifest-referenced input artifacts.

Accepted input artifacts are copied into `OUT_ROOT/input-artifacts/` with
per-file size and SHA-256 metadata. The copied operator manifest is rewritten to
point at those staged snapshots, so later mutation of the original external
source paths cannot change the capture inputs.

Preflight writes:

- `preflight.json`
- `redaction-scan.json`
- `source-soak-manifest.json`
- `operator-soak-manifest.json`

The staged input snapshot tree is scanned again and fails closed on symlink
escapes, high-confidence secret material, non-UTF-8 files, skipped files, or
over-limit input files.

## Full Capture

Run full production capture only against real production-equivalent
infrastructure:

```bash
OUT_ROOT=/secure/path/to/production-evidence-bundle \
infra/scripts/capture-production-evidence.sh \
  /secure/path/to/production-soak-manifest.json \
  "$OUT_ROOT"
```

The wrapper performs:

1. production-scope and exact-profile validation
2. input artifact snapshotting and redaction scanning
3. `deployment-soak --evidence-dir`
4. `release-audit --evidence-manifest ... --require-production-validated --require-provider-forbid-local`
5. final bundle manifest creation with retained artifact size/SHA-256 hashes

The resulting `summary.json` records the `bundle_fingerprint`; retain the
external fingerprint record for reviewer handoff.

## Offline Custody Verification

After capture, recheck the completed bundle without contacting production:

```bash
"$PYTHON" -m mnemosyne.cli production-evidence-verify \
  /secure/path/to/production-evidence-bundle \
  --fingerprint-record /secure/path/to/bundle-fingerprint.json
```

The verifier rechecks:

- `summary.json`
- `preflight.json`
- `redaction-scan.json`
- `operator-soak-manifest.json`
- `bundle-manifest.json`
- retained artifact sizes and SHA-256 hashes
- captured `release-audit.json`
- staged input artifact metadata
- a fresh offline `release-audit` replay over `evidence/manifest.json`

This is custody hygiene only. It does not create production evidence, rerun
`deployment-soak`, or mark any strict-audit row `Done`.

## Tier-B Rows

The production bundle must prove the relevant row with real operator evidence:

| Row | Area | Required signal |
|---|---|---|
| 1 | Production Postgres retrieval | `retrieval-ops-check` plus provider-backed Postgres/ParadeDB/AGE/pgvector evidence |
| 2 | Tenant isolation and auth | `auth-ops-check`, IdP/JWKS, Vault/KMS, TLS evidence |
| 3 | CLI/MCP runtime | hosted MCP endpoint soak evidence |
| 4 | Consolidation role pipeline | consolidation/provider evidence |
| 5 | Signed provenance | C2PA trust-root evidence |
| 6 | Multimodal retrieval | production extractor/embedder/object-store evidence |
| 7 | Privacy and erasure | `privacy-ops-check`, `policy-ops-check`, legal-erasure evidence |
| 8 | Observability dashboards | `ops-report`, `ops-dashboard-check`, hosted dashboard evidence |
| 9 | Parametric tier | `parametric-trainer-check`, hosted trainer, protected-suite, rollback evidence |
| 10 | Live parity suite | full production-adapter suite and `belief-revision-check` |

See [[Roadmap and Status]] for the current Partial/Done split and
[[Deployment and Infrastructure]] for local-staging infrastructure details.
