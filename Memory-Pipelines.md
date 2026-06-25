# Memory Pipelines

Mnemosyne has two hot paths — **write/ingest** and **read/retrieve** — and one background path — **consolidation**. This page traces each end-to-end with the module that owns every stage.

---

## Write / ingest path

```mermaid
flowchart LR
    IN["raw input<br/>text / blob / multimodal"] --> GATE{"gate.py<br/>WRITE gate<br/>role · trust ceiling<br/>capability · taint"}
    GATE -->|reject| X1["dropped"]
    GATE -->|quarantine| QZ["quarantine pool<br/>(hidden from default retrieval)"]
    GATE -->|pass| ING["ingestion.py<br/>IngestionPipeline"]
    ING --> CID["ids.content_cid()<br/>content address"]
    ING --> STORE["storage.py<br/>externalize large payloads"]
    ING --> PROVD["signed-provenance decision"]
    CID --> EV[("evidence row<br/>append-only")]
    EV --> ENQ["queue.py<br/>enqueue consolidate job"]
```

Stages:
1. **Write gate** (`gate.py`) — before anything is stored, the write is authorized: the caller's **role** and **source trust tier** must satisfy the target's ceiling, `capability_tags` must be permitted, and injection/taint is tracked. Verdict is `pass` / `quarantine` / `reject`. Quarantined evidence is stored but hidden from default retrieval.
2. **Ingestion** (`ingestion.py` · `IngestionPipeline`) — handles text, blob, and multimodal inputs. Large payloads are **externalized** to the content store; a `signed_provenance` decision is recorded; async extraction (OCR/STT) is scheduled for media; optional raw-media embedding is computed.
3. **Content addressing** (`ids.py`) — `content_cid(canonical_json(payload))` yields the immutable address.
4. **Storage** (`storage.py`) — content-addressed object store (`put_bytes(cid)` / `read_bytes(cid)`), optionally AES-GCM encrypted with a Vault-wrapped or local key.
5. **Evidence row** — appended (never updated) under `(tenant_id, branch, cid)`.
6. **Enqueue** (`queue.py`) — a `consolidate` job is queued so the heavy compilation happens off the write path.

> Direct, non-derived writes also exist for explicit facts: `assert`, `relation`, `preference`, `source-sync` create projection rows directly (still subject to the write gate).

---

## Consolidation — the 11-pass compiler

A background worker (`consolidation.py` · `ConsolidationWorker`) turns raw evidence into typed, promoted knowledge. It runs through the **promotion gate** and is bounded by a `MutationRailBudget`.

```mermaid
flowchart TB
    J["consolidate job leased from queue"] --> CW["ConsolidationWorker"]
    subgraph PASS["11-pass transformation (rail-bounded)"]
        direction TB
        P1["1 · extract candidate assertions<br/>(deterministic or command/LLM extractor)"] --> P2["2 · resolve entities & aliases"]
        P2 --> P3["3 · belief.py · AGM revision<br/>ADD · UPDATE · SUPERSEDE · CONTEST"]
        P3 --> P4["4 · detect contradictions"]
        P4 --> P5["5 · induce lessons / procedures"]
        P5 --> P6["6 · RAPTOR hierarchical summarize"]
        P6 --> P7["7 · lifecycle demotion / decay"]
        P7 --> P8["8 · encode embeddings (pgvector)"]
        P8 --> P9["9 · update user model"]
        P9 --> P10["10 · projection recompute (affected set)"]
        P10 --> GATE{"11 · PromotionGate<br/>protected regression suite"}
    end
    CW --> PASS
    GATE -->|fail| RB["rollback branch · no promotion"]
    GATE -->|pass| ACT[("active assertions<br/>+ relations + entities<br/>+ summaries")]
    ACT --> AUD[("audit_log")]
```

- **Extraction** can be deterministic (local) or routed to a shell-free **command/LLM provider** (`--candidate-extractor-command`, `--summarizer-command`, `--entity-resolver-command`). Malformed or empty required fields **fail closed** before promotion; providers cannot bypass data-only/quarantine skips or the promotion gate.
- **Belief revision** (`belief.py`) is the truth-maintenance system — see **[[Engine Internals]]**.
- **Promotion gate** (`gate.py`) runs a **protected regression suite** before any candidate becomes `active`; if a protected case regresses, the whole pass is **rolled back** on its branch. Validate the gate with `gate-suite-check`.
- **Cadence rail:** consolidation may not run more often than every 5 steps or less often than every 24h (blueprint §31 Rail 7).

Trigger it manually:
```bash
python -m mnemosyne.cli consolidate-once --tenant tenant-a
# or run a bounded supervised worker:
python -m mnemosyne.cli --queue-backend postgres --queue-tenant tenant-a \
  worker-run --max-cycles 20 --idle-exit-after 2 --fail-on-dead
```

---

## Read / retrieve path

```mermaid
flowchart LR
    Q["query (+ tenant/user/session, auth)"] --> AUTH["oidc_jwks.py / security.py<br/>verify session → claims"]
    AUTH --> ROUTE{"engine.route()<br/>fast | deep"}
    ROUTE --> EMB["embed query<br/>(provider or hashing fallback)"]
    EMB --> HYB
    subgraph HYB["hybrid retrieval (parallel)"]
        direction TB
        LEX["lexical FTS<br/>Postgres tsvector / BM25"]
        VEC["vector ANN<br/>pgvector HNSW · cosine"]
        GRAPH["graph PPR<br/>recursive, multi-hop"]
    end
    HYB --> RR["rerank<br/>cross-encoder or LocalSimilarityReranker"]
    RR --> CAL{"calibration.py<br/>conformal threshold<br/>should_abstain?"}
    CAL -->|abstain| ABS["abstention<br/>(thin / contested evidence)"]
    CAL -->|accept| GUARD["guard.py + security.sanitize<br/>sensitivity ceiling · access_policy<br/>mark untrusted text data-only"]
    GUARD --> OUT["RetrievalResult<br/>hits + source_evidence_cids<br/>+ confidence + route_plan"]
```

Stages:
1. **Authenticate** — a signed session (or verified OIDC token) yields `tenant_id`, `user_id`, `role`, `source_trust_tier`. Postgres RLS is bound to the tenant.
2. **Route** (`engine.route()`) — picks a **fast** path (single-hop) or **deep** path (multi-hop, used by `deep-search`).
3. **Embed** — via the configured embedding provider, or the deterministic local hashing embedder.
4. **Hybrid retrieval** — lexical FTS, vector ANN (pgvector/HNSW), and graph PPR run together; production deployments can route lexical to **ParadeDB/BM25** and graph to **Apache AGE** via command adapters while keeping native Postgres FTS/PPR as default.
5. **Rerank** — a cross-encoder (HTTP) or the local cosine reranker reorders candidates.
6. **Calibrate / abstain** (`calibration.py`) — conformal prediction decides whether confidence clears the tenant/type threshold; thin or contested support → **abstain** instead of answering.
7. **Read guard** (`guard.py`, `security.sanitize_retrieved_text`) — a single **fail-closed chokepoint** enforces the sensitivity ceiling and `access_policy`, redacts where needed, and marks retrieved low-trust text as **data, never instructions** (prompt-injection defense, §31 Rail 6).
8. **Result** — every hit carries its `source_evidence_cids`, the firing adapters, and a calibrated confidence.

CLI:
```bash
python -m mnemosyne.cli search      --tenant tenant-a --query "..."
python -m mnemosyne.cli deep-search --tenant tenant-a --query "..."   # multi-hop
python -m mnemosyne.cli explain     --tenant tenant-a --query "..."   # + provenance & adapters
```

---

## Anticipatory prefetch

`prefetch.py` (`AnticipatoryPrefetcher`) warms the cache for likely-next queries, gated by a predictability threshold so it never thrashes. Invoke via `prefetch` (CLI/MCP).

## How the paths connect

```
capture/ingest ─▶ evidence ─▶ (queue) ─▶ consolidation ─▶ active projections
                                                              │
search/deep-search ◀── retrieval ◀── hybrid index ◀──────────┘
```

See **[[Engine Internals]]** for the retrieval adapters and belief revision, and **[[Background Jobs and Lifecycle]]** for the queue, worker, and forgetting that keep projections fresh and bounded.
