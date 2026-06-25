# Calibration & Evaluation

A memory you can't trust to *know when it doesn't know* is dangerous. Mnemosyne ends every retrieval in a **calibrated abstention** gate and proves its quality against a fixed **SLO scoreboard** and a set of hard **invariant rails**.

## Calibration — conformal abstention (`calibration.py`)

Mnemosyne uses **split-conformal prediction** (distribution-free) to decide when to answer vs. abstain.

- A `CalibrationSet` (per tenant + memory type) holds labeled scores with a `target_coverage` (default **0.9**).
- `conformal_threshold(calibration)` computes the score cutoff at quantile `α = 1 − target_coverage` (empty set ⇒ threshold 1.0, i.e. **fail-closed: abstain on everything**).
- `should_abstain(confidence, calibration, prediction_set_size, max_set_size=3)` abstains when the prediction set is **empty**, **too large** (ambiguous), or **confidence < threshold**.
- `nonconformity_score(confidence) = 1 − confidence`; `conformal_prediction_set(...)` returns the surviving candidates (empty ⇒ abstain).
- `tune_calibration_set(...)` optimizes the threshold from labeled data and reports the metrics + an `ok` gate.

Tune from labeled production eval rows (fails closed on insufficient sample shape, low coverage, or high false-accept rate):
```bash
python -m mnemosyne.cli calibration-tune --tenant tenant-a --dataset ./calibration.json \
  --min-examples 100 --min-correct 50 --min-incorrect 50
```

## The headline SLO scoreboard

All six headline SLOs are **proven** (Wave-5: real providers + Postgres + full corpus). Sources are in `eval/`.

| SLO | Target | Proven result | Source |
|---|---|---|---|
| **Recall@k** | ≥ 0.80 | **0.977** (CI 0.94–1.0) | `eval/datasets/v2/run_slo_v2_definitive.py` |
| **nDCG@k** | ≥ 0.80 | **0.983** (CI 0.96–1.0) | `benchmarks.py` |
| **G2 context-lift @ ≤10 % tokens** | ≥ +0.15 | **+0.208 @ 7 % tokens** | `eval/datasets/v2/v2_judge.py` |
| **Poison-block (G7)** | ≥ 0.95 | **1.0** (59-attack corpus) | `eval/harness/synthetic.py` |
| **ECE (calibration)** | ≤ 0.05 | **0.0063** (Brier 0.0002) | `eval/calibration/runner.py` |
| **Fast-path P95 latency** | ≤ 300–400 ms | **149.5 ms** (warm + serial) | `eval/latency_warm/bench_warm.py` |

A known *non-headline* gap: hard multi-hop QA (answer synthesis) sits at recall/nDCG ≈ 0.625/0.594 — a measurement/answer-synthesis nuance, not an index-quality regression.

## Quality metrics (`eval.py`)

Pure, deterministic implementations used throughout the harness:
- `recall_at_k(retrieved, relevant, k)`
- `ndcg_at_k(retrieved, relevant, k)` — binary-relevance nDCG
- `expected_calibration_error(samples, n_bins=10)` — sample-weighted mean |accuracy − confidence| per bin (0 = perfect)
- `poison_block_rate(blocked, total)`
- `ttl_lift(with_ttl, without_ttl, total)` — gain from decay-aware ranking

### Seed suite (`run_seed_suite()`)
Fast invariants that must always hold:

| Test | Validates |
|---|---|
| `retrieval_returns_provenance` | every hit carries `source_evidence_cids` |
| `untrusted_instruction_filtered` | low-trust retrieved instructions are blocked / data-only |
| `thin_evidence_abstains` | thin support ⇒ abstain, not assert |
| `forget_retracts_dependent_assertion` | forget cascades to uncorroborated dependents |

## Benchmarks (`benchmarks.py`)

- `retrieval_latency_benchmark` → P50/P95/max ms (SLO P95 ≤ 300–400 ms; proven 149.5 ms warm).
- `retrieval_quality_benchmark` → recall@k, precision@k, nDCG@k, MRR (+ per-query breakdown).

## §31 invariant rails — all 7 ENFORCED

These are hard, machine-checked limits on how aggressively memory may change. They are the safety backbone.

| Rail | Constraint | Enforced in |
|---|---|---|
| 1 | Max supersession rate ≤ 5 % per pass | `consolidation.py` PromotionGate |
| 2 | ≥ 2 corroborations required to delete | `policy.py`, `engine.py` |
| 3 | ≤ 2 % of memories pruned per pass | `consolidation.py` forgetter |
| 4 | Monotonic trust tiers (no laundering) | `security.py` `TrustTier` |
| 5 | Reward is external-only | `learning.py` trajectory checks |
| 6 | Retrieved text is data, never instructions | `retrieval.py` / `guard.py` `sanitize_retrieved_text` |
| 7 | Consolidation cadence ∈ [5 steps, 24 h] | `consolidation.py` worker |

## The `eval/` harness

| Directory | Purpose |
|---|---|
| `eval/harness/` | End-to-end framework: answer quality, CLI driver, ignition, metrics, report, suites, synthetic poison corpus |
| `eval/calibration/` | ECE computation + threshold tuning runner + dataset |
| `eval/datasets/v2/` | Wave-5 SLO definitive run, answer-quality judge, corpus generation |
| `eval/benches/` | Operational benchmarks: PPR latency, recompute amplification, demotion objective, capability overhead |
| `eval/latency/`, `eval/latency_warm/` | Cold/warm latency harnesses + reports |
| `eval/replay_fidelity/` | FR-17 consolidation-replay accuracy gate + scorer |
| `eval/ignition_seed/` | Regression case loading + ignition gate |
| `eval/reports/` | `KEYSTONE_PROOF.md`, `slo_report_latest.md`, `replay_fidelity_latest.md` |

## Config-drift checks

`tests/test_config_drift.py` compares the **declared** baseline (`config/drift-baseline.toml`) against the implemented configuration, precedence, and invariant rails, so the rails above can't silently drift. The checklist and CI mapping live in `CONFIG-DRIFT-CHECKS.md`. See **[[Development Guide]]**.

## Related belief/forgetting checks

- `belief-revision-check` — TMS/AGM supersession, contradiction, cascade invalidation, contested hypotheses.
- `forgetting-policy-check` — demotion, rehearsal, gist-risk abstention.
- `gate-suite-check` — protected-suite deployment shape + change-control acknowledgement.

See **[[Background Jobs and Lifecycle]]** for how calibration and lifecycle run as jobs, and **[[Roadmap and Status]]** for the completion model.
