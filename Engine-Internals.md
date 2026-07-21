# Engine Internals

The **engine core** is the substitutable runtime that every other subsystem — CLI, MCP server, consolidation worker, learning loop — talks to. This page covers the `MemoryEngine` contract, its two backends, the retrieval / belief / graph machinery, and the parametric tier. For the schema these operate over see **[[Data Model]]**; for the pipelines that drive them see **[[Memory Pipelines]]**.

## The `MemoryEngine` contract

`engine.py` defines `MemoryEngine` as a **`typing.Protocol`** (a structural interface, not a base class). It is decorated `@runtime_checkable`, so callers can assert substitutability with `isinstance(engine, MemoryEngine)` in addition to static type-checking. Method bodies raise `NotImplementedError` — the protocol is never instantiated directly. **Three** implementations satisfy it — the two compared in detail below, plus the per-tenant single-file `SqliteEngine` (`sqlite_engine.py`; FTS5, `as_of()`, and the prospective/working-memory planes) that the shared-contract parity fixture also covers:

| | `LocalMemoryEngine` (`engine.py`) | `PostgresEngine` (`postgres_engine.py`) |
|---|---|---|
| **Storage** | In-memory dicts + optional local JSON runtime state | PostgreSQL + `pgvector` (the dev `docker-compose.yml` pins the `pgvector/pgvector:pg16` image; the engine source carries no version pin and requires only the `pgcrypto` and `vector` extensions) |
| **Search** | O(n) scans, deterministic local scoring | SQL FTS + pgvector HNSW + recursive PPR |
| **Isolation** | Process-local | RLS per tenant (`mnemosyne_current_tenant()`) |
| **Durability** | Ephemeral / file-backed | ACID, auditable ledger, multi-node |
| **Use** | Dev, tests, offline, CI | Production, multi-tenant |
| **Selected by** | default | `--backend postgres` + `MNEMOSYNE_POSTGRES_DSN` |

Both are **interchangeable behind the protocol**. **Parity tests** (`tests/test_parity_*.py`, `tests/test_shared_engine_contract.py`, `tests/test_engine_contract.py`) assert the backends are **behaviorally / contract-equivalent**, so you can develop against `local` and deploy on `postgres` with confidence. The shared-contract fixture runs every case against all three engines (`@pytest.fixture(params=["local", "postgres", "sqlite"])`), so `SqliteEngine` is held to the same contract.

### Protocol methods

These are the actual members of the `MemoryEngine` Protocol, implemented across every backend that satisfies the protocol:

| Method | Purpose |
|---|---|
| `append_evidence(ev, branch="main")` | Write to the immutable evidence ledger |
| `upsert_assertion(assertion, branch="main")` | Insert / update a belief row |
| `add_relation(relation, branch="main")` | Add a typed graph edge |
| `add_preference(preference)` | Record a user preference |
| `register_entity(tenant_id, canonical, *, alias=None, entity_type="unknown", ...)` | Register / alias a canonical entity → `dict` |
| `vector_search(query, k, filt)` | Dense (embedding) retrieval → `list[Hit]` |
| `lexical_search(query, k, filt)` | Keyword / FTS retrieval → `list[Hit]` |
| `graph_ppr(seeds, k, as_of=None, tenant_id=None, branch=None, use_cache=False)` | Personalized-PageRank multi-hop hits |
| `retrieve(query, tenant_id, branch="main", deep=False, filt=None)` | Fast retrieval → `RetrievalResult` |
| `deep_search(query, tenant_id, branch="main", filt=None)` | Exhaustive multi-hop retrieval → `RetrievalResult` |
| `as_of(subject, predicate, t, tenant_id=None, branch="main")` | Valid-time query: assertions about a `subject`/`predicate` true at moment `t` → `list[Assertion]` |
| `explain(query, tenant_id, branch="main")` | Retrieval-decision explanation dict |
| `correct(tenant_id, user_id, subject, predicate, object_value, correction_text, branch="main", confidence=0.95)` | Apply a user correction |
| `forget(tenant_id, cid, branch="main", ...)` | Erase / tombstone evidence (cascades) |
| `export_tenant(tenant_id)` | Full tenant export (audit / portability) |
| `branch(name, frm="main", kind="scratch", tenant_id=None)` / `merge(frm, into="main", tenant_id=None)` / `discard(branch, tenant_id=None)` | Branch lifecycle (`merge` → `MergeReport`) |
| `set_calibration(calibration)` | Install a `CalibrationSet` |
| `schedule_intention(intention)` | Prospective memory: schedule a canonical `status="scheduled"` `Intention` (non-empty, unique, live `evidence_ids`) → intention id |
| `update_intention(tenant_id, intention_id, *, user_id, agent_id, session_id, due_at=None, action=None, recurrence_policy=None)` | Mutate a scheduled intention (owner- and session-bound) → `Intention` |
| `cancel_intention(tenant_id, intention_id, *, cancelled_by, session_id)` | Owner-bound cancellation of a scheduled intention |
| `evaluate_due_intentions(tenant_id, *, evaluated_at, trigger_context, operating_point)` | Fire due intentions at a caller-supplied precision/recall `operating_point`, in deterministic `(due_at, intention_id)` order → `list[Intention]` |
| `list_intentions(tenant_id)` | List a tenant's intentions → `list[Intention]` |
| `put_working(...)` / `get_working(...)` / `list_working(...)` / `expire_working(...)` | Working memory: tenant/session/item-scoped short-TTL store with deterministic expiry (never implicitly promoted) |

> **Note:** `as_of` is a *valid-time* lookup keyed on `(subject, predicate, t)` (it filters `valid_from`/`valid_to`), not a generic snapshot. Full transaction-time bitemporality is partial — see **[[Roadmap and Status]]**.

### Prospective- and working-memory contract

The protocol's two newest Layer-1 primitives (`docs/ENGINE-CONTRACT.md` (k) and (l)) are a **prospective-memory** plane (scheduled *intentions*) and a **working-memory** plane (short-TTL session context), implemented with parity across all three engines.

**Prospective memory.** `schedule_intention` accepts only a canonical `status="scheduled"` `Intention` whose `evidence_ids` are non-empty, unique, and resolve to live evidence; an optional `session_id` binds the intention to a session, and `update_intention` / `cancel_intention` are owner- and session-bound (a mismatched session token raises `PermissionError`). `evaluate_due_intentions` requires an explicit `ProspectiveOperatingPoint` (a caller-supplied precision/recall point — there is **no** silent default) and fires due intentions in deterministic `(due_at, intention_id)` order; each firing is a single transaction that transitions the intention, appends a provenance-linked audit event, and writes an idempotent firing receipt (`intention_firing_receipts` / `_v2`). Five trigger types are supported: `exact_time`, `time_window`, `event`, `condition`, `dependency_completion`. The `Intention` dataclass, its trigger constants, `ProspectiveOperatingPoint`, and `TriggerEvaluationContext` are all defined in `engine.py` and shared by every engine. The engine method is `evaluate_due_intentions`; the **MCP tool** that wraps it is named `evaluate_intentions`.

**Working memory.** A `WorkingMemoryItem` is tenant-, session-, and item-scoped, must cite live evidence for the same tenant/user/session, and carries a TTL in `(0, 24 h]`. `get_working` / `list_working` expose active items over the half-open window `created_at <= as_of < expires_at` and never cross a tenant or session boundary; `expire_working` deterministically retires items whose `expires_at <= expired_at` and records an audit receipt. Working content stays **outside** the durable evidence ledger and is **never promoted implicitly** — explicit promotion is an app-side `PromotionGate` operation (MCP `working_promote` / CLI `working-promote`) that requires consolidator or operator authority and explicit regression cases, retaining durable state only when the gate passes and leaving the source working item unmodified.

### Module-level helpers (not engine methods)

| Helper | Where | Signature |
|---|---|---|
| `route(query, ctx=None)` | `engine.py` | `→ RoutePlan` — the fast-vs-deep router (below) |
| `agm_operation(classification)` | `belief.py` | `→ str` — maps a belief classification to its AGM theory-change op |

`route()` and `agm_operation()` are standalone functions, not part of the engine interface; callers run `route(q, ctx)` and then dispatch `engine.deep_search` vs `engine.retrieve` themselves. Both `route` and the `RoutePlan` dataclass are defined in `engine.py` (not `retrieval.py`).

## The fast / deep router (`route()`)

`route()` is a **deterministic substring / heuristic** — explicitly *never* an LLM call on the fast path. It returns a `RoutePlan(mode, reason, signals)` with `mode ∈ {fast, deep}`. A query is sent to the **deep** path when any of these fire:

| Trigger | Detail |
|---|---|
| Deep markers | `_DEEP_ROUTE_MARKERS` substrings: `why`, `histor`, `reconstruct`, `trace`, `timeline`, `as of` / `as-of`, `originally`, `evolve` / `evolution`, `decision`, `how did`, `what changed`, `root cause`, `over time`, `across sessions`, `back then` |
| Exhaustive hint | `ctx["required_accuracy"] == "exhaustive"` |
| Historical query | `ctx["as_of"]` timestamp present |
| Long query | `>= 12` whitespace tokens (suggests decomposition) |
| Explicit override | `ctx["mode"]` of `"fast"` or `"deep"` short-circuits everything |

Otherwise it returns the **fast** current-truth path.

## Core data types (`models.py`)

All records are **plain stdlib dataclasses** (no Pydantic). Core: `Evidence`, `Assertion`, `Relation`, `Preference`, `Hit`, `RetrievalResult`. Supporting: `Justification`, `Contradiction`, `MergeReport`, `Resource`, `BeliefRevisionReport`.

A **`Hit`** is a *flat* result record (it does **not** wrap an `Assertion` / `Relation`), with a single composite `score` and a single `channel`:

| Field | Type |
|---|---|
| `id` | `str` |
| `kind` | `Literal["evidence", "assertion", "relation", "preference"]` |
| `tenant_id`, `branch`, `text`, `channel` | `str` |
| `score` | `float` (one composite score) |
| `provenance` | `list[str]` (supporting-evidence CIDs) |
| `trust_tier`, `sensitivity` | `int` |
| `metadata` | `dict` |

> A hit's evidence linkage is carried under `provenance` (a `list[str]` of supporting evidence CIDs). The projection rows it can point at (assertions / relations / preferences) separately carry their own `source_evidence_cids` field — that is **not** a key on a `Hit`.

A **`RetrievalResult`** bundles the answer and the calibration outcome as flat fields — there is no embedded route-plan or structured calibration object; top-level `confidence` is a bare `float`, and the structured diagnostics live under `explain`:

| Field | Type | Meaning |
|---|---|---|
| `query` | `str` | The query |
| `hits` | `list[Hit]` | Ranked results |
| `confidence` | `float` | Calibrated confidence (scalar) |
| `abstained` | `bool` | Whether the engine abstained |
| `uncertainty_note` | `str \| None` | Why it abstained / hedged |
| `token_budget` / `used_tokens` | `int` | Context-budget accounting |
| `explain` | `dict` | Per-decision diagnostics (`explain.channels`, `explain.adapters`, `explain.confidence.score`, …) |

The firing channels and adapters live inside `explain`; **routing is computed by the standalone `route()` before dispatch and is not stored on the result**.

A **`BeliefRevisionReport`** (produced by belief revision) carries `operation`, `assertion_id`, `justification_id`, `affected_assertion_ids`, and `contradictions`.

### Supporting primitives

- **`ids.py`** — `new_id()` (UUID4); `canonical_json()` (stable JSON: `sort_keys`, compact separators); `content_cid(content, metadata=None)` → **SHA-256** over the canonical JSON of `{"content": …, "metadata": …}` (the content address); `bytes_cid(data)` → raw **SHA-256** of bytes, for media / binary content.
- **`text.py`** — dependency-free local retrieval ops: `tokenize()`, `term_counts()`, `lexical_score()`, `cosine()`, `approx_tokens()` (token estimate ≈ `len / 4`, feeds `RetrievalResult` budgeting), and `hashing_embedding(text, dims=256)` — a deterministic **BLAKE2b** signed-hash embedding (**default 256-d**; callers pass `dims=1024` to match the pgvector column). These power the local fallbacks.

> The CID and the local embedding use **different** hashes: `content_cid`/`bytes_cid` are **SHA-256**; the local fallback embedding is **BLAKE2b**. `VECTOR(1024)` is the schema / production embedding dimension — *not* the local fallback default (256-d).

## Retrieval adapters (`retrieval.py` + `providers/`)

Retrieval is built on swappable **adapter protocols**, each with a deterministic local fallback so the engine **always works offline**:

| Adapter | Remote / command impl | Local fallback | Provider names |
|---|---|---|---|
| **EmbeddingProvider** | `HttpEmbeddingProvider`, `CommandMediaEmbeddingProvider` | `HashingEmbeddingProvider` — BLAKE2b hashing embedding, class default **256-d** | `local` / `local-hashing` / `hashing` / `http` |
| **Reranker** | `HttpReranker` (cross-encoder) | `LocalSimilarityReranker` (lexical + cosine blend) | `local` / `local-similarity` / `http` |
| **LexicalRetriever** | `CommandLexicalRetriever` (e.g. ParadeDB / BM25) | native Postgres FTS / `text.lexical_score` | `postgres` / `native` / `command` |
| **GraphRetriever** | `CommandGraphRetriever` (e.g. Apache AGE) | native recursive PPR / `graph.py` | `postgres` / `native` / `command` |

**Dimensionality:** `LocalMemoryEngine` constructs `HashingEmbeddingProvider()` with its class default of **256-d**. The env / config builders default `embedding_dims` to **1024** so vectors match the Postgres `VECTOR(1024)` column. Command / media adapters validate `dims > 0` and normalise every vector via `_normalize_vector` (pad / truncate to the configured `dims`), which keeps the "offline-capable, dimension-matched" story honest.

**Default backends:** the default `lexical_provider` / `graph_provider` are both `postgres` (the native channel factories return `None`, i.e. "use the engine-native Postgres path"), with backend labels `postgres-fts` and `postgres-recursive-ppr`.

**Two construction paths (kept behaviorally identical):**
1. `retrieval.retrieval_adapters_from_env()` — reads environment variables.
2. `providers.build_adapters_from_config(config, registry=…)` over a `ProviderRegistry` / `default_registry()` — config-mapping driven, registrable with deployment-specific providers without editing engine code.

Recognized config keys (env equivalents share the `MNEMOSYNE_*` prefix): `embedding_provider` (`local`), `embedding_dims` (1024), `embedding_url` / `embedding_model` / `embedding_api_key`; `reranker_provider` (`local`), `reranker_url` / `reranker_model` / `reranker_api_key`; `lexical_provider` (`postgres`), `lexical_command` / `lexical_backend` (`postgres-fts`); `graph_provider` (`postgres`), `graph_command` / `graph_backend` (`postgres-recursive-ppr`); `retrieval_timeout` (30.0).

**Command adapters are shell-free:** invoked with JSON on stdin, JSON on stdout, no secret-bearing argv. See **[[Security Privacy and Provenance]]**.

**Diagnostic signals** exposed by `retrieval.py`: `query_support()`, `semantic_entropy()`, `activation_explain()`.

Validate a deployment's providers without running traffic:
```bash
mneme provider-check --provider-manifest ./providers.json
```

## Belief revision — the truth-maintenance system (`belief.py`)

Beliefs are **revised, never overwritten**, under AGM-style minimal-change semantics. The classifier `BeliefRevisionCore.classify()` returns one of five **classifications** — these are belief-core outputs, *not* engine methods:

| Classification | Rule | AGM op (`agm_operation`) |
|---|---|---|
| `ADD` | No conflicting peer | expansion |
| `UPDATE` | Same object, stronger confidence / new evidence | expansion |
| `NOOP` | Same object, nothing new | none |
| `SUPERSEDE` | Different object, and either **strictly more trusted** (lower trust tier) **or** strictly newer valid time | revision |
| `CONTEST` | Different object, not newer and not more trusted | expansion |

`BeliefRevisionCore` (constructed over a `LocalMemoryEngine`) has a richer surface:

| Method | Behavior |
|---|---|
| `classify(assertion, branch)` | Returns the classification above |
| `revise(assertion, branch, rule=None)` | Upserts, attaches a `Justification`, opens contradictions on SUPERSEDE / CONTEST → `BeliefRevisionReport` |
| `apply_tier0_correction(assertion, branch)` | **Synchronous tier-0 user-correction hot path (§20.7 / §30.2):** forces trust tier 0 + `active` and supersedes any conflicting lower-trust memory *in the same turn, regardless of valid time*, bypassing the async consolidation candidate gate |
| `add_derived_belief(assertion, dependency_ids, …)` | Revise + record justification dependencies |
| `cascade_invalidate(tenant_id, assertion_id, reason)` | BFS over the justification dependency graph, marking transitive dependents `retracted` |
| `contested_hypotheses(tenant_id, subject, predicate, …)` | Competing live hypotheses, confidence-normalised so probabilities sum to **1.0** |
| `atms_label(tenant_id, assertion_id, …)` | **ATMS** (assumption-based truth-maintenance) `"in"` / `"out"` belief label |

`assertions.status` is DB-enforced (`CHECK`) to the canonical six states: `candidate`, `active`, `superseded`, `contested`, `quarantined`, `retracted`.

```mermaid
stateDiagram-v2
    [*] --> candidate: extract
    candidate --> active: promotion gate (candidate -> active)
    candidate --> quarantined: low-trust / poison
    active --> superseded: SUPERSEDE (newer / more-trusted wins; superseded_by set)
    active --> contested: CONTEST (conflicting evidence)
    contested --> active: resolved in favor
    contested --> retracted: resolved against
    active --> retracted: forget / cascade (>= 2 corroborations)
```

> Edge labels `SUPERSEDE` / `CONTEST` are `classify()` outputs; `candidate -> active` is the **promotion gate**, not a belief operation.

**Rails (§31):** SUPERSEDE is bounded by **Rail 1** (≤ 5% supersession per pass; `max_supersession_rate = 0.05`). On CONTEST, the contradiction is logged in the `contradictions` table (columns `id, tenant_id, a, b, detected_at, status` default `'open'`, `resolution` — **no severity column**), and retrieval becomes more likely to abstain. FORGET / RETRACT requires **≥ 2 independent corroborations** (**Rail 2**; `min_corroboration_for_delete = 2`) and cascades to dependents that lack independent support. See **[[Security Privacy and Provenance]]** for the full rail set.

Validate the belief-revision contract cases:
```bash
mneme belief-revision-check --cases ./belief-revision.json \
  --require-case supersession-contradiction \
  --require-case cascade-invalidation \
  --require-case contested-hypotheses
```

## Graph & personalized PageRank (`graph.py`)

`relations` form a typed knowledge graph. The `GraphAdapter` Protocol exposes `ppr(seeds, k, as_of=None, tenant_id=None, branch=None)` — **HippoRAG-style Personalized PageRank** seeded from query entities to surface multi-hop-relevant memories (the engine wrapper `graph_ppr` adds `use_cache=False`). In Postgres this is a **recursive SQL** traversal; locally it's an in-memory PPR. The `as_of` / `tenant_id` / `branch` parameters make it tenant- and time-scoped.

Query the graph directly (all flags below verified against `cli.py`):

```bash
# Neighbors of one or more seed entities (--seed is required and repeatable)
mneme graph-neighbors --tenant tenant-a --seed "Postgres"

# Multi-hop PPR query (--hops controls depth; --seed repeatable)
mneme graph-query --tenant tenant-a --seed "Postgres" --hops 2

# Timeline of an entity's relations (uses --entity)
mneme graph-timeline --tenant tenant-a --entity "Postgres"

# Valid-time graph snapshot for a subject / predicate (--subject / --predicate / --time)
mneme graph-as-of --tenant tenant-a --subject "Postgres" --predicate "preferred_by" \
  --time 2026-01-01T00:00:00Z
```

## Branchable memory

Memory is **branchable** like git. The `branches` table carries `from_branch`, a `head` commit-pointer (`BYTEA`), and a `kind`. `branches.kind` is a **free `TEXT` column (`DEFAULT 'scratch'`) with no DB check-constraint enum**: `main` is created with `kind='protected'`, ordinary new branches default to `'scratch'`, and the **promotion gate creates `'canary'` branches** for speculative cases (`gate.py`). A separate `merges` table records merge events. This lets the consolidation worker do speculative work on a scratch / canary branch, run the promotion gate, and **merge** only if protected cases pass — otherwise **discard** the branch. Surfaced via `branch` / `merge` / `discard` (`merge` returns a `MergeReport`).

## Parametric tier (`parametric.py`)

An isolated, learned **promotion boundary** (`ParametricTier` + `ParametricInvariantRails`, with `CommandParametricTrainer` for external trainers). It is fenced: operator-grade authorization is required, mutation-rate / reward / sink / gate rails are enforced, every proposal persists rollback metadata, and production trainer evidence is gated by `parametric-trainer-check`.

The subcommands and their **verified** flags:

| Command | Key flags |
|---|---|
| `parametric-propose` | `--tenant` (required), `--role {reader,agent,consolidator,operator}`, `--source-trust-tier` |
| `parametric-evaluate` | `--artifact-uri` (required), `--role`, `--source-trust-tier`, `--protected-case-count`, `--gate-failed`, `--protected-regression` |
| `parametric-rollback` | `--artifact-uri` (required), `--reason` (required), `--role`, `--source-trust-tier` |
| `parametric-trainer-check` | trainer-evidence gate for production promotion |

The trainer adapter is selected by the **global** worker flags `--parametric-provider {local,command}` + `--parametric-command` (on the top-level parser, used by the consolidation / learning worker), not by the `parametric-*` subcommands themselves. Setting `--parametric-provider command` requires `--parametric-command`. See **[[Background Jobs and Lifecycle]]**.

## Related pages

- **[[Memory Pipelines]]** — the pipelines that drive these components
- **[[Data Model]]** — the schema the engine operates over
- **[[Calibration and Evaluation]]** — the calibration / abstention gate that ends every retrieval
- **[[Background Jobs and Lifecycle]]** — consolidation, lifecycle, and parametric promotion jobs
- **[[Security Privacy and Provenance]]** — the §31 invariant rails and command-adapter safety
- **[[CLI Reference]]** · **[[Configuration]]** · **[[Architecture Overview]]**