# Memory Pipelines

Mnemosyne has two hot paths — **write/ingest** and **read/retrieve** — and one background path — **consolidation**. This page traces each end-to-end and names the module that owns every stage, grounded in the source at `src/mnemosyne/`.

> Module shorthand used below: `ingestion.py` (`IngestionPipeline`), `consolidation.py` (`ConsolidationWorker`, `run_job`, `MutationRailBudget`), `engine.py` (`route()` / `RoutePlan` / `LocalMemoryEngine.retrieve`), `retrieval.py` (channel adapters), `gate.py` (`PromotionGate`), `queue.py` (queues), `security.py` (`authorize_write` / `sanitize_retrieved_text`), `ids.py` (content addressing).

---

## Write / ingest path

Ingestion is **append-only and never rejects**: every accepted request produces exactly one evidence row. Authorization, provenance, residency, and trust/taint tagging shape *how* the evidence is stored and labeled (and whether it is quarantined), not whether it is written. Write *authorization* is `security.authorize_write` — **not** `gate.py`, which is the consolidation-only promotion gate described later.

```mermaid
flowchart TB
    IN["raw input<br/>text · blob · multimodal<br/>(IngestRequest)"] --> PV["1 · provenance.verify()<br/>SignedProvenanceVerifier<br/>→ quarantine? trust_delta"]
    PV --> CLS["2 · classify_request()<br/>trust_tier · capability_tags<br/>PII · sanitize-as-data"]
    CLS --> RES["3 · residency + privacy<br/>enforce_residency / _transfer<br/>classify_privacy → access_policy"]
    RES --> EXT["4 · externalize large/media<br/>object_store.put_bytes()<br/>→ content_pointer + Resource"]
    EXT --> MEMB["5 · optional media embedding<br/>(non-text + provider set)"]
    MEMB --> DER["6 · derive text<br/>extract_derived_text()"]
    DER --> CID["7 · content_cid(content, metadata)<br/>predicted address + dedupe check"]
    CID --> EV[("8 · engine.append_evidence()<br/>evidence row · append-only")]
    EV --> T0{"9 · tier-0 user correction?"}
    T0 -->|yes| UP["upsert_assertion()<br/>immediate active supersession<br/>(bypasses warm loop)"]
    T0 -->|no| ENQ
    UP --> ENQ["10 · enqueue jobs<br/>(if new)"]
    ENQ --> MJ["media_extract job<br/>(non-text, no derived text)"]
    ENQ --> CJ["consolidate_evidence job"]
```

### Stages (exact order in `IngestionPipeline.ingest`)

| # | Stage | Module / call | What happens |
|---|-------|---------------|--------------|
| 1 | **Provenance** | `provenance.SignedProvenanceVerifier.verify()` | Runs **first**. Returns `valid` / `trusted` / `quarantine` (boolean) / `trust_delta`. A `quarantine` verdict forces `trust_tier = UNTRUSTED_EXTERNAL` (5) and adds the `quarantined` tag; it does **not** drop the input. |
| 2 | **Classify** | `classify_request()` | Computes base `trust_tier`, `capability_tags`, PII tags, and `sensitivity` (a `SMALLINT`, default `0`). Imperative low-trust text gets `imperative-untrusted` + `sanitize-as-data`; untrusted text (tier 5) gets `data-only` + `no-write-authority`. |
| 3 | **Residency + privacy** | `enforce_residency`, `enforce_residency_transfer`, `classify_privacy` | Validates the source residency, records any `cross_region_transfer`, and stamps `access_policy` with `residency`, `data_class` (`pii`/`standard`), and `max_sensitivity`. |
| 4 | **Externalize** | `object_store.put_bytes()` (`storage.py`) | Blob, non-text modality, or text over `inline_text_limit` is written to the content store; the returned `content_pointer` (and `Resource`) are kept. Store is `LocalObjectStore` or the AES-256-GCM `EncryptedLocalObjectStore` with a command-backed (Vault-transit) or local key. |
| 5 | **Media embedding** | `media_embedding_provider.embed_media()` | Optional — only for externalized non-text payloads when a provider is configured; adds `raw-media-embedding-indexed`. |
| 6 | **Derive text** | `media.extract_derived_text()` | For media, derives text (OCR/STT outputs already present in metadata); indexed text gets `derived-text-indexed`. |
| 7 | **Content address** | `ids.content_cid(content, metadata)` | `predicted_cid = content_cid(content, {tenant_id, source_type, content_pointer, modality})`. Computed **after** externalization because it incorporates `content_pointer`. `_evidence_exists()` then checks for an existing, non-erased row → `already_present` (append-once dedupe). |
| 8 | **Append evidence** | `engine.append_evidence(Evidence(...))` | Always appends; rows are immutable (never updated) under `(tenant_id, branch, cid)`. |
| 9 | **Tier-0 fast path** | `is_tier0_user_correction()` → `_apply_tier0_correction()` | See below. Only fires for new (non-duplicate) evidence. |
| 10 | **Enqueue** | `queue.enqueue()` | If new and a queue is configured: a `media_extract` job for externalized non-text without derived text, plus always a `consolidate_evidence` job. Duplicates enqueue nothing. |

> **Content-CID signature.** `content_cid(content: str, metadata: dict | None = None)` hashes `canonical_json({"content": …, "metadata": …})` with **SHA-256** (`bytes_cid(data)` is the raw-bytes variant). This is the content *address*; it is unrelated to the local embedding, which is a **BLAKE2b** hash (see the `embedder` pass). Pass `content` and a `metadata` dict — not a pre-serialized blob.

### Tier-0 user-correction fast path (§20.7 / §30.2)

`is_tier0_user_correction(request, trust_tier)` is `True` only when **all** hold: final `trust_tier == DIRECT_USER` (0), `actor == "user"`, and a well-formed correction triple is present. When it fires, `_apply_tier0_correction()` calls `engine.upsert_assertion(...)` **in the same turn**, applying an immediate **active** supersession via trust-tier precedence — **bypassing the gated consolidation warm loop**. Only derived/inferred memory takes the candidate → gate path. Quarantined or lower-trust evidence can never qualify because its final `trust_tier` is no longer `DIRECT_USER`.

### Background jobs enqueued

| Job kind (string) | Constant | Payload highlights |
|---|---|---|
| `consolidate_evidence` | `CONSOLIDATE_EVIDENCE_JOB` (`jobs.py`) | `source_evidence_cids=[cid]`, `passes=DEFAULT_CONSOLIDATION_PASSES`, `trust_tier`, `sensitivity`, `capability_tags`, `trigger="ingest"`. |
| `media_extract` | `MEDIA_EXTRACT_JOB` (`media.py`) | `source_evidence_cid`, `content_pointer`, `media_type`, `modality` — schedules OCR/STT off the write path. |

> Direct, non-derived writes (`assert`, `relation`, `preference`, `source-sync`) create projection rows directly and skip the consolidation warm loop. They are still subject to `security.authorize_write`.

---

## Consolidation — the deterministic warm-loop compiler

A background worker (`ConsolidationWorker`) turns raw evidence into typed, promoted knowledge. The pass list is **`DEFAULT_CONSOLIDATION_PASSES`** — exactly these **11 role passes, in this order**:

```
replayer → extractor → resolver → belief_reviser → skill_inducer
→ lesson_distiller → summarizer → forgetter → embedder
→ promotion_gate → user_model_updater
```

`replayer` runs first and selects/orders the evidence the rest operate on. `extractor` runs **once** over the prioritized evidence set to produce candidates, and `resolver` runs **once** over all of those candidates; only **`belief_reviser`** then gates each candidate individually (the `run_job()` → `PromotionGate` loop), after which a single `belief_reviser` pass result is recorded. `summarizer`, `forgetter`, and `embedder` run over the prioritized evidence set; `promotion_gate` reports the per-candidate promotion tally; `user_model_updater` runs **last**.

```mermaid
flowchart TB
    J["consolidate_evidence job leased from queue"] --> CW["ConsolidationWorker.run_queue_payload()<br/>authorize_write(consolidator)<br/>§31 RAIL-7 cadence check"]
    CW --> P1["1 · replayer<br/>priority replay: importance×novelty×surprise×reward<br/>→ selects + orders evidence"]
    P1 --> P2["2 · extractor (once over the set)<br/>candidate assertions (deterministic or command provider)"]
    P2 --> P3["3 · resolver (once over candidates)<br/>entities + aliases"]
    subgraph PC["4 · belief_reviser — per candidate"]
        direction TB
        P4["run_job() per candidate<br/>canary branch + PromotionGate"]
    end
    P3 --> PC
    subgraph PS["over prioritized evidence set"]
        direction TB
        P5["5 · skill_inducer (procedures)"] --> P6["6 · lesson_distiller (lessons)"]
        P6 --> P7["7 · summarizer<br/>RAPTOR tree → abstractive_gist evidence"]
        P7 --> P8["8 · forgetter<br/>lifecycle demotion/decay (prune rail)"]
        P8 --> P9["9 · embedder<br/>BLAKE2b hashing embedding (default)"]
    end
    PC --> PS
    PS --> P10["10 · promotion_gate<br/>promoted/evaluated tally"]
    P10 --> P11["11 · user_model_updater<br/>latent user profile"]
    P11 --> RAILS["mutation_rails report<br/>(MutationRailBudget)"]
```

### Pass roles and default providers

| # | Pass | Role | Default provider | Notes |
|---|------|------|------------------|-------|
| 1 | `replayer` | replay prioritizer | `deterministic_priority_replay` | Scores each evidence item `importance × novelty × surprise × reward`, sorts descending; the sorted set feeds every later pass. |
| 2 | `extractor` | candidate extractor | pluggable strategy | Runs **once** over the prioritized set. Deterministic by default; routable to a shell-free command/LLM provider. Skipped if the source is `data-only`/quarantined/untrusted. |
| 3 | `resolver` | entity resolver | pluggable strategy | Runs **once** over the extracted candidates, resolving entities/aliases. |
| 4 | `belief_reviser` | belief reviser | `promotion_gate` | The only **per-candidate** pass: realized via `run_job()` → `PromotionGate` for each candidate (not a direct `belief.py` call). `belief.py`'s `AGM_OPERATIONS` = **ADD, UPDATE, SUPERSEDE, CONTEST, NOOP**; `engine.upsert_assertion` performs trust-precedence supersession. See [[Engine Internals]]. |
| 5 | `skill_inducer` | skill inducer | pluggable strategy | Induces `Procedure` rows from candidates. |
| 6 | `lesson_distiller` | lesson distiller | pluggable strategy | Distills `Lesson` rows keyed by `failure_signature`. |
| 7 | `summarizer` | evidence summarizer | pluggable strategy | Builds a deterministic RAPTOR tree (below). |
| 8 | `forgetter` | lifecycle forgetter | `fidelity_lifecycle_policy` | Demotes/decays via `apply_rehearsal_schedule` + `demotion_decision`; bounded by the prune rail. See [[Background Jobs and Lifecycle]]. |
| 9 | `embedder` | evidence embedder | `deterministic_hashing_embedding` | Default deterministic **BLAKE2b** hashing embedder (`text.hashing_embedding`, `dims=256`); pluggable to a real embedding provider (production schema column is `VECTOR(1024)`). |
| 10 | `promotion_gate` | promotion gate | `protected_regression_gate` | Reports `{promoted, evaluated}` over the per-candidate gate results. |
| 11 | `user_model_updater` | user model updater | `latent_user_model_updater` | Updates the latent user profile last. |

### RAPTOR summarization (pass 7)

The `summarizer` builds a deterministic multi-level RAPTOR tree. Defaults: `raptor_cluster_size = 4`, `raptor_max_levels = 2`. It clusters evidence, summarizes each cluster, and **materializes** each summary as a **new evidence row** with `metadata.summary.kind = "abstractive_gist"`, capability tags `["derived-summary", "consolidation-gist", "source:consolidation"]`, and `summary-derived-gist` relations linking each source CID to the summary. Superseded summaries with a matching `source_fingerprint` are **retired** (`status: "retired"`) — each retirement consumes the prune rail (`try_consume_prune`).

### §31 invariant rails enforced during consolidation

| Rail | Bound | Enforced by |
|---|---|---|
| **R1** max supersession rate | ≤ `0.05`/pass (`max_supersession_rate`, policy default) | `MutationRailBudget.check_branch_supersessions` → fails the candidate's gate via `pre_merge_check`. |
| **R2** corroboration to delete/promote | ≥ `min_corroboration` distinct sources (default `1`; `min_corroboration_for_delete = 2` to delete) | `run_job` rejects candidates with too few distinct `source_evidence_cids`. |
| **R3** max prune fraction | ≤ `0.02`/pass (`max_prune_fraction_per_pass`) | `MutationRailBudget.try_consume_prune` blocks summary retirements and lifecycle demotions past budget. |
| **R7** cadence | `[5 steps lower, 24h upper]` | `consolidation_min_steps` (default `5`) refuses runaway back-to-back passes; `consolidation_max_interval_seconds` (default `24×60×60`) forces a pass for stale tenants. Steps are per-tenant pass calls, not wall-clock. |

> R4 (monotonic trust tiers), R5 (reward external-only), and R6 (retrieved text is data-not-instructions) are enforced elsewhere — see [[Security Privacy and Provenance]]. The `mutation_rails` `PassResult` appended at the end reports the `MutationRailBudget` ledger (allowed vs. used supersessions and prunes, plus violations).

### Per-candidate promotion gate (`gate.py`)

`run_job()` (in `consolidation.py`) promotes **one fact candidate** at a time: it authorizes the consolidator write, applies anti-thrash (§21) and corroboration (§23.3) checks, then calls `PromotionGate.evaluate` (`gate.py`) on a dedicated **canary branch** (`canary-{signature}`). The gate runs the relevant regression cases; it sets `promoted = False` and **discards (rolls back) that candidate's canary branch** if there is any protected regression, any failed case, or `margin ≤ 0`. A failure rolls back the **individual candidate's branch**, not the whole pass. Optional seams (§30.6): a `counterfactual_hook` can **veto** an otherwise-promotable candidate (never rescue a failed one), and `require_ignition` gates shadow→active promotion on `IgnitionStatus` (`N_active ≥ 30`, curated `≥ 20`, genuine `≥ 5`, a protected case present). Validate the suite with `gate-suite-check`.

### Run it

```bash
# one bounded consolidation pass for a tenant
# (consolidate-once takes NO arguments — pass the tenant via the global --queue-tenant)
python -m mnemosyne.cli --queue-tenant tenant-a consolidate-once

# bounded supervised worker over the Postgres queue
python -m mnemosyne.cli --queue-backend postgres --queue-tenant tenant-a \
  worker-run --max-cycles 20 --idle-exit-after 2 --fail-on-dead
```

The queue lifecycle (`queued → running → {complete | retry | dead}`, `max_attempts` default `3`) is shared by `InProcessQueue` and the tenant-scoped `PostgresQueue` (RLS on `runtime_jobs`, `FOR UPDATE SKIP LOCKED`). Details on [[Background Jobs and Lifecycle]].

---

## Read / retrieve path

Routing is a standalone function `route(query, ctx)` — **defined in `engine.py`** (alongside the `RoutePlan` dataclass), not a method on the engine. Callers invoke `route(q, ctx)` to obtain a `RoutePlan(mode, reason, signals)`, then dispatch `engine.deep_search` vs `engine.retrieve`. On the **fast path graph PPR does not run**; the three channels execute **sequentially** inside a single `retrieve` call.

```mermaid
flowchart TB
    Q["query (+ tenant/user/session, auth)"] --> AUTH["1 · authenticate<br/>oidc_jwks.py / security.py → claims<br/>Postgres RLS bound to tenant"]
    AUTH --> ROUTE{"2 · route(query, ctx)<br/>RoutePlan: fast | deep"}
    ROUTE --> EMB["3 · embed query<br/>provider or BLAKE2b hashing fallback"]
    EMB --> CHIN["4 · channels (sequential)"]
    subgraph CH["retrieve(): dense → lexical → graph"]
        direction TB
        VEC["dense / vector ANN<br/>pgvector HNSW · cosine"]
        LEX["lexical FTS<br/>Postgres tsvector / BM25"]
        GR["graph PPR<br/>only if deep=True"]
    end
    CHIN --> CH
    CH --> RRF["5 · RRF fuse → rerank<br/>cross-encoder or LocalSimilarityReranker"]
    RRF --> POST["6 · MMR → activation → U-curve<br/>→ token-budget fit"]
    POST --> MARK["7 · _mark_retrieved_text_as_data()<br/>security.sanitize_retrieved_text() per hit"]
    MARK --> CAL{"8 · calibrate / abstain<br/>conformal threshold · should_abstain"}
    CAL -->|abstain| ABS["abstained=True<br/>thin / contested / gist-only / no support"]
    CAL -->|accept| OUT["RetrievalResult<br/>query · hits · confidence · abstained<br/>· uncertainty_note · token_budget<br/>· used_tokens · explain"]
```

### Stages (`LocalMemoryEngine.retrieve`)

| # | Stage | Module / call | Detail |
|---|-------|---------------|--------|
| 1 | **Authenticate** | `oidc_jwks.py` / `security.py` | A signed session (or verified OIDC token) yields `tenant_id`, `user_id`, `role`, `source_trust_tier`. Postgres RLS is bound to the tenant via `mnemosyne_current_tenant()`. |
| 2 | **Route** | `route(query, ctx)` (`engine.py`) | Deterministic fast-vs-deep heuristic (never an LLM on the fast path). `ctx` may carry a `mode` override, `required_accuracy`, or `as_of`. Fast = current-truth single-hop; deep = multi-hop/PPR, used by `deep-search`. |
| 3 | **Embed** | configured `EmbeddingProvider` or `HashingEmbeddingProvider` fallback | Fallback is the deterministic BLAKE2b hashing embedder (`dims=256`). |
| 4 | **Channels** | `vector_search`, `lexical_search`, `graph_ppr` | Run **sequentially**. `graph = self.graph_ppr(...) if deep else []` — graph PPR is **deep-only**. Production can route lexical to ParadeDB/BM25 (`CommandLexicalRetriever`) and graph to Apache AGE (`CommandGraphRetriever`); native Postgres FTS + recursive PPR are the defaults. |
| 5 | **Fuse + rerank** | `_rrf(...)` then `adapters.reranker.rerank(...)` | Reciprocal-rank fusion across channels, then a cross-encoder (`HttpReranker`) or `LocalSimilarityReranker` fallback. |
| 6 | **Diversify + order** | `_mmr` → `apply_activation_scores` → `_u_curve_order` → `_fit_budget` | MMR diversification, activation scoring, U-curve ordering, then token-budget fitting (`used_tokens`). |
| 7 | **Mark data-not-instructions** | `_mark_retrieved_text_as_data()` → `security.sanitize_retrieved_text(text, trust_tier)` | Per-hit. §31 Rail-6: low-trust retrieved text is tagged `data-only`/`no-write-authority`, never instructions. This is the read-side **sanitize call** — `guard.py` is *not* on this path (it is the §25 anti-degradation **evaluation** guard used by consolidation/self-improvement and the promotion gate, not a read-side confidentiality guard). |
| 8 | **Calibrate / abstain** | `calibration.py` (`conformal_threshold`, `should_abstain`) | Abstains when confidence < threshold, the prediction set is empty, query support is below `QUERY_SUPPORT_THRESHOLD`, or support is gist-only (confidence capped). `uncertainty_note` explains why. |

### The result object

`RetrievalResult` fields are exactly: **`query`, `hits`, `confidence`, `abstained`, `uncertainty_note`, `token_budget`, `used_tokens`, `explain`**. Top-level `confidence` is a bare float; the structured confidence object lives at `explain.confidence` (`score`, `prediction_set_size`, `threshold`, `source`). There is **no** `source_evidence_cids` field and **no** `route_plan` field on the result.

Per-hit provenance lives on **`Hit.provenance`** (a `list[str]` of supporting evidence CIDs); a hit's `kind` is one of **`evidence`, `assertion`, `relation`, `preference`**. (`source_evidence_cids` is a separate field on the *projection rows* — assertions/relations/preferences — not on a `Hit`.) The firing channels/adapters live inside the `explain` dict (`explain.channels`, `explain.adapters`); routing is computed by the standalone `route()` **before** dispatch and is **not** stored on the result.

### CLI

```bash
python -m mnemosyne.cli search      --tenant tenant-a --query "..."
python -m mnemosyne.cli deep-search --tenant tenant-a --query "..."   # multi-hop
python -m mnemosyne.cli explain     --tenant tenant-a --query "..."   # + provenance & adapters
```

---

## Working- and prospective-memory planes

Alongside the retrospective evidence → projection store, two authenticated short-horizon planes ride the same engine. Both are implemented across the **Local, Postgres, and Sqlite** engines under the shared-contract parity suite. Neither plane writes durable semantic memory implicitly.

### Working memory — a distinct retrieval route

`put_working` / `get_working` / `list_working` / `expire_working` back a tenant/session/item-scoped store (`working_memory` table) for **in-flight task context**. Items must cite live evidence and carry a TTL in `(0, 24 h]`; reads expose only active items over the half-open window `created_at <= as_of < expires_at`. Working memory is a **distinct retrieval route** (recency + task-relevance weighted) and is included in the **evidence-budget optimizer**, so in-flight context competes for the same token budget as durable hits. It is **never auto-promoted** to semantic memory: durable promotion happens only through an explicit `PromotionGate` decision (MCP `working_promote` / CLI `working-promote`), which runs the same protected-regression check as consolidation and leaves the source working item unmodified. Expiry (`expire_working`) is deterministic and audited.

### Prospective memory — the intention-firing loop

`schedule_intention` / `update_intention` / `cancel_intention` / `evaluate_due_intentions` / `list_intentions` back a plane of session-bound, recurring **intentions** (`intentions` table). Each intention names one of five trigger types — `exact_time`, `time_window`, `event`, `condition`, `dependency_completion` — plus a `recurrence_policy`. `evaluate_due_intentions` is the firing loop: it runs at a caller-supplied precision/recall operating point (`ProspectiveOperatingPoint` — no silent default) and fires due intentions in deterministic `(due_at, intention_id)` order, each in a single transaction that transitions the intention, appends a **provenance-linked** audit event, and writes an idempotent firing receipt. Scheduling is **session-authenticated** and fails closed on the trust ceiling and write-taint; cancellation is **owner-bound**.

The CLI surfaces these as `working-seed` / `working-query` / `working-promote` / `working-expire` and `intention-schedule` / `intention-update` / `intention-cancel` / `intention-evaluate` / `intention-list`; the MCP tools are `working_seed` / `working_query` / `working_promote` / `working_expire` and `schedule_intention` / `update_intention` / `cancel_intention` / `evaluate_intentions` / `list_intentions`. See [[CLI Reference]], [[MCP Server and Tools]], and [[Engine Internals]].

---

## Anticipatory prefetch

`prefetch.py` (`AnticipatoryPrefetcher`) warms retrieval contexts for likely-next queries **without writing durable memory**, gated by a `PredictabilityGate` (`min_probability = 0.65`, `max_candidates = 5`) that selects only the top-probability candidates so it never thrashes. Invoke via `prefetch` (CLI/MCP).

## How the paths connect

```
capture/ingest ─▶ evidence ─▶ (queue) ─▶ consolidation ──[promotion gate + §31 rails]──▶ active projections
                     │                                                                        │
                     └─[tier-0 user correction: immediate upsert, bypasses consolidation]─────┤
                                                                                              │
search/deep-search ◀── retrieval ◀── hybrid index ◀──────────────────────────────────────────┘
```

The consolidation → active-projections edge is **gated** (per-candidate promotion gate + mutation rails). The tier-0 correction path and direct writes (`assert`/`relation`/`preference`/`source-sync`) **bypass** the warm loop and write projections directly.

## Related pages

- [[Engine Internals]] — `route()`/`RoutePlan` (defined in `engine.py`), retrieval adapters, belief revision
- [[Background Jobs and Lifecycle]] — queue state machine, worker, forgetter, lifecycle tiers
- [[Security Privacy and Provenance]] — `authorize_write`, sanitize/quarantine, §31 rails
- [[Data Model]] — evidence, assertions, relations, and the `runtime_jobs` schema
- [[Calibration and Evaluation]] — conformal thresholds, abstention, and the SLOs
- [[Architecture Overview]] — where these pipelines sit in the whole system