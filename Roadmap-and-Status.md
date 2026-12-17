# Roadmap and status

Use [the release tags](https://github.com/onfire7777/Mnemosyne/tags) to identify a version and [the main branch history](https://github.com/onfire7777/Mnemosyne/commits/main/) to see subsequent changes. This wiki describes the source on `main`. An installed Python package, a Rust extension and an already running memory server can each be at different revisions.

## What you can use

| Capability | How to check it in your setup |
| --- | --- |
| Capture, search, corrections and erasure | Run [the local example](Getting-Started) in a disposable store. Read the returned source and try a correction. |
| Local files, SQLite and PostgreSQL | Compare [engine behavior](Engine-Internals). Use the backend you intend to deploy for the final checks. |
| Several clients sharing one owner's history | Set up [a personal profile](https://github.com/onfire7777/Mnemosyne/blob/main/docs/shared-profiles.md). Test a cross-client read and a different owner's denied read. |
| Evidence-backed answers and maintained summaries | Review [retrieval behavior](https://github.com/onfire7777/Mnemosyne/blob/main/docs/retrieval-reliability.md), [reflection](https://github.com/onfire7777/Mnemosyne/blob/main/docs/reflect.md) and [mental models](https://github.com/onfire7777/Mnemosyne/blob/main/docs/mental-models.md). |
| Learning from outcomes | Follow [the learning guide](https://github.com/onfire7777/Mnemosyne/blob/main/docs/learning.md). Verify the recorded outcome and the decision to promote, defer or reject the change. |
| Optional accelerators and external services | Inspect `mneme profile doctor` and [configuration](Configuration). Check which implementation was active during measurement. |

The [MCP reference](MCP-Server-and-Tools) distinguishes the tools a personal agent normally receives from the full administration surface. A tool in the source tree may be unavailable under a particular client, role or policy.

## How to interpret results

The [results table](https://github.com/onfire7777/Mnemosyne/blob/main/README.md#results) links to dated runs. Check the revision, dataset, split, reader and scoring method before comparing numbers. The [evaluation guide](https://github.com/onfire7777/Mnemosyne/blob/main/eval/README.md) and [wiki walkthrough](Calibration-and-Evaluation) explain what to rerun.

- **Retrieval** asks whether the right evidence was found and how highly it ranked. Check individual misses and irrelevant passages alongside averages.
- **Answers** depend on what reached the reader and what it did with those passages. Confirm corrections, names, time and abstention on questions with insufficient evidence.
- **Confidence** is a separate measure. A change can improve accuracy while worsening calibration in some confidence ranges. Report both.
- **Speed** depends on corpus size, backend, models, hardware and cache state. Measure warm and cold requests separately. Check that the same evidence and permissions were used.
- **Operations** depend on the actual deployment. [Preflight and capture](Operations-and-Production-Preflight) explain how to verify a particular installation.

## Planning history

The [original blueprint roadmap](https://github.com/onfire7777/Mnemosyne/blob/main/docs/ROADMAP-TO-100.md) describes an earlier milestone. Its completion percentages and production attestations apply only to the scope and dates they name. The [benchmark roadmap](https://github.com/onfire7777/Mnemosyne/blob/main/.planning/ROADMAP.md) records later work and outstanding evidence at the time of writing. The [benchmark repository note](https://github.com/onfire7777/Mnemosyne/blob/main/docs/benchmark/MNEMETRIC-REPOSITORY.md) explains the historical separation of the projects.

For current work, check [issues](https://github.com/onfire7777/Mnemosyne/issues), [pull requests](https://github.com/onfire7777/Mnemosyne/pulls), [CI results](https://github.com/onfire7777/Mnemosyne/actions) and the [development guide](Development-Guide). For a specific claim, use the report attached to that revision or reproduce it in the target environment.
