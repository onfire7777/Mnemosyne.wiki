# Background Jobs and Lifecycle

Heavy maintenance — consolidation, calibration, graduated forgetting, media extraction, evaluation, and learning — runs **off the request path** on a durable, tenant-scoped job queue. This page documents the queue, the fidelity-tiered lifecycle/forgetting model, the learning loop, shadow-mode self-optimization, the fenced parametric tier, and the observability and runtime-state plumbing that ties them together.

> **Naming convention.** This page distinguishes three kinds of identifiers: `job_kind` strings (the literal value stored in a job payload, e.g. `consolidate_evidence`), Python symbols (`ClassName.method`), and CLI subcommands (`worker-run`). Job-kind strings are copy-pasteable into payloads exactly as written.

## The job queue (`queue.py`, `jobs.py`)

`queue.py` provides two interchangeable queues with an identical lifecycle so the local-first and production paths behave the same:

- **`InProcessQueue`** — an in-memory `deque`-ordered queue for local CLI/MCP runs and tests.
- **`PostgresQueue`** — a tenant-scoped durable queue backed by PostgreSQL row leasing (raises `PostgresQueueUnavailableError` — "Install mnemosyne-memory[postgres] to use PostgresQueue." — if the optional `mnemosyne-memory[postgres]` extra is absent).

Both are driven by the shared **`QueueWorker`** runner (`run_once` / `drain`, `queue.py:343-403`), which leases a job, dispatches it to the registered handler, and records `complete` or `fail`.

### Job lifecycle

```mermaid
flowchart LR
    A["queued"] --> B["running (leased, attempts++)"]
    B --> C{"handler result"}
    C -->|"success"| D["complete"]
    C -->|"error and attempts < max_attempts"| E["retry (re-enqueued)"]
    C -->|"error and attempts >= max_attempts"| F["dead"]
    E --> B
```

The PostgreSQL `runtime_jobs` table enforces the same state set with a `CHECK (status IN ('queued','running','retry','complete','dead'))` constraint (`queue.py:139-140`).

Key mechanics (so the diagram is unambiguous):

- **`attempts` is incremented at lease time, not at failure** — `InProcessQueue.lease()` sets `status='running'` and `attempts += 1` (`queue.py:63-64`); the Postgres path does the same with `UPDATE ... SET status='running', attempts = attempts + 1` (`queue.py:235-238`).
- **`fail(job_id, error)`** sets `status='dead'` when `attempts >= max_attempts`, otherwise `status='retry'` and re-enqueues the job (`queue.py:74-82`).
- **`PostgresQueue` is concurrency-safe** via `SELECT id ... WHERE status IN ('queued','retry') ORDER BY created_at ASC, id ASC FOR UPDATE SKIP LOCKED LIMIT 1`, then a follow-up `UPDATE ... SET status='running'` (`queue.py:198-246`). All access is tenant-isolated by the RLS policy `runtime_jobs_tenant_isolation` under forced row-level security (`queue.py:156-165`). This is the concrete mechanism behind the ACID lease / complete / fail transitions.

### QueueJob fields

`QueueJob` is a `dataclass` (`queue.py:14-25`):

| Field | Type / default | Notes |
|---|---|---|
| `kind` | `str` | One of the registered job kinds below. |
| `payload` | `dict` | Job inputs (tenant, branch, CIDs, options). |
| `status` | `str = "queued"` | `queued → running → {complete \| retry \| dead}`. |
| `attempts` | `int = 0` | Incremented on each lease. |
| `max_attempts` | `int = 3` | After this many leases, a failure becomes `dead`. |
| `last_error` | `str \| None` | Last handler error string. |
| `result` | `Any \| None` | Handler `RuntimeJobResult` dict on success. |
| `id`, `created_at`, `updated_at` | generated | UUID + UTC timestamps. |

### Registered job kinds and handlers

`RuntimeJobHandlers.handlers()` (`jobs.py:86-95`) maps each `kind` string to a handler:

| Job kind (literal) | Handler | What it does |
|---|---|---|
| `consolidate_evidence` | `ConsolidationWorker.run_queue_payload` | Compiles evidence into projections via the 11-pass consolidation compiler, whose **promotion gate** (pass 10) guards durable writes before the final `user_model_updater` pass (see [Consolidation passes](#the-11-consolidation-passes)). |
| `calibrate` | `RuntimeJobHandlers.run_calibration` | Tunes the per-memory-type **conformal threshold** and surfaces coverage / false-accept-rate / abstention-rate metrics (`jobs.py:270-328`). It does **not** compute ECE or Brier — those belong to the eval-suite / SLO path. See [[Calibration and Evaluation]]. |
| `lifecycle_sweep` | `RuntimeJobHandlers.run_lifecycle_sweep` | Runs spaced-repetition **rehearsal then demotion** over a batch of lifecycle states; reports `demoted` and `rehearsed` counts (`jobs.py:330-357`). |
| `eval_suite` | `RuntimeJobHandlers.run_eval_suite` | Runs the fixed seed regression harness (`run_seed_suite`); `passed = (failed == 0)` (`jobs.py:359-374`). |
| `observability_snapshot` | `RuntimeJobHandlers.run_observability_snapshot` | Captures the current queue snapshot + metrics snapshot (`jobs.py:376-385`). |
| `media_extract` | `RuntimeJobHandlers.run_media_extract` | OCR / speech-to-text over a media evidence row, then derives + enqueues downstream work (see below). |
| `projection_recompute` | `RuntimeJobHandlers.run_projection_recompute` | Recomputes only the projections affected by changed evidence CIDs; SHA-256-memoized (see below). |

The string constants live next to their handlers: `CONSOLIDATE_EVIDENCE_JOB` and `DEFAULT_CONSOLIDATION_PASSES` in `consolidation.py` (`consolidation.py:24-37`); `MEDIA_EXTRACT_JOB` in `media.py`; `CALIBRATE_JOB`, `LIFECYCLE_SWEEP_JOB`, `EVAL_SUITE_JOB`, `OBSERVABILITY_SNAPSHOT_JOB`, `PROJECTION_RECOMPUTE_JOB` in `jobs.py:32-36`.

#### `media_extract` does more than transcription

`run_media_extract` (`jobs.py:156-268`) skips with `media_extract.skipped` / `media_extract.empty` when there is no content pointer or no extracted text. On a successful extraction it:

1. Derives a **new `text` Evidence row** from the extracted text.
2. **Escalates trust** to at least `AUTHENTICATED` (`max(source_trust, AUTHENTICATED)`, `jobs.py:193`); if the result is `>= UNTRUSTED_EXTERNAL` it also tags `data-only` and `no-write-authority`.
3. Stamps capability tags `derived-from-media`, `tool-authored`, `source:media-extraction`.
4. Adds a `media-derived-text` **relation** from the source CID to the derived CID.
5. **Enqueues a follow-up `consolidate_evidence` job** for the derived text, so extracted media flows through the normal consolidation pipeline.

> `AUTHENTICATED` and `UNTRUSTED_EXTERNAL` are rungs on the `TrustTier` 0–5 ladder (0 = most trusted: `DIRECT_USER`/`USER_AUTHORED`/`OPERATOR`; 1 `VERIFIED`; 2 `AUTHENTICATED`; 3 `NORMAL`, the default; 4 `LOW`; 5 `UNTRUSTED_EXTERNAL`/`UNTRUSTED`). See [[Security Privacy and Provenance]].

#### `projection_recompute` is fingerprint-memoized

`run_projection_recompute` (`jobs.py:97-154`) walks the tenant snapshot to compute the changed → affected → surviving evidence CIDs and affected projections, then memoizes on a **SHA-256 fingerprint** over `(tenant, branch, changed/affected/surviving CIDs, affected projections, passes, enqueue flag)` (`jobs.py:454-475`). The memo set `_projection_recompute_memo` lives on `RuntimeJobHandlers` (`jobs.py:73`), not in `RuntimeState`. A memo hit (`projection_recompute.memo_hit`) skips re-enqueuing; `force_recompute=true` bypasses the memo. On a miss it enqueues **one `consolidate_evidence` job per surviving CID**.

### Running and operating the queue

Run a bounded, supervised worker (production wraps this loop in an external process manager):

```bash
python -m mnemosyne.cli --backend postgres \
  --queue-backend postgres --queue-tenant tenant-a \
  worker-run --max-cycles 20 --idle-exit-after 2 --fail-on-dead
```

The queue tenant and backend are **global** flags (`--queue-tenant`, `--queue-backend`), supplied before the subcommand.

| Command | Purpose |
|---|---|
| `worker-run` | Drain the queue with bounds (`--max-cycles`, `--idle-exit-after`, `--fail-on-dead`, `--kind`, `--limit`, `--poll-interval`). |
| `queue-enqueue` / `queue-drain` / `queue-snapshot` | Enqueue a job, drain N jobs, or print the status histogram. |
| `worker-ops-check` | Validate production worker-supervision evidence. |

### The 11 consolidation passes

The `consolidate_evidence` handler runs `DEFAULT_CONSOLIDATION_PASSES` (`consolidation.py:25-37`) — exactly 11 passes, in order:

```mermaid
flowchart LR
    R["replayer"] --> EX["extractor"] --> RE["resolver"] --> BR["belief_reviser"]
    BR --> SI["skill_inducer"] --> LD["lesson_distiller"] --> SU["summarizer"]
    SU --> FO["forgetter"] --> EM["embedder"] --> PG["promotion_gate"] --> UM["user_model_updater"]
```

The pipeline is not uniformly per-candidate: `candidate_extractor.extract()` and `entity_resolver.resolve()` each run **once** over the prioritized evidence set to produce candidates (`consolidation.py:343-357`), after which **only `belief_reviser`** gates each candidate individually via `run_job()` + the promotion gate (`consolidation.py:358-377`). Each pass is bounded by the `MutationRailBudget` and the §31 consolidation-cadence rail `[5 steps lower, 24h upper]` (`consolidation.py:245`). See [[Memory Pipelines]] for the per-role provider defaults and the full compiler contract.

## Lifecycle and graduated forgetting (`lifecycle.py`)

Memory is **bounded** by forgetting, modeled on fuzzy-trace theory: items lose fidelity in stages rather than being deleted outright.

```mermaid
flowchart LR
    V["VERBATIM"] --> ES["EXTRACTIVE_SUMMARY"] --> AG["ABSTRACTIVE_GIST"] --> ST["STATISTICAL_TRACE"]
```

Each memory carries a `LifecycleState` (`lifecycle.py:30-44`): `tier` (`FidelityTier`), `salience`, `importance`, `access_count`, `last_accessed`, `must_keep`, `protected`, a rehearsal schedule (`successful_rehearsals`, `next_rehearsal_at`, `last_rehearsed_at`), `confabulation_risk`, and a `verbatim_pointer` back to the original.

### Salience decay

`decayed_salience(state, now, *, actr_decay=0.0)` (`lifecycle.py:60-76`) returns a utility score in `[0,1]` from recency, importance (`× 0.35`), and a capped access boost (`≤ 0.35`):

- With the default `actr_decay = 0.0`, recency uses the legacy **exponential** decay `exp(-age_days / 45.0)` (half-life constant **45 days**).
- With `actr_decay > 0.0`, recency switches to the **ACT-R power-law** term `(1 + age_days) ** -actr_decay`.

A state with no `last_accessed` is treated as 30 days old.

### Demotion

`demotion_decision(state, now, utility_threshold=0.18, *, actr_decay=0.0)` (`lifecycle.py:89-146`) returns `(updated_state, demoted)`:

- **`protected` → returned completely unchanged** via an early return; its salience is **not** refreshed (`lifecycle.py:105-106`).
- **`must_keep`** (or any item whose utility stays above the threshold, or already at `STATISTICAL_TRACE`) keeps its tier and **refreshes `salience = utility`** (`lifecycle.py:111-127`).
- Otherwise the item **falls one fidelity tier**. Demotion onto `ABSTRACTIVE_GIST` or `STATISTICAL_TRACE` sets `confabulation_risk = True` (`lifecycle.py:140`) while preserving the `verbatim_pointer` so a gist can be reconstructed from raw evidence.

### Spaced-repetition rehearsal

Before any demotion, the lifecycle sweep rehearses durable memories. `apply_rehearsal_schedule(state, now)` (`lifecycle.py:330-362`) rehearses a **due `must_keep`/`protected`** memory: it advances the spaced-repetition interval, boosts salience, and stamps access/rehearsal times. Intervals **expand with each successful rehearsal** (`next_rehearsal_days`, `lifecycle.py:310-318`):

```
1, 3, 7, 14, 30, 60, 120, 240  (days; saturating at 240)
```

The `lifecycle_sweep` job runs rehearsal **then** demotion per state and reports both `demoted` and `rehearsed` counts (`jobs.py:330-357`).

### Confabulation guard

`sole_support_requires_abstention(supporting_states)` (`lifecycle.py:149-160`) forces the retrieval path to **abstain** when the *only* support for a claim is a single low-fidelity (`ABSTRACTIVE_GIST`/`STATISTICAL_TRACE`) memory flagged `confabulation_risk` — you do not answer from a lossy trace that may have drifted from the original.

### §31 forgetting rails

| Rail | Bound | Source |
|---|---|---|
| Prune fraction per pass | `max_prune_fraction_per_pass <= 0.02` (≤ 2 % of memories pruned per pass) | `policy.py:36`, `consolidation.py` |
| Corroboration to delete | `min_corroboration_for_delete >= 2` before a hard delete | `policy.py:35` |
| Reward source | external-only (the engine cannot reward itself) | `policy.py` |

Validate the policy offline with `forgetting-policy-check`, supplying your own cases via `--cases` / `--cases-json` (exactly one is required — there are **no** built-in cases; `cli.py:1315-1326`). Illustrative case IDs such as `demote-low-utility`, `must-keep-rehearsal`, and `gist-risk-abstention` ship only as test fixtures, not as defaults. See [[Security Privacy and Provenance]] for the full §31 rail set (with rail numbering) and the trust-tier escalation referenced by the lifecycle and media paths.

## Learning loop (`learning.py`, `user_model.py`)

Mnemosyne learns from its own task outcomes:

```mermaid
flowchart LR
    T["log_trajectory (task, steps, outcome, reward)"] --> FA["attribute_failure (root cause + confidence)"]
    FA --> L["induce_lesson / induce_procedure (candidate)"]
    L --> P["promote to active (gate-cleared)"]
    P --> RET["available to retrieval"]
```

- **Trajectories** capture a task's `steps`, `outcome` (`success`/`failure`), and `reward`. The method is `LearningSystem.log_trajectory` (`learning.py:106`); the CLI surfaces are `trajectory-log` / `trajectory-record` / `trajectory-attribute`. **Reward is external-only** (§31).
- **Failure attribution** (`LearningSystem.attribute_failure`, `learning.py:133`) derives a failure signature and confidence (0.75 with a failed step, 0.45 without; `learning.py:147`).
- **Lessons** and **Procedures** are induced from failures and **promoted through the promotion gate**, not by self-vote. CLI: `lesson-induce/propose/promote/search`, `procedure-induce/propose/validate/promote/search/rollback`, `outcome-evaluate`.

### User model (`user_model.py`)

The user model is a **dual structure** — it is *not* an EPISODIC/SEMANTIC kind ladder:

- **Authoritative `UserModelEntry` rows**, classified by `UserMemoryKind` (`user_model.py:14-20`): `IDENTITY`, `HARD_INSTRUCTION`, `EXPLICIT_PREFERENCE`, `INFERRED_PREFERENCE`, `SITUATIONAL_PREFERENCE`, `TEMPORARY_STATE`. Conflicts resolve by `AUTHORITY_ORDER` (`user_model.py:23-29`): `hard_instruction = 6`, `identity = 5`, `explicit_preference = 4`, `situational_preference = 3`, `temporary_state = 2`, `inferred_preference = 1` — a higher-authority entry supersedes a conflicting lower-authority one.
- **Advisory `LatentUserProfile`** — an `embedding` + `summary` that never overrides explicit entries.

`UserModel.context_packet` (`user_model.py:272-295`) returns `authoritative`, `inferred`, `latent_advisory`, and `support_strategies` plus the invariant rules `hard_instruction_outranks_inference`, `latent_never_overrides_explicit`, and `scope_matching_required`. A repeated-slip **`SupportStrategy`** is promoted only after `>= 2` similar `UserMistakeEvent`s (`support_strategy_threshold = 2`, enforced `max(2, …)`; a lone slip yields nothing; strategies are scoped and reversible). The latent embedding is mirrored into the `user_latent` table by the Postgres runtime state.

## Self-optimization (`self_optimization.py`)

The engine can tune its own retrieval policy — but **shadow-first** and rail-bounded. A `PolicyVariant` (`self_optimization.py:35-43`) has exactly three tunable fields:

| Field | Meaning | Bound (`within_invariant_rails`, `self_optimization.py:178-188`) |
|---|---|---|
| `activation_weights: dict[str,float]` | Retrieval ranking weights | Must sum to 1.0 (±0.001) and cover the same keys as the base policy. |
| `abstention_threshold: float` | Confidence floor for answering | `0.05 ≤ x ≤ 0.95`. |
| `top_k: int` | Retrieval breadth | `1 ≤ x ≤ 64`. |

Variants do **not** tune consolidation cadence, calibration thresholds, or the demotion `utility_threshold`. They are scored against externally-recorded outcomes (`PolicyOutcome`) and `SelfModelRecord` history **without affecting production traffic** until they prove out.

- **Bandit** — `ContextualBanditLearner` (`self_optimization.py:195`) is a **deterministic UCB** learner with `exploration_weight = 0.15`. It consumes only externally-recorded rewards.
- **OQ2 replay-fidelity gate** — the default counterfactual hook (`default_counterfactual_hook`, `self_optimization.py:440-493`) is **veto-only** and **abstains** (never rescues) until it has at least `OQ2_MIN_REPLAY_WINDOW = 50` recorded `(predicted, observed)` replay pairs *and* the mean proxy-vs-true gap is within `OQ2_PROXY_TRUE_GAP = 0.15` (`self_optimization.py:29-32`). Below the window or above the gap it stays in shadow and lets the regression-suite margin decide.
- **`validate_policy_ops_bundle`** (`self_optimization.py:560-794`) enforces the operational rails:

| Constraint | Default |
|---|---|
| Minimum variants | `min_variants = 2` (each `shadow_mode=true`, rails OK) |
| Promotion mode | `mode == "shadow"`, `production_mutation == false` |
| Reward source | one of `external_eval` / `human_feedback` / `protected_suite` |
| Cadence window | `>= 1h` |
| Updates per day | `<= 4` |
| Tripwires | diversity `>= 0.2`, proxy-true gap `<= 0.15` |

Validate offline with `policy-ops-check` (e.g. `--require-variant stable --require-variant recall`).

## Parametric tier (`parametric.py`)

The most powerful learned component — a trained promotion boundary built only from already-validated lessons/procedures — is fenced hardest and stays **shadow-only** unless every gate clears.

- Requires **operator-grade** role/trust authorization before any trainer call.
- Command-backed trainers are **shell-free**: JSON on stdin/stdout, no secret-bearing argv (`CommandParametricTrainer`, `parametric.py:195`).
- Every proposal/rollback persists a record (rollback carries a SHA-256 `rollback_fingerprint`, `parametric.py:395-417`); `parametric-rollback` reverts.
- Production deployment evidence is gated by `parametric-trainer-check` (immutable `artifact_uri` + hash, protected-suite coverage, canary, rollback drill, rail report).

`ParametricInvariantRails` (`parametric.py:104-123`) are concrete numbers, enforced on every proposal:

| Rail field | Value |
|---|---|
| `max_supersession_rate` | `0.05` |
| `max_prune_fraction_per_pass` | `0.02` |
| `max_source_mutation_rate` | `0.05` |
| `min_gate_margin` | `0.01` |
| `reward_signal` | `"external_only"` |
| `monotonic_trust` | `True` |
| `untrusted_to_system_prompt` | `"forbidden"` |

Their seven labels (`parametric.py:114-123`): `tenant_isolation_required`, `branch_promotion_requires_gate`, `protected_regression_suite_required`, `mutation_rate_bounds_enforced`, `monotonic_trust_required`, `external_reward_signal_required`, `untrusted_to_system_prompt_forbidden`.

CLI: `parametric-propose`, `parametric-evaluate`, `parametric-rollback`, `parametric-trainer-check`.

## Observability and runtime state

### Metrics and the ops dashboard (`observability.py`)

`MetricsRegistry` records counters, gauges, and `p95` samples. Relevant emitted series include `projection_recompute.completed` / `.memo_hit`, `media_extract.completed` / `.skipped` / `.empty`, `lifecycle.sweeps` / `.demotions` / `.rehearsals`, `eval.cases.passed` / `.failed`, and the calibration series `calibration.jobs` and `calibration.abstentions` (counters) plus per-memory-type `calibration.<type>.threshold` gauges (`jobs.py:289-317`). There are **no** ECE or Brier counters here.

`render_ops_dashboard` (`observability.py:136-245`) emits a self-contained static HTML artifact with six sections — **Memory State, Queue, Retrieval, Calibration, Learning, Gates and Eval** (`observability.py:196-201`) — under a `PASS` / `ATTENTION` tripwire banner. `build_ops_report` (`observability.py:67-120`) computes the tripwires: `lesson_diversity >= 0.2`, `proxy_true_gap <= 0.15`, and `open_contradictions <= 0`.

Generate and validate the dashboard with `ops-report --dashboard-html …` and `ops-dashboard-check`.

### `runtime_state.py` — local JSON side-state

`RuntimeState` (`runtime_state.py:16-104`) is a JSON-backed side-store for the local CLI/MCP process. It persists exactly these top-level keys — and nothing about lifecycle states, calibration sets, in-flight passes, or projection memos:

| Key | Holds |
|---|---|
| `user_model` | `entries` + `latent_profiles` |
| `learning` | `trajectories`, `attributions`, `lessons`, `procedures` |
| `queue` | `InProcessQueue` snapshot (`order` + `jobs`) |
| `metrics` | `MetricsRegistry` snapshot (`counters` / `gauges` / `samples`) |
| `gate_cases` | regression `RegressionCase`s |

### `postgres_runtime_state.py` — durable, multi-node equivalent

`PostgresRuntimeState._ensure_schema` (`postgres_runtime_state.py:56-83`) creates **one** table:

```sql
runtime_state (tenant_id UUID, key TEXT, payload JSONB, updated_at TIMESTAMPTZ,
               PRIMARY KEY (tenant_id, key))
```

— a tenant-RLS-protected `key → payload` store that round-trips the same JSON as the local `RuntimeState`. In addition to that key/payload store, it **mirrors** state into existing canonical, queryable tables so profile and learning data are tenant-isolated and indexable:

| Mirror method | Canonical table(s) written |
|---|---|
| `_mirror_user_model` (`postgres_runtime_state.py:324`) | `preferences`, `user_latent` |
| `_mirror_learning` (`postgres_runtime_state.py:395`) | `trajectories`, `lessons`, `procedures` |
| `save_gate_cases` (`postgres_runtime_state.py:187`) | `eval_cases` (origin `runtime_state`) |

The durable **queue** table `runtime_jobs` is created by `PostgresQueue.ensure_schema` (`queue.py:129-165`), not here. `postgres_runtime_state.py` creates only the `runtime_state` table and reads/writes pre-existing tables; there is **no** `mnemosyne_queue_jobs`, `mnemosyne_lifecycle_state`, `mnemosyne_calibration_sets`, `mnemosyne_self_model_records`, or `mnemosyne_observability_counters` table anywhere in the schema.

## Related pages

- [[Memory Pipelines]] — the 11-pass consolidation compiler that produces `consolidate_evidence` jobs.
- [[Calibration and Evaluation]] — the `calibrate` job's conformal math, the eval suite, ECE, and the SLO scoreboard.
- [[Security Privacy and Provenance]] — the §31 invariant rails, the `TrustTier` ladder, and the trust-tier escalation used by the lifecycle and media paths.
- [[Engine Internals]] · [[Data Model]] · [[CLI Reference]] · [[Architecture Overview]] · [[Home]]
