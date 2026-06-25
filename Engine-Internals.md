# Engine Internals

This page covers the **engine core** (subsystem ②) and the retrieval/belief/graph machinery it drives.

## The `MemoryEngine` contract

`engine.py` defines `MemoryEngine` as a Python **`Protocol`** — an interface, not a base class. Two implementations satisfy it:

| | `LocalMemoryEngine` (`engine.py`) | `PostgresEngine` (`postgres_engine.py`) |
|---|---|---|
| **Storage** | In-memory dicts + local JSON runtime state | PostgreSQL 16 + pgvector |
| **Search** | O(n) scans, deterministic local scoring | SQL FTS + pgvector HNSW + recursive PPR |
| **Isolation** | Process-local | RLS per tenant (`mnemosyne_current_tenant()`) |
| **Durability** | Ephemeral / file-backed | ACID, auditable ledger, multi-node |
| **Use** | Dev, tests, offline, CI | Production, multi-tenant |
| **Selected by** | default | `--backend postgres` + `MNEMOSYNE_POSTGRES_DSN` |

Both are **interchangeable**: the CLI, MCP server, consolidation worker, and learning loop all talk to the `MemoryEngine` interface. **Parity tests** (`tests/test_parity_*.py`, `tests/test_shared_engine_contract.py`, `tests/test_engine_contract.py`) assert byte-for-byte equivalent behavior, so you can develop against `local` and deploy on `postgres` with confidence.

### Core operations (the contract surface)
- `append_evidence(...)` — write to the evidence ledger
- `get(...)` — fetch evidence/projection by id/cid
- `route(query)` → a `RoutePlan` (`fast` | `deep`)
- `retrieve(query, tenant_id, ...)` → `RetrievalResult`
- `deep_search(...)` — multi-hop retrieval
- `as_of(t)` — bitemporal time-travel query
- branch / merge / discard / forget / export
- belief operations (correct, supersede, confirm, contest)

## Core data types (`models.py`)

`Evidence`, `Assertion`, `Relation`, `Hit`, `RetrievalResult` — plain stdlib dataclasses (no Pydantic). A `Hit` wraps an `Assertion`/`Relation` plus its per-adapter scores (lexical, vector, graph, reranker) and provenance CIDs. `RetrievalResult` bundles the hit list, the route plan, the calibration outcome, and the abstention decision.

Supporting primitives:
- `ids.py` — `new_id()`, `content_cid()`, `canonical_json()` (stable JSON serialization → stable content addresses).
- `text.py` — dependency-free text ops: `tokenize()`, `lexical_score()`, `hashing_embedding()` (deterministic SHA-256 → 1024-d vector), `cosine()`. These power the local fallbacks.

## Retrieval adapters (`retrieval.py` + `providers/`)

Retrieval is built on swappable **adapter protocols**, each with a deterministic local fallback so the engine always works offline:

| Adapter | Remote implementation | Local fallback | Selected via |
|---|---|---|---|
| **EmbeddingProvider** | `HttpEmbeddingProvider`, `CommandMediaEmbeddingProvider` | `HashingEmbeddingProvider` (SHA-256 → 1024-d) | `--embedding-provider`, `MNEMOSYNE_EMBEDDING_*` |
| **Reranker** | `HttpReranker` (cross-encoder) | `LocalSimilarityReranker` (cosine) | `--reranker-provider`, `MNEMOSYNE_RERANKER_*` |
| **LexicalRetriever** | `CommandLexicalRetriever` (e.g. ParadeDB/BM25) | native Postgres FTS / `text.lexical_score` | `--lexical-provider`, `MNEMOSYNE_LEXICAL_*` |
| **GraphRetriever** | `CommandGraphRetriever` (e.g. Apache AGE) | native recursive PPR / `graph.py` | `--graph-provider`, `MNEMOSYNE_GRAPH_*` |

The registry (`providers/__init__.py`, `retrieval_adapters_from_env()`) resolves adapters from environment or a `providers.json` manifest. `retrieval.py` also exposes diagnostic signals: `query_support()`, `semantic_entropy()`, and `activation_explain()`. Command adapters are invoked **without a shell**, passing JSON on stdin and expecting JSON on stdout — no secret-bearing argument echo.

Validate a deployment's providers without running traffic:
```bash
python -m mnemosyne.cli provider-check --provider-manifest ./providers.json
```

## Belief revision — the truth-maintenance system (`belief.py`)

Beliefs are not overwritten; they are **revised** under AGM-style semantics (`BeliefRevisionCore.agm_operation`). Each operation maps to a status transition on `assertions`:

```mermaid
stateDiagram-v2
    [*] --> candidate: extract
    candidate --> active: promotion gate pass
    active --> superseded: UPDATE / SUPERSEDE (new active replaces old)
    active --> contested: conflicting evidence (CONTEST)
    contested --> active: resolved in favor
    contested --> retracted: resolved against
    candidate --> quarantined: low-trust / poison
    active --> retracted: forget (≥2 corroborations)
```

- **ADD** — introduce a new candidate belief.
- **UPDATE / SUPERSEDE** — a newer belief replaces an older one; the old row becomes `superseded` and points forward (`superseded_by`), preserving history. Bounded by Rail 1 (≤5 % supersession per pass).
- **CONTEST** — conflicting evidence marks beliefs `contested`; the contradiction is logged in the `contradictions` table with a severity, and retrieval becomes more likely to abstain.
- **FORGET / RETRACT** — deletion requires **≥2 independent corroborations** to be safe (Rail 2), and cascades to dependent assertions that have no independent support.

Test/validate these cases:
```bash
python -m mnemosyne.cli belief-revision-check --cases ./belief-revision.json \
  --require-case supersession-contradiction \
  --require-case cascade-invalidation \
  --require-case contested-hypotheses
```

## Graph & personalized PageRank (`graph.py`)

`relations` form a typed knowledge graph. `GraphAdapter.ppr(seeds, k)` runs **personalized PageRank** from query-seeded entities to surface multi-hop-relevant memories. In Postgres this is a **recursive** SQL traversal; locally it's an in-memory PPR. The graph is queryable directly:

```bash
python -m mnemosyne.cli graph-neighbors --tenant tenant-a --entity "Postgres"
python -m mnemosyne.cli graph-query     --tenant tenant-a --subject "Postgres" --predicate "preferred_by"
python -m mnemosyne.cli graph-timeline  --tenant tenant-a --entity "Postgres"
python -m mnemosyne.cli graph-as-of     --tenant tenant-a --entity "Postgres" --at 2026-01-01T00:00:00Z
```

## Branchable memory

Memory is **branchable** like git: `branches` has a `head` commit pointer, a `from_branch`, and a `kind` (`scratch`/`merge`). This lets the consolidation worker do speculative work on a scratch branch, run the promotion gate, and only **merge** if protected cases pass — otherwise **discard** the branch. Surfaced via `branch`, `merge`, `discard`.

## Parametric tier (`parametric.py`)

An isolated, learned **promotion boundary** that can be trained by an external trainer provider (`--parametric-provider command --parametric-command …`). It is fenced by rails: operator-grade authorization is required, mutation-rate/reward/sink/gate rails are enforced, every proposal persists rollback metadata, and production trainer evidence is gated by `parametric-trainer-check`. Surfaced via `parametric-propose` / `parametric-evaluate` / `parametric-rollback`. See **[[Background Jobs and Lifecycle]]**.

## Where this connects
- The pipelines that drive these components: **[[Memory Pipelines]]**
- The schema these operate over: **[[Data Model]]**
- The calibration gate that ends every retrieval: **[[Calibration and Evaluation]]**
