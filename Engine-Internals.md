# How a search reaches its evidence

A client asks how long the Aurora workshop lasts. A transcript mentions “Aurora”, a note gives the duration and a later correction changes it. The engine must identify what the reader can see, which version applies and whether the sources support the answer. A faster search is useful only if it preserves those decisions.

## Choose the engine that owns the data

| Engine | Use it for | What to check first |
|---|---|---|
| `LocalMemoryEngine` | An embedded Python application, a test or an explicitly configured file | A new in-memory instance starts empty. Reuse the same instance or open the same file. |
| `SqliteEngine` | A persistent directory on one machine | The directory contains tenant databases. Point every local client at the same directory and agree on tenant and user. |
| `PostgresEngine` | A service backed by PostgreSQL | Verify the schema, extensions, tenant context and database roles. Test the application connection separately from the migration connection. |

A backend is the system of record. Embedding models, rerankers, full-text indexes and graph adapters help retrieve records. A client that points at an empty database cannot recover the previous client's history by choosing the same model.

The [engine protocol](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/engine.py) defines the Python surface. The [storage contract](https://github.com/onfire7777/Mnemosyne/blob/main/docs/ENGINE-CONTRACT.md) describes which operations belong to storage and which run in the shared application code. See the [data model](Data-Model) for identifiers and timestamps.

## Follow a read in Python

This example stays in memory and uses the built-in adapters. The filter describes a trusted local caller. A server must derive the reader’s identity from its authenticated session.

```python
from mnemosyne.engine import LocalMemoryEngine
from mnemosyne.models import Evidence

engine = LocalMemoryEngine()
cid = engine.append_evidence(Evidence(
    tenant_id="demo", user_id="reader", actor="user", source_type="chat",
    content="The Aurora workshop lasts 90 minutes.", trust_tier=0,
))
result = engine.retrieve_with_route(
    "How long is the Aurora workshop?",
    tenant_id="demo",
    filt={"user_id": "reader", "principal": "reader", "role": "reader"},
    record_access=False,
)
print(result.explain["route"])
print(result.abstained, result.uncertainty_note)
print([(hit.id, hit.text) for hit in result.hits if hit.id == cid])
```

The final line lets you compare the retrieved record with the content identifier returned by the write. If a hit is a derived assertion, inspect its provenance as well. The result carries evidence for an answer. A host can use it to compose a response.

### Routing

`retrieve_with_route` combines the filter and optional routing context and calls [`route`](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/_engine_common.py). The context can override the routing signals. The original filter still controls the read.

- An explicit `mode` of `fast` or `deep` wins.
- Otherwise a deep-query marker, `required_accuracy="exhaustive"`, an `as_of` request or at least 12 whitespace-separated tokens selects the deep route.
- With none of those signals the plan selects fast recall.

Inspect `result.explain["route"]` for the mode, reason and signals. Code that already knows how much work to do can pass `deep` directly to `retrieve`. A historical request needs a timestamp in the actual filter to constrain evidence.

### Candidate generation and scoring

| Step | Work performed | Reason to inspect it |
|---|---|---|
| Scope | Apply tenant, branch, ownership, trust, sensitivity and access rules. Check sources behind derived records. | Missing evidence may be deliberately withheld. |
| Candidates | Collect eligible text, vector, graph and specialized memory results. A requested mode can change the participating channels. | A missing vector need not remove a valid lexical match. |
| Ranking | Combine results, score support, handle time and resolve relevant alternatives. Optional providers may supply embeddings or reranking. | A name match can identify a different person or an obsolete fact. |
| Assembly | Choose evidence that fits the budget and assess whether to abstain. | Inspect `hits`, `confidence`, `uncertainty_note`, `used_tokens` and `explain` together. |

The [shared pipeline](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/pipeline.py) composes the channels. [Retrieval adapters](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/retrieval.py) bind the scoring implementations. [Retrieval reliability](https://github.com/onfire7777/Mnemosyne/blob/main/docs/retrieval-reliability.md) describes grounding, corrections, source-only lookups and limits of the checks.

### What can be reused

- A lexical index can share term counts for identical text while preserving each document’s position. Duplicate passages may have different owners or citations.
- The Rust passage index can reuse token counts when only the capitalization of a speaker label changes. The user and assistant still have separate passages. An assistant’s suggestion cannot become evidence of what the user said this way.
- New PostgreSQL stores reserve space on each evidence page. When a read changes access metadata and the updated row still fits, PostgreSQL can often keep the existing index entries. [Existing stores](https://github.com/onfire7777/Mnemosyne/blob/main/docs/ENGINE-CONTRACT.md#postgresql-upgrade-checks) can keep their original layout.
- A stored embedding is meaningful in its model space. Changing providers can require a backfill. Check the [provider guide](https://github.com/onfire7777/Mnemosyne/blob/main/docs/local-retrieval-providers.md) before comparing scores across configurations.
- SQLite can reuse an authorized projection while the underlying snapshot is valid. Replacing a source, changing its policy or crossing an expiry boundary can change what a query may return.
- A passage index records text digests and document positions. A load checks the cache and matches it to the requested passages. A verified prefix can be extended. A mismatch requires rebuilding from readable evidence.
- Full-result caching is an independent opt-in setting. Compare a repeated request against a fresh read when diagnosing stale answers. A normal read can record access, which may itself change state.

## Time, corrections and branches

[Belief revision](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/belief.py) compares assertions for a subject and property. Record the evidence behind a correction and the time it became true. A historical query can ask about an earlier interval even if the system learned of that interval later.

Branches let you try a change before merging or discarding it. Reads of an existing fact stay with the branch where they happened. For example, if you review a saved address in a draft and merge a new phone number, the address keeps its original read history on the main branch. An independent source can still confirm a fact.

The [merge receipt](https://github.com/onfire7777/Mnemosyne/blob/main/docs/ENGINE-CONTRACT.md#cross-engine-assertion-identity-map) links promoted facts to their saved IDs. Replaying an unchanged copy preserves its timestamps. Older releases could update them during a merge, so a historical timestamp alone is weak evidence of a real read.

A relation graph links entities through cited records. Personalized PageRank can surface neighbors beyond literal matches. Use `graph-neighbors` for adjacent entities, `graph-query` for multiple hops, `graph-timeline` for events and `graph-as-of` for a subject, predicate and time. These commands need existing relations. A standalone text note may have no graph edges. See the [CLI reference](CLI-Reference).

## Extending the engine

1. Preserve write acknowledgements, source identity, expiry, erasure, branch isolation and transaction boundaries. Add conformance cases for both direct and derived reads.
2. Keep ranking, calibration, promotion and token budgeting in the shared layers. Match the reference results before enabling a new fast path.
3. Test cold and warm reads, updates between reads, equal scores, Unicode, opt-outs and provider changes. The [native extension](https://github.com/onfire7777/Mnemosyne/tree/main/rust/mnemosyne-native) is optional. Python remains available for supported fallbacks.
4. Keep model training separate from ordinary recall. The [parametric tier](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/parametric.py) exposes training, artifact storage and promotion checks. Capturing a note does not by itself change model weights.

Continue with [memory pipelines](Memory-Pipelines), [calibration and evaluation](Calibration-and-Evaluation) or the [development guide](Development-Guide).
