# Development Guide

How to set up, navigate, test, and contribute to Mnemosyne.

## Repository layout

```
Mnemosyne/
├── src/mnemosyne/          # the engine (~40 modules, ~35K LOC)
│   ├── cli.py              # mneme CLI (91 subcommands)
│   ├── engine.py           # MemoryEngine protocol + LocalMemoryEngine
│   ├── postgres_engine.py  # PostgresEngine (RLS, FTS, pgvector, recursive PPR)
│   ├── mcp_server.py        mcp_tools.py        # MCP server + 48-tool facade
│   ├── ingestion.py  retrieval.py  consolidation.py  belief.py  graph.py
│   ├── jobs.py  queue.py  lifecycle.py  learning.py  self_optimization.py
│   ├── calibration.py  eval.py  benchmarks.py  observability.py
│   ├── security.py  gate.py  guard.py  policy.py  privacy.py
│   ├── provenance.py  evidence_redaction.py  source_truth.py  oidc_jwks.py
│   ├── storage.py  runtime_state.py  postgres_runtime_state.py  media.py
│   ├── models.py  ids.py  text.py  user_model.py  parametric.py  prefetch.py
│   └── providers/__init__.py   # pluggable adapter registry
├── sql/schema.sql          # canonical Postgres schema
├── services/embedding/     # standalone embedding+reranker HTTP service
├── infra/                  # Keycloak / Vault / C2PA + setup/validate scripts
├── eval/                   # §33 evaluation harness, SLO datasets, calibration
├── config/drift-baseline.toml   # declared config baseline
├── tests/                  # 39 test modules
├── docs/                   # blueprint completion, privacy policy, roadmap
├── .planning/              # milestones / phases / runbooks (GSD planning)
├── docker-compose.yml      # Postgres
├── pyproject.toml          # package + extras [postgres] [mcp]
└── .github/workflows/ci.yml
```

## Dev setup

```bash
python3 -m venv .venv && . .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel pytest ruff
python -m pip install -e '.[mcp,postgres]'
```

Build sanity check (matches CI):
```bash
.venv/bin/python -m compileall -q src tests
ruff check .
python -m pytest
```

## Dependencies & philosophy

Core runtime dependency is just **`cryptography`**; `psycopg[binary]` (extra `postgres`) and `mcp` (extra `mcp`) are optional. Deliberately **absent** from the core: SQLAlchemy (raw `psycopg3` + hand-written SQL), Pydantic (stdlib dataclasses), LangChain, and Torch (only the optional embedding service uses it). Keep new code in this spirit — additive, dependency-light, and offline-capable by default.

## The test suite (`tests/`, 39 modules)

| Area | Tests |
|---|---|
| **Engine contract** | `test_engine_contract.py`, `test_shared_engine_contract.py` |
| **Backend parity** (local ≡ postgres) | `test_parity_cc_bc.py`, `test_parity_learning.py`, `test_parity_mcp.py`, `test_parity_retrieval.py`, `test_parity_security.py`, `test_runtime_parity_extensions.py` |
| **Belief & calibration** | `test_belief_and_calibration.py` |
| **Security & privacy** | `test_security_sessions.py`, `test_evidence_redaction.py`, `test_user_model_and_guards.py` |
| **Learning & attacks** | `test_learning_and_attack_suite.py` |
| **Self-optimization** | `test_self_optimization.py` |
| **Postgres (live)** | `test_postgres_engine_live.py` (self-skips without a live DB) |
| **NFRs & schema** | `test_nfrs_and_schema.py` |
| **Config drift** | `test_config_drift.py` |
| **CLI / runtime surfaces** | `test_cli_runtime_tools.py`, `test_runtime_surfaces.py`, `test_blueprint_later_phases.py` |
| **Infra hardening** | `test_infra_docker_context_hygiene.py`, `test_infra_script_hardening.py` |
| **Production evidence** | `test_production_evidence_preflight.py`, `test_production_manifest_renderer.py`, `test_production_runbook_consistency.py` |

**Parity tests are load-bearing.** Because `local` and `postgres` implement one `MemoryEngine` contract, the parity suite is what lets you develop against the fast in-memory backend and trust the Postgres deployment. Any change to engine behavior should keep both backends in lock-step.

### Running Postgres integration tests locally
```bash
docker compose up -d postgres
export MNEMOSYNE_POSTGRES_DSN=postgresql://mnemosyne:mnemosyne-local-dev@127.0.0.1:54329/mnemosyne
python -m pytest tests/test_postgres_engine_live.py
```

## CI (`.github/workflows/ci.yml`)

Two jobs run on every push/PR (Python 3.12, concurrency-cancelled per ref):
- **lint** — `ruff check .`
- **test** — install `.[mcp]`, run `pytest` (config-drift checks included) + a Postgres integration job.

Recent runs are green. Keep them that way: lint + full suite must pass before merge.

## Coding conventions

- **Match the surrounding code** — stdlib dataclasses, explicit SQL, no heavy frameworks.
- **Fail closed.** Configured remote providers and security checks must error rather than silently degrade.
- **Respect the rails.** Anything touching consolidation, deletion, trust, or reward must keep the §31 invariant rails intact (and the config-drift baseline updated). See **[[Calibration and Evaluation]]**.
- **Shell-free subprocess adapters.** External providers receive JSON on stdin and return JSON on stdout; never echo secrets in arguments or logs.
- **Provenance everywhere.** New projection types should carry `source_evidence_cids` so beliefs stay traceable.
- **Update the drift baseline** (`config/drift-baseline.toml`) and `CONFIG-DRIFT-CHECKS.md` when you add/rename a safety-relevant config knob.

## Planning & docs

- `.planning/` holds the GSD milestones/phases/runbooks driving the build.
- `docs/` holds the authoritative status: `STATE-OF-COMPLETION.md`, `ROADMAP-TO-100.md`, `BLUEPRINT-COMPLETION-PLAN.md`, the privacy policy, and ADR-style `docs/decisions/`.
- `REVIEW.md` and `CONFIG-DRIFT-CHECKS.md` at the repo root capture review findings and the drift checklist.
- The authoritative design source is the **Mnemosyne v2 Build Blueprint** (read-only, off-repo); the v2 blueprint controls implementation.

## Making a change — checklist

1. Branch from `main`.
2. Implement; keep dependencies minimal and both backends in parity.
3. `ruff check .` → clean.
4. `python -m pytest` → green (run the Postgres job if you touched the engine).
5. If you touched config/rails: update `config/drift-baseline.toml` + `CONFIG-DRIFT-CHECKS.md`.
6. If you touched a security/provenance/ops path: run the relevant `*-ops-check` / `*-soak` against evidence.
7. Open a PR.

See **[[Roadmap and Status]]** for what's actively being worked toward 100 %.
