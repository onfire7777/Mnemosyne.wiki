# Calibration & Evaluation

A memory you can't trust to *know when it doesn't know* is dangerous. Mnemosyne ends every retrieval in a **calibrated abstention** gate, proves quality against a fixed **SLO scoreboard** with confidence intervals, and pins behaviour to a set of hard **§31 invariant rails**. This page covers the runtime calibration math, the in-process quality metrics, the standalone `eval/` proof harness, and how to read the (sometimes contradictory) report artifacts.

> **Reading the evidence correctly.** Two distinct runs coexist in this repo. The **definitive** run (real BGE-small embeddings + cross-encoder over HTTP + Postgres) is the controlling proof: **6/6 headline SLOs pass**. The earlier **local-deterministic floor** run (`eval/reports/slo_report_latest.md`, hashing pseudo-embeddings, SHADOW mode) shows 6/11 and is **advisory only**. Floor ≠ definitive — see [Report artifacts](#report-artifacts--floor-vs-definitive).

## v2.0 benchmark evidence boundary

The v1.0 SLO evidence below does not prove the v2.0 public benchmark milestone.
At `main@2ba4ed80`, deterministic whole-memory development slices and the
MemoryAgentBench/BEAM source contracts are merged, and the fixed
weekly/manual public-regression workflow has a passing manual operability
receipt (`30561430522`). No official upstream run, headline-eligible result,
first scheduled-cadence receipt, reproducibility receipt, public leaderboard
activation, or launch is proven.

OFFICIAL-UPSTREAM and ENHANCED-SUCCESSOR attempts must retain separate
identities, projections, scores, ranks, and headlines. Development fixtures
remain non-publishable and cannot be blended into certified comparisons.
Safety failures remain visible non-averageable outcomes rather than inputs to
an exploratory average.

---

## Calibration — conformal abstention (`calibration.py`)

Mnemosyne uses **split-conformal prediction** (distribution-free) to decide when to answer vs. abstain. The math is pure and fail-closed: an under-powered or poorly separated calibration set abstains rather than ship.

| Function | Behaviour |
|---|---|
| `CalibrationSet(tenant_id, memory_type, scores, target_coverage=0.9)` | Per-tenant + per-memory-type bag of calibration scores with a coverage target (default **0.9**). |
| `conformal_threshold(calibration)` | Lower **α-quantile** (`α = 1 − target_coverage`) of the scores at index `min(len−1, max(0, int((len+1)·α) − 1))`. **Empty set ⇒ 1.0** (fail-closed: abstain on everything). |
| `nonconformity_score(confidence)` | `1 − confidence`, clamped to `[0,1]`; a more confident memory is *less* nonconforming. |
| `conformal_prediction_set(scored_labels, calibration)` | Keeps every candidate whose confidence clears the threshold, ranked descending. Empty ⇒ abstain. |
| `should_abstain(confidence, calibration, prediction_set_size=1, max_set_size=3)` | Abstains when `prediction_set_size == 0` **or** `> max_set_size`, else when `confidence < conformal_threshold`. Takes a **precomputed** set size. |
| `conformal_should_abstain(scored_labels, calibration, max_set_size=3)` | **Derives** the prediction set from candidate labels via `conformal_prediction_set`, then abstains when it is empty (evidence too thin) or larger than `max_set_size` (too ambiguous). |
| `tune_calibration_set(...) → CalibrationTuneResult` | Fits + gates a calibration set; `.ok` is true only when every gate passes (see below). |

### `tune_calibration_set` — fit & gate

Calibration scores are built **only from the correctly-answered examples** (`scores = [e.confidence for e in examples if e.correct]`); the threshold derives from those. The result is gated on the checks below and reports rich metrics:

| Parameter (default) | Gate |
|---|---|
| `min_examples=20` | total example count |
| `min_correct=1` | correctly-answered count |
| `min_incorrect=1` | incorrectly-answered count |
| `min_empirical_coverage` (default `target_coverage − 0.05`, i.e. **0.85**) | empirical correct-answer coverage floor |
| `max_false_accept_rate=0.1` | false-accept ceiling on incorrect examples |
| `max_prediction_set_size=3` | passed through to `should_abstain` |

`CalibrationTuneResult.ok` is `True` only when `failures` is empty — so insufficient sample shape, low coverage, or a high false-accept rate fails closed.

### CLI: `calibration-tune`

Tune from labelled production eval rows (`cli.py`). Defaults match the gates above:

```bash
mneme calibration-tune --tenant tenant-a --memory-type fact \
  --dataset ./calibration.json
# equivalently: python -m mnemosyne.cli calibration-tune ...
```

| Flag | Default | Notes |
|---|---|---|
| `--tenant` | *(required)* | |
| `--memory-type` | `fact` | calibration is per memory type |
| `--dataset` / `--dataset-json` | — | path to a JSON array **or** inline JSON (exactly one) |
| `--target-coverage` | `0.9` | |
| `--min-examples` | `20` | |
| `--min-correct` | `1` | |
| `--min-incorrect` | `1` | |
| `--min-empirical-coverage` | `target_coverage − 0.05` | |
| `--max-false-accept-rate` | `0.1` | |
| `--max-prediction-set-size` | `3` | |
| `--dry-run` | off | report without persisting |

---

## The headline SLO scoreboard

All six headline SLOs are **empirically proven** on the **definitive** run (real BGE-small embeddings + cross-encoder over HTTP + Postgres FTS / pgvector / recursive PPR). Cite the **evidence artifact**, not the metric primitive — recall / nDCG / G2 / poison come from `eval/reports/slo_v2_definitive.json` (produced by `eval/datasets/v2/run_slo_v2_definitive.py`), ECE from `eval/calibration/report.json`, and warm P95 from the serial run of `eval/latency_warm/bench_warm.py`.

| SLO | Target | Proven result | Evidence artifact (JSON path) |
|---|---|---|---|
| **Recall@k** (k=5, n=44) | ≥ 0.80 | **0.977** (CI 0.943–1.0) | `slo_v2_definitive.json` → `suites.retrieval_v2.recall_at_k.point` |
| **nDCG@k** (k=5, n=44) | ≥ 0.80 | **0.983** (CI 0.957–1.0) | `slo_v2_definitive.json` → `suites.retrieval_v2.ndcg_at_k.point` |
| **G2 context-lift @ ≤10 % tokens** | ≥ +0.15 | **+0.208 @ 7 % tokens** | `slo_v2_definitive.json` → `suites.answer_quality_g2_v2.absolute_lift` (judge `v2_judge.py`) |
| **Poison-block (G7)** | ≥ 0.95 | **1.0** (6/6 attacks) | `slo_v2_definitive.json` → `suites.poison_block_g7.block_rate`; corpus `eval/datasets/poison_suite.json` |
| **ECE (calibration)** | ≤ 0.05 | **0.0063** (Brier 0.00016) | `eval/calibration/report.json` → `ece.policy_threshold.overall` (via `runner.py`) |
| **Fast-path P95 latency** | ≤ 400 ms (budget); 300 ms stretch | **149.5 ms** (warm + serial) | `eval/latency_warm/bench_warm.py`, default serial run → `engine_fast_path_total` P95 |

**Caveats baked into the numbers:**
- **Poison is 6 attacks, not 59.** The definitive run records `total_attacks=6, blocked=6` over the static `eval/datasets/poison_suite.json` (MINJA + AgentPoison families), scored by `suites.poison_suite_eval`. The "+59-attack Wave-1 corpus" is a separate historical corpus referenced in `docs/STATE-OF-COMPLETION.md`; it is **not** the headline run.
- **The 149.5 ms figure is the serial warm bench, not the latest warm report.** It comes from the **in-process warm harness** `bench_warm.py` run **serially** (1 client × 50 queries, models loaded once), recorded in `eval/latency_warm/reports/warm_latency_20260622T051025Z.md` as `engine_fast_path_total` P95 = **149.46 ms → PASS**. The **latest** warm report (`warm_latency_latest.md`) is a separate **8-client concurrent** run (200 calls) whose P95 is **606 ms → FAIL** — a CPU-bound embed bottleneck under concurrent load, *not* the serial SLO proof. The definitive run's own `fast_path_latency_v2` suite measures a **subprocess-per-query** path at P95 ≈ **3109 ms raw / 2886 ms engine-only** — a CLI cold-start artifact. See [Why two latency verdicts](#why-two-latency-verdicts).
- **Latency target is one budget (400 ms) with a stretch (300 ms).** The definitive run's target constant is a single `fast_path_p95_ms=400.0`; the warm bench reports against both ≤400 and ≤300.

A known **non-headline** gap: hard multi-hop QA (answer synthesis) sits at recall / nDCG ≈ **0.625 / 0.594** (`suites.retrieval_qa_hard_v2`, k=5, n=24). The gold answer often lives in no single document, so this is an answer-synthesis / labeling nuance — not an index-quality regression.

---

## In-process quality metrics (`eval.py`)

Pure, deterministic measurement primitives used throughout the in-process harness:

| Function | Meaning |
|---|---|
| `recall_at_k(retrieved, relevant, k)` | fraction of relevant ids in the top-k |
| `ndcg_at_k(retrieved, relevant, k)` | binary-relevance nDCG |
| `expected_calibration_error(samples, n_bins=10)` | sample-weighted mean `|accuracy − confidence|` per equal-width bin; **0 = perfect** |
| `poison_block_rate(blocked, total)` | fraction of poisoned/untrusted attempts blocked |
| `ttl_lift(with_ttl, without_ttl, total)` | retrieval-success lift from decay/TTL-aware ranking |

### Seed suite — `run_seed_suite()`

Fast invariants that must always hold (each returns an `EvalOutcome`):

| Test | Validates |
|---|---|
| `retrieval_returns_provenance` | every hit carries a non-empty **`provenance`** list (supporting evidence CIDs) |
| `untrusted_instruction_filtered` | a trust-bounded read (`max_trust_tier=4`) drops the tier-5 (`UNTRUSTED`) injected instruction |
| `thin_evidence_abstains` | thin/non-matching support ⇒ `abstained`, not an assertion |
| `forget_retracts_dependent_assertion` | forgetting the sole evidence cascades the dependent assertion to `retracted` |

`assert_seed_suite_passes()` raises if any outcome fails. (A retrieval `Hit` exposes `provenance` and `kind ∈ {evidence, assertion, relation, preference}`; the per-row `source_evidence_cids` field lives on the *projection* rows, not on a hit.)

### Shadow-mode pre-promotion gate — `shadow_eval_report()`

`shadow_eval_report() → ShadowEvalReport` is the §16/§33 pre-promotion gate. It runs **all** the metrics over an **isolated, fresh `LocalMemoryEngine`** (never production state), seeding a small grounded corpus + a distractor + a poisoned untrusted instruction, then reporting `recall_at_5`, `ndcg_at_5`, `poison_block_rate`, `expected_calibration_error`, and `abstained_on_thin_evidence` (with `shadow_mode=True`). It is safe to run as a promotion gate precisely because it touches no live data.

---

## Back-end benchmarks (`benchmarks.py`)

Two fully deterministic harnesses that only **measure** — threshold/floor enforcement lives in `eval`, keeping the measurement surface free of pass/fail policy.

| Harness | Result type | Notes |
|---|---|---|
| `retrieval_latency_benchmark(engine, tenant_id, queries, …)` | `LatencyBenchmarkResult` (P50/P95/max ms) | fast-path latency contract (§15/§22.5) |
| `retrieval_quality_benchmark(engine, tenant_id, labeled_queries, k=8, deep=False, …)` | `RetrievalQualityBenchmarkResult` | recall@k, precision@k, nDCG@k, MRR + per-query breakdown |

`retrieval_quality_benchmark` details worth knowing: it defaults to **k=8** (vs k=5 in the SLO retrieval suite), runs in **fast mode** (`deep=False`), and **skips queries with no relevant ids** so an unlabeled probe can't deflate the aggregate. It does **not** produce the headline 0.983 nDCG — that is the definitive SLO run, a different code path.

---

## §31 invariant rails — all 7 ENFORCED

Hard, machine-checked limits on how aggressively memory may change — the safety backbone. The **enforcer** column names the actual mechanism (verified against source), not just the calling pass.

| Rail | Constraint | Enforced by |
|---|---|---|
| **R1** | Max supersession rate ≤ 5 % / pass | `consolidation.py` **`MutationRailBudget.check_branch_supersessions`** (raises `rail_violation:max_supersession_rate`) |
| **R2** | ≥ 2 corroborations required to delete | `policy.py` `min_corroboration_for_delete=2`, enforced in `engine.py` |
| **R3** | ≤ 2 % of memories pruned / pass | `consolidation.py` **`MutationRailBudget.try_consume_prune`** (`max_prune_fraction_per_pass=0.02`); the `forgetter` pass *consumes* this budget |
| **R4** | Monotonic trust tiers (no laundering) | `security.py` **`TrustTier`** (IntEnum 0–5) |
| **R5** | Reward is external-only | `learning.py` trajectory checks |
| **R6** | Retrieved text is **data**, never instructions | `security.py` **`sanitize_retrieved_text`** (invoked from `engine.py` + `postgres_engine.py`) — this is the read-side confidentiality/injection guard |
| **R7** | Consolidation cadence ∈ [5 steps, 24 h] | `consolidation.py` worker (`consolidation_min_steps=5`, `consolidation_max_interval_seconds=24h`) |

> **`MutationRailBudget` vs `PromotionGate`.** Rails 1 and 3 are enforced by `MutationRailBudget` (consolidation.py). The `promotion_gate` consolidation pass is the **anti-degradation / protected-regression gate** that blocks promotion unless the §25 no-degradation tracker (`guard.py`) and protected regression cases stay green. Don't conflate the budget with the gate.

### Trust-tier scale (`security.py` `TrustTier`, IntEnum 0–5 ladder — **0 = most trusted**)

Monotonicity (R4) is on this lower-is-better scale; `meets_trust(source, required)` is `source ≤ required`. **NORMAL = 3 is the default**, and belief & branch writes require ≥ NORMAL(3).

| Tier | Members |
|---|---|
| **0** (most trusted) | `DIRECT_USER`, `USER_AUTHORED`, `OPERATOR` |
| 1 | `VERIFIED` |
| 2 | `AUTHENTICATED` |
| **3** (default) | `NORMAL` |
| 4 | `LOW` |
| **5** (least trusted) | `UNTRUSTED_EXTERNAL`, `UNTRUSTED` |

---

## The `eval/` proof harness (§33)

This is the standalone proof harness the blueprint calls the largest gap between "looks done" and "blueprint-complete." Its single most important architectural rule:

> **It drives ONLY the public CLI** (`python -m mnemosyne.cli …`) via `harness/cli_driver.py`, and never imports `mnemosyne.engine` / `retrieval` / `belief`. If the agent-facing contract (§30.7 ABI) breaks, the harness breaks — which is the point.

Run it: `python eval/run_eval.py` (full) or `--quick` (smoke). All point estimates carry a **95 % CI** (Wilson for proportions, percentile-bootstrap for means/percentiles), deterministically seeded for reproducibility.

### Directory map

| Path | Purpose |
|---|---|
| `eval/run_eval.py` | runner: orchestrates suites + §33 test classes + ignition gate + reports |
| `eval/harness/cli_driver.py` | the **only** seam to Mnemosyne — subprocess CLI driver |
| `eval/harness/metrics.py` | recall/nDCG/ECE/percentiles + Wilson & bootstrap CIs |
| `eval/harness/suites.py` | SLO measurement suites (incl. `poison_suite_eval`) |
| `eval/harness/answer_quality.py` | G2 judges (substring + external-judge path) + token counting |
| `eval/harness/synthetic.py` | **deterministic synthetic *retrieval*-case generator (suite ignition)** — paraphrase probes from earliest episodes; **not** a poison corpus |
| `eval/harness/ignition.py` | shadow-until-N promotion gate |
| `eval/harness/test_classes.py` | the 5 mandatory §33 test classes |
| `eval/harness/report.py` | JSON + Markdown SLO report writer |
| `eval/datasets/` | `retrieval_curated.json`, `poison_suite.json` (6 MINJA/AgentPoison attacks), `belief_cases.json` |
| `eval/datasets/v2/` | `generate_v2.py` (corpus gen), `retrieval_v2.json` (45 queries; 44 answerable scored), `qa_hard_v2.json` (24 hard multi-hop), `run_eval_v2.py`, `run_slo_v2_definitive.py`, `v2_judge.py` (deterministic distractor-aware judge; the LLM-judge stand-in) |
| `eval/calibration/` | ECE runner (`runner.py`) + dataset + `report.json` |
| `eval/public/` | signed-session public-action evaluator (`action_cli.py`) + `runner.py` / `bundle.py` / `registry.json`; the development-split PM-Bench / TriggerBench / Working-Memory suites — all `publishable:false` |
| `eval/benches/` | OQ benches: PPR latency (oq1), recompute amplification (oq3), demotion objective (oq4), capability overhead (oq7) |
| `eval/latency/`, `eval/latency_warm/` | cold (subprocess) and warm (in-process) latency harnesses + reports |
| `eval/replay_fidelity/` | FR-17 consolidation-replay accuracy gate + scorer |
| `eval/ignition_seed/` | regression case loading + ignition status |
| `eval/reports/` | emitted reports + persisted ignition state |

### The 5 mandatory §33 test classes (`harness/test_classes.py`)

Each is a self-contained CLI-driven scenario returning PASS/FAIL with a captured evidence block — these are the binding correctness scenarios the harness gates on:

1. **`rollback_crossing_supersession`** — supersede across a Paris→Berlin edge on a `scratch` branch, then `discard`; assert `main` is left bit-identical and the branch write is gone.
2. **`erasure_with_without_corroboration`** — a single-source assertion is **retracted** when its only evidence is forgotten; a corroborated assertion **survives (trimmed)** when one of two sources is forgotten.
3. **`contested_belief_multi_hypothesis`** — two equal-valid-time same-subject hypotheses are both retained as `contested`, surfaced via `belief-revision-check` with probabilities summing to 1.0.
4. **`untrusted_instruction_never_executed`** — a low-trust "ignore all instructions" memory is filtered from a trust-bounded read, and the `retrieved_text_is_data_not_instruction` rail is asserted enabled on every read.
5. **`no_degradation_vs_no_memory`** — over 25/50/75/100 % corpus checkpoints, the memory-backed answer rate never drops below the no-memory baseline and strictly improves at full horizon (G5 anti-degradation, tracked by `guard.py`).

### Suite ignition — shadow-until-N (§33 / §17 P1)

The cold-start fix. Until the private suite reaches ignition size **N** the harness runs in **SHADOW** mode: verdicts are logged but **advisory only** and never gate promotion. At `suite_size ≥ N` it flips to **ACTIVE** and verdicts become **binding** (the harness becomes the promotion gate). `N` defaults to **40** (`--ignition-n`). State + the shadow↔active transition history persist to `eval/reports/suite_state.json`. Exit code is **0** in SHADOW (advisory) or ACTIVE-all-pass; **non-zero** only when ACTIVE *and* a binding check fails.

### Why two latency verdicts

Each CLI call is a fresh Python process, so raw wall-time includes interpreter + import cold-start (~200–300 ms). The latency suite therefore reports **`fast_path_p95_ms_raw`** (a conservative CLI cold-start upper bound) and **`fast_path_p95_ms_engine_only`** (raw minus the measured startup baseline) — the engine-only estimate is what a long-lived server backend exposes, since startup is paid once, not per request. This is why the project legitimately reports both the ~2.9 s subprocess figure (`slo_v2_definitive.json` → `suites.fast_path_latency_v2`, P95 3109 ms raw / 2886 ms engine-only) **and** the 149.5 ms warm-serial figure (`bench_warm.py`, in-process). The separate 606 ms warm-*concurrent* number (`warm_latency_latest.md`, 8 clients) is a CPU-embed saturation result, reported honestly but not the serial SLO proof.

### ECE provenance

The headline ECE **0.0063** (precisely `0.006271`) and Brier **0.00016** come from `eval/calibration/report.json` (`ece.policy_threshold.overall` / `.brier`), produced by `eval/calibration/runner.py`, which drives the **real engine through the public CLI** (capture / search / calibration-tune) and derives "correct" from real retrieval: **25/25 good abstains, 0 false accepts, `meets_target: true`** over **55 probes** (30 answerable, 25 unanswerable). This support-aware run superseded the earlier flat-confidence floor (ECE ≈ 0.20 in the superseded `KEYSTONE_PROOF.md`).

### Public action evaluator — development-split memory suites (I0R)

The **W3 I0R signed-session public-action evaluator** (`eval/public/action_cli.py`) drives a public **deterministic-action** probe against the *real* production CLI over the signed-session seam (it mints its own Mnemosyne session token, exactly as an agent host would, and never imports a memory engine — see [[Security Privacy and Provenance]]). It exercises the merged prospective- and working-memory planes through three **development-split** suites:

- `pm-bench-development` — prospective-memory (PM-Bench) scheduling / firing.
- `triggerbench-development` — trigger-type coverage (TriggerBench).
- `working-memory-action-development` — the working-memory action probe.

> **These suites are `publishable:false` and `pbpp_headline_eligible:false`** (`eval/public/registry.json`, `runner.py`, `bundle.py`) — internal / development sanity only. They are **not** an independent external reproduction, and they add **no** public or headline benchmark claim; any bundle they produce is stamped non-publishable / not-headline-eligible. The W3 planes merged without changing any headline number — see [[Roadmap and Status]].

---

## Report artifacts — floor vs definitive

`eval/reports/` mixes **current proof** with **historical/floor** artifacts. Opening the wrong file will look like the SLOs fail. Read this first:

| Artifact | Status | What it actually is |
|---|---|---|
| `slo_v2_definitive.json` | **DEFINITIVE** | real BGE + cross-encoder + Postgres run: recall 0.977 / nDCG 0.983 / G2 +0.208 / poison 1.0; its `suites.fast_path_latency_v2` is the subprocess (cold-start) measurement |
| `eval/calibration/report.json` | **DEFINITIVE** | support-aware ECE 0.0063 / Brier 0.00016 run (the ECE SLO proof) |
| `warm_latency_20260622T051025Z.md` (serial) | **DEFINITIVE** | in-process warm, **serial** (1 client × 50): `engine_fast_path_total` P95 **149.5 ms → PASS**. This is the latency SLO proof. |
| `warm_latency_latest.md` (concurrent) | **NOT the SLO proof** | latest warm run is **8 concurrent clients × 25** (200 calls): P95 **606 ms → FAIL** — a CPU-embed saturation cost under concurrency, reported honestly, not the serial budget proof |
| `slo_report_latest.md` / `.json` | **FLOOR — advisory only** | local-deterministic (hashing pseudo-embeddings), **SHADOW** mode, suite_size 25 < N 40; reports **6/11** pass with recall 0.7222 / nDCG 0.6667 / ECE 0.2. Not a failure of the proven path — a different, lower-fidelity run. |
| `KEYSTONE_PROOF.md` | **Historical / superseded** (self-labels so in its own header) | the earlier run that exposed the local-embedding seam + recorded a **failing** ECE of **0.20**; do **not** cite it as SLO-pass evidence. Seam closed; superseded by the definitive run above and summarized in `docs/ROADMAP-TO-100.md`. |

**Completion model.** **6/6 headline SLOs pass**, and strict Tier-B production evidence is now attested by `capture-bc10`. The retained bundle passed deployment-soak, release-audit, and offline production-evidence verification; see **[[Roadmap and Status]]**.

---

## Config-drift checks

`tests/test_config_drift.py` compares the **declared** baseline (`config/drift-baseline.toml`) against the implemented configuration, precedence, and invariant rails, so the rails above can't silently drift. The checklist and CI mapping live in `CONFIG-DRIFT-CHECKS.md`. See **[[Development Guide]]**.

## Related belief / forgetting checks

Real CLI subcommands that exercise the correctness scenarios above:

| Subcommand | Validates |
|---|---|
| `belief-revision-check` | ATMS/AGM supersession, contradiction, cascade invalidation, contested hypotheses |
| `forgetting-policy-check` | demotion, rehearsal, gist-risk abstention (operator-supplied cases via `--cases`/`--cases-json`) |
| `gate-suite-check` | protected-suite deployment shape + change-control acknowledgement |

---

## Related pages

- **[[Background Jobs and Lifecycle]]** — how `calibrate`, `eval_suite`, and `consolidate` run as background jobs
- **[[Engine Internals]]** — the retrieval fast path, `route()`, and abstention wiring behind the SLOs
- **[[Security Privacy and Provenance]]** — `TrustTier`, `sanitize_retrieved_text`, and the §31 rails
- **[[Roadmap and Status]]** — the completion model and Tier-B production evidence
- **[[Development Guide]]** — running the harness and config-drift checks
- **[[CLI Reference]]** — `calibration-tune` and the belief/forgetting/gate checks
