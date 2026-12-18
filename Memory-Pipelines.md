# From a user statement to a supported answer

Suppose a user first says “The Aurora workshop is on Wednesday” and then corrects it to Friday. A useful memory system can show where each statement came from, keep earlier history, answer a current question with Friday when the correction applies, and decline to guess the venue.

## Pick the right entry point

| Input | Entry point | Evidence of success |
|---|---|---|
| A short owned statement | `capture` | Read `created`, `idempotent`, `cid` and `branch` together. Inspect `memory_formation` for any projections. |
| A document, imported material or media | `ingest` or the appropriate document/import tool | Check the write acknowledgement, source identity, processing report and any queued work. |
| A current task or turn | Working memory | Verify the session, task, item ID and expiry. |
| A future condition | A prospective intention | Check its state and evaluate it against the specified conditions. |
| A procedure learned from experience | Learning and skill tools | Look for the supporting episode, evaluation and promotion decision. |

For a small reproducible example, follow [Getting started](Getting-Started). The [MCP catalog](MCP-Server-and-Tools) explains which operations appear on each tool surface.

## Capture and ingestion

[`MemoryTools.capture`](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/mcp_tools.py) validates a short statement and builds owner-scoped evidence. An eligible direct user statement can also produce facts and relationships. Keep the actual actor, trust and source separate. A model’s guess about a person must stay distinguishable from the person’s own statement.

The return value separates a new write from a retry. A returned content ID alone cannot prove that a live row exists. Deduplication, replay protection for an erased source and budget deferral have different meanings. When in doubt, check the acknowledgement and read the source back under its intended owner.

Turn mirroring requires a verified matching session. A live turn can produce a working item with a one-hour expiry. A historical import with `mentioned_at` belongs on the backfill path. The live-user flag is reserved for a genuinely new statement.

[`IngestionPipeline`](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/ingestion.py) handles richer input. Its work depends on the request and enabled providers.

1. Check byte limits and provenance. Apply configured pre-persistence scrubbing, classification and residency rules. A scrubber has limited coverage. Keep secrets out of input.
2. Establish trust, sensitivity, capability tags and access policy. A quarantined source is treated as untrusted.
3. Process text, media or a content pointer as appropriate. Identify derived sources and calculate the write signals.
4. Ask the engine to store the source. Check that it is live before deriving a correction or scheduling dependent work.
5. When a queue is available, a new row can enqueue consolidation. Externalized media may also require extraction. Inspect each job independently.

### A correction and an inference follow different rules

An explicit structured correction in the ingestion pipeline qualifies for immediate revision only when the final trust level is direct user, the actor is the user and the subject, predicate and object form a valid correction. The [revision code](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/belief.py) retains the history needed to explain supersession. This is distinct from asking an extractor to infer a new fact from other evidence. A text note containing the word “correction” alone does not satisfy the structured check.

## Consolidation and promotion

The [worker](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/consolidation.py) exposes a default sequence of passes. A payload, its trigger, available sources, providers and remaining budget determine which passes actually run. Inspect the individual pass receipts before assuming a specific result.

| Default order | Responsibility |
|---|---|
| `replayer`, `extractor`, `resolver` | Prioritize sources, extract candidates and resolve entities. |
| `belief_reviser` | Compare claims with the existing record and propose revisions. |
| `skill_inducer`, `lesson_distiller` | Turn supported outcomes into candidate procedures and lessons. |
| `summarizer` | Build source-linked summaries. Hierarchical summarization can aggregate smaller clusters. A single automatically ingested note does not need a second copy as a gist. |
| `forgetter`, `embedder` | Apply eligible memory maintenance and prepare vectors. |
| `promotion_gate` | Test proposed changes against relevant cases. |
| `observation_synthesizer`, `user_model_updater`, `learning_reflect` | Derive observations, update supported user information and review learning signals. |

The [promotion gate](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/gate.py) evaluates a candidate on an isolated branch. It checks failed cases, protected regressions and the gain over the comparison result. A positive margin alone is insufficient. Applicable checks such as independent corroboration can block a fact even after its case tests pass. Repeated summaries of the same statement cannot supply independent sources.

The outcome can be a promoted change, a rejection or a deferral. A worker can complete successfully while declining every proposal. See [Background jobs](Background-Jobs-and-Lifecycle) for how to separate execution failures from ordinary rejections.

## Retrieval and answer assembly

Suppose you said you left the lab on Thursday, then pasted a reply in which an assistant said Friday. For a question about when you left, Mnemosyne prefers your direct statement even if space allows only one result. With only the assistant's statement, it should abstain. See [personal questions and corrections](https://github.com/onfire7777/Mnemosyne/blob/main/docs/retrieval-reliability.md#personal-questions-and-corrections) for examples and limits.

1. Resolve the authenticated reader, branch, time, trust and requested mode.
2. Gather candidates from the applicable memory channels. The engine can use text, vectors, relations or passage evidence. [Engine internals](Engine-Internals) explains the routing choices.
3. Check the current source behind a derived item. Resolve corrections and timestamps. Where a question needs two notes, keep the link between the right subject and the requested property.
4. Combine and rank the surviving evidence. Apply the token budget and check whether enough support remains to answer.
5. Inspect `hits`, `abstained`, `uncertainty_note` and `explain`. If the user asks where the workshop takes place, a date and a duration cannot establish a venue.

For synthesis, see [grounded reflection](https://github.com/onfire7777/Mnemosyne/blob/main/docs/reflect.md). For an answer that must stay current as its sources change, see [maintained mental models](https://github.com/onfire7777/Mnemosyne/blob/main/docs/mental-models.md).

## Temporary state, intentions and prefetch

Working items are scoped to a reader, agent, task, session and branch. Expiry changes what can be recalled even if the process has stayed open. Promotion or consolidation is a separate operation with its own source checks. [The engine contract](https://github.com/onfire7777/Mnemosyne/blob/main/docs/ENGINE-CONTRACT.md) describes the supported working and prospective memory operations.

An intention can be scheduled, updated, evaluated, listed or cancelled. The host is responsible for delivering actual notifications. A stored intention is not a delivery receipt.

[Anticipatory prefetch](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/prefetch.py) ranks predicted requests, limits the number considered and checks the predictability policy. Eligible reads pass the access context and disable access recording. The prefetcher itself keeps no persistent queue of results.

## Debug a missing or unexpected answer

| Symptom | Next check |
|---|---|
| A write returned a CID, but the source is absent | Check creation, deduplication, replay and deferral. Confirm the store and branch. |
| The first client sees a fact and the second does not | Compare the store, tenant, owner and authenticated read scope. See [shared profiles](https://github.com/onfire7777/Mnemosyne/blob/main/docs/shared-profiles.md). |
| A fact changed and a summary still says Wednesday | Check the correction, validity window and source links. Inspect whether the derived view has been refreshed. |
| A source is present but retrieval abstains | Inspect the requested property, dates and actual supporting text. Keep the evidence checks in place. |
| A queue completed with no new facts | Inspect eligibility and the individual promotion decisions before retrying. |

For an end-to-end review, use the [evaluation guide](Calibration-and-Evaluation) and [privacy guide](Security-Privacy-and-Provenance).
