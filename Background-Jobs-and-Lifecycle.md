# Background jobs and memory lifecycle

A source can be safely stored before a summary, derived fact or search index is ready. To diagnose an apparent delay, first find the source in the correct tenant and branch. Then check the queue that the producer actually used and the worker result for that job.

## Run a harmless job end to end

Use a fresh `worker-demo` directory. These commands use the same SQLite queue in three separate processes. The job records queue and metric counts without importing any personal notes.

```sh
mneme --backend sqlite --store ./worker-demo --queue-backend sqlite --queue-tenant demo queue-enqueue --kind observability_snapshot --payload '{}'
mneme --backend sqlite --store ./worker-demo --queue-backend sqlite --queue-tenant demo worker-run --kind observability_snapshot --max-cycles 1 --limit 1
mneme --backend sqlite --store ./worker-demo --queue-backend sqlite --queue-tenant demo queue-snapshot
```

Look for one queued job, followed by a worker result with `status` set to `complete` and `attempts` set to `1`. The final snapshot of this fresh queue should contain no jobs. Successful completion removes the durable queue row, which can contain excerpts from source evidence. Keep the worker result if you need proof of completion. An empty queue by itself does not prove a worker ran.

## How workers share work

The CLI has three queue choices. `local` uses the runtime state when available, `sqlite` uses a tenant database, and `postgres` uses PostgreSQL. The CLI defaults to `local`. MCP defaults to the memory backend. Set the queue and tenant explicitly for separate workers. See [Configuration](Configuration).

- `queue-snapshot` lists jobs and status counts. Its output can contain private payloads and errors.
- `queue-drain` processes a bounded batch. `worker-run` supports multiple cycles, a per-cycle limit, a job kind filter, idle exit and a polling interval.
- A durable lease identifies one running attempt. If a lease expires and another worker claims the job, the old worker cannot acknowledge the newer attempt. Handlers should tolerate retries.
- A failed job can move to `retry` and eventually `dead`. Check the payload, worker error, dependency health and any effects already committed before deciding whether to submit fresh work. Recheck access and expiry first.

## What each job does

| Job kind | What to verify |
|---|---|
| `consolidate_evidence` | Inspect which candidate facts were promoted or rejected and the source IDs behind each result. |
| `consolidate_sleep` | Check the selected items, pass outcomes, time budget and remaining work. The budget is checked during processing. A provider or storage operation already in progress can take longer. |
| `learning_consolidate` | Check the session and the real outcomes used for learning. The handler requires the main branch. |
| `projection_recompute` | Confirm that derived representations reflect the current sources and that withdrawn content stays unavailable. |
| `media_extract` | Verify the object, residency policy, byte limit and extraction result. |
| `calibrate` | Inspect the cases and the calibration result. Check the effect on incorrect answers and abstentions. |
| `lifecycle_sweep` | Review the returned state for each supplied item, including rehearsal and demotion flags. |
| `eval_suite` | Examine per-case outcomes and any failures in protected cases. |
| `observability_snapshot` | Check the queue counts and metrics returned by the worker. |

The [handler registry](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/jobs.py), [queue implementations](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/queue.py) and [consolidation worker](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/consolidation.py) are the runtime references. Individual host integrations may also schedule maintenance outside this CLI worker.

Consolidation limits how many active facts it can supersede and how much memory it can prune in one pass. SQLite and PostgreSQL read both sets from one snapshot. If another client erases a source during the check, the two limits reflect the same side of that change. Erased evidence and retired summaries do not count as active memory.

## When detail fades

The [lifecycle policy](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/lifecycle.py) tracks how much detail a memory retains. Its order is verbatim, extractive summary, abstractive gist, then statistical trace. A demotion decision moves an eligible item down one tier at a time. Protected items keep their tier. The sweep applies rehearsal scheduling and then evaluates utility against the configured threshold, which defaults to `0.18`.

The policy calls for abstention if the only supporting state is a gist or statistical trace marked at risk of confabulation. A sweep over supplied state records is separate from deleting source data. Use the [privacy and provenance procedures](Security-Privacy-and-Provenance) for access changes, revocation, erasure and restore checks.

## Learning and maintenance

When two clients share a store, erasing an outcome in one can change the scores the other can support. A cached total must follow the committed history, including older outcomes folded by retention. The [learning guide](https://github.com/onfire7777/Mnemosyne/blob/main/docs/learning.md#when-two-assistants-learn-from-the-same-store) describes how the next writer checks those limits.

Keep the receipt for context served to the assistant. Record which evidence the assistant used, the outcome of actual tools and any correction from the user. A declared use is evidence of application. A passing verification requires its own observation. See [outcome-grounded learning](https://github.com/onfire7777/Mnemosyne/blob/main/docs/learning.md), [maintained answers](https://github.com/onfire7777/Mnemosyne/blob/main/docs/mental-models.md) and [calibration and evaluation](Calibration-and-Evaluation).

[Memory pipelines](Memory-Pipelines) · [Operations and preflight](Operations-and-Production-Preflight) · [CLI reference](CLI-Reference#testing-and-queue-workers)
