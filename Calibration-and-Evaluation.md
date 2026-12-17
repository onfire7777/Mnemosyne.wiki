# Calibration and evaluation

A retrieval benchmark can give a high score to a system that finds the right note but puts an obsolete one into the prompt. Measure what the search returns, what the agent receives, and how often it should decline to answer.

## Run a comparison

Use a clean source checkout and the [development environment](Development-Guide). The offline runner uses the repository's frozen examples. It runs without a model account. Keep generated reports outside the checkout so they do not affect the revision check.

```sh
reports="$(mktemp -d)"
python -m eval.run_quality_gate --split dev --backend local --seed 42 \
  --report "$reports/dev.json" --summary-md "$reports/dev.md" --verbose
```

Use development cases to investigate mistakes. For a release comparison, run the first command below at a known reference revision and the second at the candidate. Keep the same reports directory, dependencies, backend, rank cutoff and seed. If the native extension is enabled, build it from the matching source for each run.

```sh
python -m eval.run_quality_gate --split all --backend local --seed 42 \
  --require-clean-revision --report "$reports/reference.json"

python -m eval.run_quality_gate --split all --backend local --seed 42 \
  --require-clean-revision --baseline "$reports/reference.json" --assert-gate \
  --report "$reports/candidate.json" --summary-md "$reports/candidate.md"
```

Repeat the pair with `--backend sqlite` or `--backend postgres` and distinct report names. PostgreSQL needs an isolated database with the required extensions. Supply its connection through `MNEMOSYNE_POSTGRES_DSN`. Keep evaluation writes separate from private memory.

- Check `meta` for the revision, source fingerprint, dataset hashes, backend, seed, partition and cutoff. A clean source check does not pin external libraries or hardware.
- `--baseline` supplies the comparison. `--assert-gate` makes a failing enforced check fail the command. A report generated without that option can contain failures even if the process returned zero.
- The development partition omits the confirmation cases. `--split held-out` selects the reserved partition. Repeatedly adjusting code to its examples compromises the independence of that measurement.
- Older reports may lack detailed rows. They support fewer comparisons. Save both complete JSON files when making a new claim.

See the [runner](https://github.com/onfire7777/Mnemosyne/blob/main/eval/run_quality_gate.py), [dataset manifest](https://github.com/onfire7777/Mnemosyne/blob/main/eval/datasets/quality_gate/manifest.json) and [source provenance checks](https://github.com/onfire7777/Mnemosyne/blob/main/eval/source_provenance.py).

## Read the four views

| View | What enters the store | What to check |
|---|---|---|
| `wide_policy` | Whole sessions with a generous retrieval budget | Longitudinal comparison with the historical baseline. Per-question rows are in top-level `query_details`. |
| `default_policy` | Round-sized items under the shipped policy | What a normal budget retains, including the turn that carries the answer. |
| `production_shaped` | Turns with real speaker roles, projected through the normal direct-user formation path | `MemoryTools.search` with direct and attributed source credit reported separately. |
| `real_use` | Everyday cases mixed with background notes | Compare the returned search hits with the items actually delivered by `prepare_context`. |

A wide-policy score describes that specific setup. A real-use search can abstain and still return evidence for inspection. A context builder can omit obsolete evidence that remains useful for historical searches. Read the individual case when those two surfaces disagree.

For a question such as “When is the workshop?” check whether Thursday appears, whether an old Tuesday note outranks it, whether Tuesday enters the prompt, and whether a follow-up about the old schedule still works. Review both missed answers and unsupported assertions.

For a detailed baseline, inspect each `no_query_regressions` verdict. Its `regressions` field maps each question that got worse to the affected measures. An everyday search may retrieve the correct note and waste more tokens on irrelevant text. Check both the search token ratio and how many irrelevant items reached the prompt. The [comparison rules](https://github.com/onfire7777/Mnemosyne/blob/main/eval/README.md#compare-individual-questions) describe the answerability checks and what can be compared against older reports.

The runner also reports structured state changes and answer-surface diagnostics. Some are outside the composite. Inspect `verdicts` to see what was enforced. `non_saturation` signals when the dataset is becoming too easy to distinguish systems. It is advisory. A high score on that dataset calls for harder independent cases.

## Interpret confidence and abstention

| Measure | Interpretation |
|---|---|
| Recall@5 and nDCG@5 at the default cutoff | Coverage and ordering of relevant evidence. Check the answer-bearing turn as well as its parent session. |
| Precision at returned | How much of what was returned was relevant. Read alongside the number of results. |
| False abstention | The system declined despite an available answer. Pair this with the rate of correct abstention on unanswerable questions. |
| Expected calibration error (ECE) | Weighted gap between predicted confidence and observed correctness in each bin. Smaller is better. Report the binning rule and sample size. |
| Brier score and Brier skill | Squared probability error and improvement relative to a reference predictor. Smaller error and higher skill are better. |
| AUROC | How often the confidence ranking separates correct from incorrect predictions. This says little about whether a stated probability is accurate. |

A correct abstention is a good decision. It still provides no support for a positive answer. A change to the abstention rate can move calibration numbers even when the scores on common answers are unchanged. Keep the raw confidence, decision and reference outcome together.

## Tune a threshold

For an isolated tenant, start with a JSON array of labeled predictions. Each example has `confidence`, `correct` and an optional `prediction_set_size`. Retain representative errors as well as successes. Use data separate from the final evaluation.

```sh
mneme calibration-tune --help
mneme calibration-tune --tenant workshop --memory-type fact \
  --dataset labeled-examples.json --dry-run
```

Inspect the sample counts, coverage, false accepts, set sizes and failure reasons. A rejected fit exits unsuccessfully. Only an accepted fit without `--dry-run` is eligible to update the selected store. Retest on unseen data after changing the corpus, retriever or reranker. See [calibration.py](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/calibration.py) for conformal thresholds, prediction sets and optional neural score calibration.

## Test failures that averages can hide

The [mandatory checks](https://github.com/onfire7777/Mnemosyne/blob/main/eval/harness/test_classes.py) cover rollback across a supersession, erasure with and without corroboration, contested beliefs, containment of untrusted instructions and comparison with a no-memory control. Inspect the attempted attacks and benign controls separately. A finite set of examples cannot establish universal protection.

The [broader evaluation harness](https://github.com/onfire7777/Mnemosyne/blob/main/eval/README.md) has a different purpose. Run `python -m eval.run_eval --quick` for a short diagnostic or omit `--quick` for its longer suites. It writes reports and suite state under `eval/reports/`. A suite still gathering examples can be advisory. Check whether a result was binding before describing a pass.

## Measure performance without hiding losses

1. Use the same source data, clock, policy, model outputs and access scope. Check the ordered results and provenance before comparing latency.
2. Measure opening, first read, warmed reads, writes, close and reopen separately. Record one-time upgrades and index builds.
3. Alternate versions, retain repeated runs, and report median and tail latency. Distinguish process CPU time from elapsed time and peak resident memory from on-disk bytes.
4. Repeat with the real provider. A replay of identical model responses isolates engine cost and omits live inference time.

For measured results tied to specific revisions, see [Results](https://github.com/onfire7777/Mnemosyne/blob/main/README.md#results). For limitations and pending work, see [Roadmap and Status](Roadmap-and-Status).
