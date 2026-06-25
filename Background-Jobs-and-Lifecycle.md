# Background Jobs & Lifecycle

Heavy work (consolidation, calibration, forgetting, media extraction, learning) happens **off the request path** on a durable job queue. This page covers the queue, the lifecycle/forgetting model, the learning loop, and shadow-mode self-optimization.

## The job queue (`queue.py`, `jobs.py`)

`queue.py` provides an `InProcessQueue` (and a Postgres-backed equivalent) with an identical lifecycle, so the local and production paths behave the same:

```mermaid
flowchart LR
    A["queued"] --> B["running (leased)"]
    B --> C{complete?}
    C -->|yes| D["complete"]
    C -->|error| E["retry (attempts++)"]
    E -->|attempts < max| A
    E -->|attempts ≥ max| F["dead"]
```

A `QueueJob` carries `kind`, `payload`, `status`, `attempts`/`max_attempts` (default 3), `last_error`, `result`, timestamps. `jobs.py` (`RuntimeJobHandlers`) dispatches each `kind` to its handler:

| Job kind | Handler | What it does |
|---|---|---|
| `consolidate` | `ConsolidationWorker.run_queue_payload()` | Evidence → projections via the 11-pass compiler + promotion gate |
| `calibrate` | `run_calibration()` | Tune conformal thresholds, compute ECE/Brier |
| `lifecycle_sweep` | `run_lifecycle_sweep()` | Apply demotion/forgetting across memories |
| `eval_suite` | `run_eval_suite()` | Run the seed harness + regression checks |
| `observability_snapshot` | `run_observability_snapshot()` | Persist metrics |
| `media_extract` | `run_media_extract()` | OCR / speech-to-text on media evidence |
| `projection_recompute` | `run_projection_recompute()` | Recompute only the projections affected by a changed CID (memoized) |

Run a bounded, supervised worker (production uses an external process manager + this loop):
```bash
python -m mnemosyne.cli --backend postgres --queue-backend postgres --queue-tenant tenant-a \
  worker-run --max-cycles 20 --idle-exit-after 2 --fail-on-dead
```
Inspect/operate the queue: `queue-enqueue`, `queue-drain`, `queue-snapshot`. Validate production worker supervision evidence with `worker-ops-check`.

## Lifecycle & graduated forgetting (`lifecycle.py`)

Memory is **bounded** by forgetting, modeled on fuzzy-trace theory: items lose fidelity in stages rather than being deleted outright.

```mermaid
flowchart LR
    V["VERBATIM"] --> ES["EXTRACTIVE_SUMMARY"] --> AG["ABSTRACTIVE_GIST"] --> ST["STATISTICAL_TRACE"]
```

Each memory has a `LifecycleState`: `tier` (FidelityTier), `salience`, `importance`, `access_count`, `last_accessed`, `must_keep`, `protected`, rehearsal schedule, `confabulation_risk`, and a `verbatim_pointer` back to the original.

- **`decayed_salience(state, now)`** computes a utility score in [0,1] from recency (exponential, or ACT-R power-law when configured), importance, and a capped access boost.
- **`demotion_decision(state, now, utility_threshold=0.18)`** demotes a memory one fidelity tier when utility drops below threshold — **unless** it is `protected` or `must_keep` (those are never demoted; their salience is refreshed). Demotion to gist/trace sets `confabulation_risk = true`.
- **Confabulation guard**: `sole_support_requires_abstention(...)` forces the retrieval path to **abstain** when the only support for an answer is a low-fidelity gist/trace flagged as risky — you don't hallucinate from a lossy memory.
- **Forgetting rails (§31):** at most **2 % of memories pruned per pass** (Rail 3); deletions need **≥2 corroborations** (Rail 2). Validate with `forgetting-policy-check` (`demote-low-utility`, `must-keep-rehearsal`, `gist-risk-abstention`).

## Learning loop (`learning.py`, `user_model.py`)

Mnemosyne learns from its own task outcomes:

```mermaid
flowchart LR
    T["trajectory_log<br/>task · steps · outcome · reward"] --> FA["attribute_failure<br/>root cause + confidence"]
    FA --> L["induce Lesson / Procedure<br/>(candidate)"]
    L --> P["promote → active<br/>(votes / success_rate)"]
    P --> RET["available to retrieval"]
```

- **Trajectories** (`trajectory-log`, `trajectory-record`, `trajectory-attribute`) capture a task's steps, outcome (success/failure), and reward. **Reward is external-only** (§31 Rail 5) — the engine cannot reward itself.
- **Lessons** and **Procedures** are induced from failures and promoted once they accumulate votes / a success rate: `lesson-induce/propose/promote/search`, `procedure-induce/propose/validate/promote/search/rollback`, `outcome-evaluate`.
- **User model** (`user_model.py`): a per-user memory model across `EPISODIC / SEMANTIC / PROCEDURAL / METACOGNITIVE` kinds, with effective capacity, retention curve, consolidation preference, and retrieval style. Surfaced via the `profile-*` commands and compressed into the `user_latent` embedding.

## Self-optimization (`self_optimization.py`)

The engine can tune its own policies — but **shadow-first** and rail-bounded. `PolicyVariant`s (e.g. retrieval ranking weights, consolidation cadence, calibration thresholds, the demotion `utility_threshold`) are evaluated against outcomes (`SelfModelRecord`, `PolicyOutcome`) **without affecting production traffic** until they prove out. A contextual-bandit recommends promotions. Constraints: shadow-only by default, immutable invariant rails, external-reward outcomes, cadence limits, tripwires. Validate with `policy-ops-check` (`--require-variant stable --require-variant recall`).

## Parametric tier (`parametric.py`)

The most powerful learned component — a trained promotion boundary — is fenced hardest:
- Requires **operator-grade** role/trust authorization before any trainer call.
- Local **mutation-rate / reward / sink / gate** rails enforced on every proposal.
- Every proposal persists rollback metadata; `parametric-rollback` reverts.
- Production trainer deployment evidence is gated by `parametric-trainer-check` (immutable `artifact_uri` + hash, protected-suite coverage, canary, rollback drill, rail report).

Commands: `parametric-propose`, `parametric-evaluate`, `parametric-rollback`.

## Observability & runtime state

- `observability.py` (`MetricsRegistry`) — counters, gauges, histograms (e.g. `projection_recompute.completed`, `media_extract.skipped`, calibration ECE/Brier/abstain counts). Snapshot to a static dashboard with `ops-report --dashboard-html …`; validate dashboards with `ops-dashboard-check`.
- `runtime_state.py` — in-process state (queue snapshot, lifecycle states, calibration sets, in-flight passes, projection memo fingerprints).
- `postgres_runtime_state.py` — the durable, multi-node equivalent (tables `mnemosyne_queue_jobs`, `…_lifecycle_state`, `…_calibration_sets`, `…_self_model_records`, `…_observability_counters`) with ACID job lease/complete/fail transitions.

See **[[Calibration and Evaluation]]** for the calibration job's math and the SLO scoreboard, and **[[Memory Pipelines]]** for how consolidation jobs are produced.
