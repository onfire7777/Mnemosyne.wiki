# Development Guide

How to set up, navigate, test, and contribute to Mnemosyne. This page leads with the dev loop (run tests, run a subset, run Postgres integration), then covers layout, dependencies, CI, conventions, and the change checklist. Every number, path, and command below is grounded in the source at HEAD.

## TL;DR dev loop

```bash
# 1. one-time setup (Python >= 3.12 is a HARD floor; 3.11 fails to install)
python3 -m venv .venv && . .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel pytest ruff
python -m pip install -e '.[mcp,postgres]'

# 2. local pre-flight (superset of CI — see note below)
ruff check .                       # CI lint job
python -m pytest                   # CI test job (whole suite; live-PG tests self-skip)
python -m pytest tests/test_config_drift.py -q   # CI explicit drift gate
```

`pyproject.toml` sets `[tool.pytest.ini_options]` → `addopts = "-q"`, `testpaths = ["tests"]`, `pythonpath = ["src"]`. The `pythonpath` entry means **`python -m pytest` resolves `mnemosyne` from `src/` without installing the package** — so a bare `pytest` works even before `pip install -e`. (Installing the extras is still required for the `mcp` / `postgres` code paths.)

> **"Superset of CI", not "matches CI".** CI runs only `ruff check .` and `python -m pytest` (plus an explicit `pytest tests/test_config_drift.py`). It does **not** run `compileall`. If you want a fast syntax gate locally, `python -m compileall -q src tests` is fine, but it is extra — not part of CI.

## Running tests

| Goal | Command |
|---|---|
| Whole suite (top-level + `tests/completion/`) | `python -m pytest` |
| One module | `python -m pytest tests/test_engine_contract.py` |
| One test by name | `python -m pytest tests/test_engine_contract.py -k partial_name` |
| Match a pattern across the suite | `python -m pytest -k "parity and security"` |
| The §31 rail conformance tests only | `python -m pytest tests/completion/rails -q` |
| The explicit drift gate (also run standalone in CI) | `python -m pytest tests/test_config_drift.py -q` |
| Postgres-backed live tests (need a DSN, see below) | `python -m pytest tests/test_postgres_engine_live.py -q` |

The suite totals **39 test modules** = **25 directly under `tests/`** + **14 under `tests/completion/`**. `find tests -name 'test_*.py' | wc -l` → 39; `ls tests/test_*.py | wc -l` → 25.

## The test suite

### Top-level (`tests/*.py`, 25 modules)

| Area | Tests |
|---|---|
| **Engine contract** | `test_engine_contract.py`, `test_shared_engine_contract.py` |
| **Backend parity** (local ≡ postgres) | `test_parity_cc_bc.py`, `test_parity_learning.py`, `test_parity_mcp.py`, `test_parity_retrieval.py`, `test_parity_security.py`, `test_runtime_parity_extensions.py` |
| **Belief & calibration** | `test_belief_and_calibration.py` |
| **Security & privacy** | `test_security_sessions.py`, `test_evidence_redaction.py`, `test_user_model_and_guards.py` |
| **Learning & attacks** | `test_learning_and_attack_suite.py` (exercises `src/mnemosyne/attack_suite.py`) |
| **Self-optimization** | `test_self_optimization.py` |
| **Postgres (live)** | `test_postgres_engine_live.py` (self-skips without a live DB) |
| **NFRs & schema** | `test_nfrs_and_schema.py` |
| **Config drift** | `test_config_drift.py` |
| **CLI / runtime surfaces** | `test_cli_runtime_tools.py`, `test_runtime_surfaces.py`, `test_blueprint_later_phases.py` |
| **Infra hardening** | `test_infra_docker_context_hygiene.py`, `test_infra_script_hardening.py` |
| **Production evidence** | `test_production_evidence_preflight.py`, `test_production_manifest_renderer.py`, `test_production_runbook_consistency.py` |

### `tests/completion/` (14 modules) — SLO and rail conformance

These back the headline SLOs and the safety rails the conventions tell you to respect. They are easy to miss because they live in a subtree, but they are part of `python -m pytest`.

| Path | Proves |
|---|---|
| `rails/test_supersession_rate.py` | **§31 R1** — `max_supersession_rate` ≤ 0.05 / pass |
| `rails/test_min_corroboration_for_delete.py` | **§31 R2** — ≥ 2 independent corroborations before hard delete |
| `rails/test_prune_fraction.py` | **§31 R3** — `max_prune_fraction_per_pass` ≤ 0.02 |
| `rails/test_monotonic_trust.py` | **§31 R4** — active fact only superseded by ≥-trust-tier evidence |
| `rails/test_reward_signal_external_only.py` | **§31 R5** — optimizer cannot edit reward/verifier/eval suite |
| `rails/test_untrusted_to_system_prompt.py` | **§31 R6** — retrieved text is data, never routed into the system prompt |
| `rails/test_consolidation_cadence_bounds.py` | **§31 R7** — consolidation cadence within `[5 steps, 24h]` |
| `rails/test_parametric_rail_gate.py` | Structural rail enforcement at the parametric-tier promotion gate (`parametric.py`) |
| `security/test_poison_corpus.py` | Memory-poisoning corpus — protected regression (poison-block SLO) |
| `provenance/test_c2pa_infra_trust_policy.py` | Infra C2PA trust path trusts a positive asset (P0 regression) |
| `erasure/test_corroborated_erasure.py` | Corroborated-erasure round-trip through the public surface |
| `portability/test_cross_engine_parity.py` | Broadened local↔Postgres portability (G8 / NFR portability) |
| `scope/test_scope_conformance.py` | FR-20/FR-21 scope-conformance checks |
| `test_keycloak_oidc_interop.py` | Real-Keycloak OIDC interop evidence (infra E2E) |

**Parity tests are load-bearing.** Because `local` and `postgres` implement one `MemoryEngine` contract, the parity suite (`test_parity_*.py`, `test_shared_engine_contract.py`, `test_runtime_parity_extensions.py`, plus `completion/portability/test_cross_engine_parity.py`) is what lets you develop against the fast in-memory backend and trust the Postgres deployment. Any engine-behavior change must keep both backends in lock-step. See **[[Engine Internals]]**.

## Running Postgres integration tests locally

```bash
docker compose up -d postgres
export MNEMOSYNE_POSTGRES_DSN=postgresql://mnemosyne:mnemosyne-local-dev@127.0.0.1:54329/mnemosyne
python -m pytest tests/test_postgres_engine_live.py -q
```

Two gotchas:

- **Port 54329 is deliberate.** `docker-compose.yml` maps host **`54329` → container `5432`** to avoid clashing with a local Postgres on the default port. CI uses the in-network default `localhost:5432` (the DSN in `ci.yml`). The two DSNs differ only in host and port for that reason — `127.0.0.1:54329` locally vs `localhost:5432` in CI; user, password, and database are identical.
- **Schema is applied only on a *fresh* volume.** Compose mounts `sql/schema.sql` into `/docker-entrypoint-initdb.d/`, which Postgres runs **once, when the data volume is empty**. If you reuse the named `mnemosyne-postgres` volume, the schema is **not** re-applied. After a schema change, either recreate the volume (`docker compose down -v && docker compose up -d postgres`) or load it by hand: `psql "$MNEMOSYNE_POSTGRES_DSN" -f sql/schema.sql` (this is exactly what the CI `postgres` job does).

## CI (`.github/workflows/ci.yml`)

CI runs on pushes to `main`, all pull requests, manual dispatch, and a nightly
schedule. Per-ref concurrency cancels stale in-progress runs. Environments are
locked with `uv`; actions and the Postgres service image are SHA-pinned.

**Required merge jobs:**

| Job | What it does |
|---|---|
| **Lint (ruff)** | `uv sync --locked --group dev`, then `uv run --locked ruff check .`. |
| **Unit + drift checks** | Locked MCP/dev environment; full pytest, explicit config-drift replay, G0 preregistration replay, and native/pure parity when Rust is available. |
| **Provider conformance** | Python provider contracts, embedding-service fallback self-test, and Rust provider-sidecar tests. |
| **Postgres integration** | Loads `sql/schema.sql` into the pinned pgvector/Postgres service and runs the live Postgres suite. |
| **Native wheels (macos-14)** | Builds and smoke-tests the arm64 `abi3-py312` wheel. |
| **Native wheels (ubuntu-latest)** | Builds and smoke-tests the x86_64 `abi3-py312` wheel. |

The seeded DST/chaos job runs only on nightly/manual events and remains
non-gating while it soaks. A red nightly must retain a reproducible seed; it
does not authorize bypassing required PR jobs.

## Public regression (`.github/workflows/public-regression.yml`)

The fixed public-contract regression runs weekly and by manual dispatch on
`main`. It executes the deterministic LongMemEval, HippoRAG,
MemoryAgentBench, and BEAM source-contract tests with
`cancel-in-progress: false`. A passing manual run proves the workflow is
operable; only a retained real `schedule` event proves the scheduled-cadence
part of `BENCH-007`.

This workflow is development regression only. It performs no official upstream
benchmark run, publishes no result, and cannot change headline or leaderboard
eligibility.

## Repository layout

The engine is `src/`-layout: `[tool.setuptools.packages.find] where = ["src"]`, and two console-script entry points are declared in `[project.scripts]` — **`mneme` → `mnemosyne.cli:main`** (CLI) and **`mneme-mcp` → `mnemosyne.mcp_server:main`** (MCP server). Add a CLI command in `cli.py` (via `add_parser`) or an MCP tool in `mcp_tools.py`; both surfaces are dispatched from those two entry points.

```
Mnemosyne/
├── src/mnemosyne/          # the engine (41 .py files, ~35,283 lines recursive: 40 top-level modules + providers/__init__.py)
│   ├── cli.py              # mneme CLI (119 subcommands)
│   ├── engine.py           # MemoryEngine protocol + LocalMemoryEngine (in-memory); route() + RoutePlan
│   ├── postgres_engine.py  # PostgresEngine (RLS, FTS, pgvector, recursive PPR, as_of)
│   ├── mcp_server.py       # mneme-mcp entry point + transports
│   ├── mcp_tools.py        # 59-tool MCP facade (TOOL_SPEC)
│   ├── ingestion.py        # capture → evidence
│   ├── retrieval.py        # hybrid retrieval + provider adapters
│   ├── consolidation.py    # warm-loop consolidation worker (11 role passes)
│   ├── belief.py           # belief revision (ATMS labels)
│   ├── graph.py            # entity/relation graph + PPR
│   ├── jobs.py             # background job kinds
│   ├── queue.py            # durable job queue
│   ├── lifecycle.py        # fidelity tiers + rehearsal/demotion
│   ├── learning.py         # lessons / procedures
│   ├── attack_suite.py     # adversarial corpus (driven by test_learning_and_attack_suite)
│   ├── self_optimization.py# cold-loop tuning + OperatingPolicy.immutable_rails
│   ├── parametric.py       # ParametricInvariantRails promotion gate
│   ├── calibration.py  eval.py  benchmarks.py  observability.py
│   ├── security.py  gate.py  guard.py  policy.py  privacy.py
│   ├── provenance.py  evidence_redaction.py  source_truth.py  oidc_jwks.py
│   ├── storage.py  runtime_state.py  postgres_runtime_state.py  media.py
│   ├── models.py  ids.py  text.py  user_model.py  prefetch.py
│   └── providers/__init__.py   # pluggable adapter registry
├── sql/schema.sql          # canonical Postgres schema (pgcrypto + vector)
├── services/embedding/     # standalone embedding+reranker HTTP service (the only Torch user)
├── services/answering-ort/ # W5 compact-answering ONNX (ort) sidecar — fail-closed skeleton (Rust)
├── infra/                  # Keycloak / Vault / C2PA + infra/scripts/ setup & evidence capture
├── eval/                   # evaluation harness, SLO datasets, calibration
├── config/drift-baseline.toml   # declared config baseline (drift snapshot)
├── tests/                  # 25 modules + tests/completion/ (14 modules) = 39
├── docs/                   # status, roadmap, architecture, decisions, privacy policy
├── .planning/              # GSD milestones / phases / runbooks / parity audit
├── docker-compose.yml      # local Postgres (pgvector/pgvector:pg16, host 54329)
├── pyproject.toml          # package + extras [postgres] [mcp]
├── REVIEW.md  CONFIG-DRIFT-CHECKS.md   # review findings + drift checklist
└── .github/workflows/ci.yml
```

## Dependencies & philosophy

Core runtime dependency is exactly **`cryptography>=42`**. The only optional extras are **`postgres` → `psycopg[binary]>=3.2`** and **`mcp` → `mcp>=1.28,<2`**. Deliberately **absent** from `src/`: SQLAlchemy (raw `psycopg3` + hand-written SQL), Pydantic (stdlib dataclasses), LangChain, and Torch — Torch appears only in `services/embedding/requirements.txt` for the optional embedding service, never imported by the engine. The local fallbacks match this spirit: the offline embedder is a deterministic BLAKE2b hashing embedding (`text.py`, default `dims=256`), distinct from the production schema dimension `VECTOR(1024)`. Keep new code additive, dependency-light, and offline-capable by default. See **[[Configuration]]** and **[[Architecture Overview]]**.

## Consolidation passes (don't reorder casually)

`DEFAULT_CONSOLIDATION_PASSES` in `consolidation.py` is exactly these 11 role passes, in this order. Touching them is rail-relevant work — see **[[Memory Pipelines]]** and **[[Background Jobs and Lifecycle]]**.

```mermaid
flowchart LR
  R["replayer"] --> E["extractor"] --> RS["resolver"] --> BR["belief_reviser"]
  BR --> SI["skill_inducer"] --> LD["lesson_distiller"] --> SUM["summarizer"]
  SUM --> F["forgetter"] --> EMB["embedder"] --> PG["promotion_gate"]
  PG --> UM["user_model_updater"]
```

`extractor` and `resolver` each run **once** over the prioritized evidence set; only `belief_reviser` runs **per candidate** (via `run_job` + the promotion gate). The run is bounded by the `MutationRailBudget` (defined in `consolidation.py`) and the §31 cadence rail `[5 steps lower, 24h upper]`. There is no "detect contradictions", "RAPTOR pass", or "projection recompute pass" in this list.

## Schema at a glance

`sql/schema.sql` requires extensions `pgcrypto` and `vector`. Production embeddings are `VECTOR(1024)`; the `evidence.embedding` (and `assertions.embedding`) columns get an **HNSW** index with `vector_cosine_ops`. RLS is keyed on `mnemosyne_current_tenant()` and enforced on every tenant-scoped table (the `tenants` registry has no `tenant_id` and is exempt). Tables created by the schema:

`tenants`, `branches`, `evidence`, `assertions`, `justifications`, `entities`, `entity_aliases`, `relations`, `graph_ppr_cache`, `contradictions`, `procedures`, `lessons`, `preferences`, `user_latent`, `trajectories`, `self_model`, `eval_cases`, `resources`, `merges`, `deletion_log`, `conformal_calibration`, `audit_log`, `runtime_jobs`, `runtime_state`, `working_memory`, `intentions`, `intention_firing_receipts`, `intention_firing_receipts_v2` — **28 tables in total**. Full column-level detail lives in **[[Data Model]]**.

## Coding conventions

- **Match the surrounding code** — stdlib dataclasses, explicit SQL, no heavy frameworks.
- **Fail closed.** Configured remote providers and security checks must error rather than silently degrade. Local deterministic fallbacks exist for dev, but a `postgres`/production topology that silently resolves to a fallback is drift (caught by `retrieval-ops-check`).
- **Respect the rails.** Anything touching consolidation, deletion, trust, or reward must keep the seven §31 invariant rails intact — and the changes must still pass `tests/completion/rails/*`. See **[[Security Privacy and Provenance]]** and **[[Calibration and Evaluation]]**.
- **Shell-free subprocess adapters.** External providers receive JSON on stdin and return JSON on stdout; never put secrets in argv or logs.
- **Provenance everywhere.** New projection types (assertions / relations / preferences) should carry `source_evidence_cids` so beliefs stay traceable.
- **Update the drift baseline.** If you add/rename a safety-relevant config knob, update both `config/drift-baseline.toml` and `CONFIG-DRIFT-CHECKS.md`. **`tests/test_config_drift.py` fails CI** if a rail name, tunable default, or authority op in the running code no longer matches the committed snapshot — so a knob change without a baseline update is a red build, not a silent pass. (`test_config_drift.py` compares live `OperatingPolicy` defaults against the baseline; `CONFIG-DRIFT-CHECKS.md` is the human checklist.)

## Planning & docs

- `.planning/` holds the GSD milestones/phases/runbooks driving the build, and the controlling parity audit (`STRICT-BLUEPRINT-PARITY-AUDIT.md`).
- `docs/` holds status and design notes. **`ROADMAP-TO-100.md` is the controlling SLO/completion doc** (and the authoritative record of the Wave-5 definitive run that proves the SLOs, incl. ECE 0.0063); `STATE-OF-COMPLETION.md` is the historical scoreboard. Also present: `ARCHITECTURE-OVERVIEW.md`, `BLUEPRINT-COMPLETION-PLAN.md`, `CODEX-RECONCILIATION.md`, `TIER-B-LOCAL-REAL-SERVICE-EVIDENCE-2026-06-24.md`, the privacy policy (`Mnemosyne-Privacy-and-Access-Control-Policy.md`), and ADR-style `docs/decisions/`. (`KEYSTONE_PROOF.md` is a *superseded* historical run — it records a failing ECE of 0.20 — and is not current SLO evidence.)
- `REVIEW.md` and `CONFIG-DRIFT-CHECKS.md` at the repo root capture review findings and the drift checklist.
- The authoritative design source is the **Mnemosyne v2 Build Blueprint** (read-only, off-repo); it controls implementation.

See **[[Roadmap and Status]]** for current status. Tier-B operator-captured real-infrastructure evidence is now attested by `capture-bc10`; future work should preserve that evidence path rather than replacing it with local-only tests.

## Ops-check / soak scripts (Tier-B evidence)

Step 6 of the checklist runs `*-ops-check` / `*-soak` flows. These live under **`infra/scripts/`** and produce the real-infrastructure evidence bundles that make up the remaining completion work (real IdP/Keycloak, Vault/KMS, ParadeDB/Apache AGE, hosted embedding/reranker, C2PA trust roots). Relevant entry points:

| Script (`infra/scripts/`) | Purpose |
|---|---|
| `setup-all.sh`, `setup-keycloak.sh`, `setup-vault.sh`, `setup-c2pa.sh` | Stand up the local real-service stack (Vault on host port 8211 → container 8200) |
| `keycloak-token.sh` | Mint an OIDC token for interop runs |
| `capture-local-evidence.sh` | Capture a local evidence bundle |
| `capture-production-evidence.sh` | Capture a production evidence bundle (feeds `retrieval-ops-check`, `auth-ops-check`, `provenance-ops-check`) |
| `render-production-soak-manifest.sh` | Render the production-soak manifest checked by `test_production_manifest_renderer.py` |
| `up.sh` / `down.sh` | Bring the infra stack up/down |

See **[[Deployment and Infrastructure]]** for how these tie into deployment-soak and release-audit.

## Making a change — checklist

1. Branch from `main` (pushes to non-`main` branches don't run CI; a PR does).
2. Implement; keep dependencies minimal and both backends in parity.
3. `ruff check .` → clean.
4. `python -m pytest` → green (run the Postgres job locally if you touched the engine).
5. If you touched config/rails: update `config/drift-baseline.toml` + `CONFIG-DRIFT-CHECKS.md`, then confirm `python -m pytest tests/test_config_drift.py -q` and `tests/completion/rails` pass.
6. If you touched a security/provenance/ops path: run the relevant `infra/scripts/*` ops-check/soak against an evidence bundle.
7. Open a PR.

## Related pages

- **[[Architecture Overview]]** — how the modules fit together
- **[[Engine Internals]]** — the `MemoryEngine` contract both backends implement, plus `route()` / `RoutePlan`
- **[[Configuration]]** — config layers, rails, and the drift model
- **[[Calibration and Evaluation]]** — the SLOs these tests defend
- **[[Deployment and Infrastructure]]** — the ops-check / soak / Tier-B evidence flow
- **[[Roadmap and Status]]** — completion status and remaining work
