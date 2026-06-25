# Architecture Overview

Mnemosyne is a single Python process that compiles a stream of interactions into a durable, auditable memory. This page gives the bird's-eye view; the linked pages drill into each subsystem.

## System context — who talks to what

```mermaid
flowchart TB
    AGENT["AI Agent / LLM"] -->|MCP tools| MCP["mneme-mcp · 48 tools<br/>stdio / HTTP / SSE"]
    HUMAN["Operator / Developer"] -->|shell| CLI["mneme · 91 subcommands"]
    CLI --> ENGINE["Memory Engine<br/>MemoryEngine protocol<br/>Local ⟷ Postgres"]
    MCP --> ENGINE
    ENGINE --> WORK["Background Workers<br/>consolidation · lifecycle<br/>calibration · eval"]
    ENGINE --> PG[("PostgreSQL 16<br/>pgvector · HNSW · RLS")]
    ENGINE --> EMB["Embedding + Reranker<br/>service (:8000)"]
    ENGINE -. verify JWT .-> KC["Keycloak (:8089)<br/>OIDC / JWKS"]
    ENGINE -. wrap / erase keys .-> VAULT["Vault (:8200)<br/>transit KMS"]
    ENGINE -. verify media .-> C2PA["c2patool<br/>provenance"]
```

Every external service is **optional** and has a deterministic local fallback. With nothing but Python installed, the whole diagram collapses to `CLI/MCP → Engine (local)` and still works end-to-end.

## Layered component map

```mermaid
flowchart TB
    subgraph IF["① Interface"]
        cli["cli.py · mneme CLI"]
        mcps["mcp_server.py · transports"]
        mcpt["mcp_tools.py · 48-tool facade"]
    end
    subgraph CORE["② Engine core"]
        eng["engine.py · MemoryEngine + LocalMemoryEngine"]
        pg["postgres_engine.py · PostgresEngine"]
        models["models.py · Evidence/Assertion/Relation/Hit"]
        ids["ids.py · content_cid()"]
        text["text.py · lexical + hashing embedding"]
    end
    subgraph PIPE["③ Pipelines"]
        ing["ingestion.py"]
        ret["retrieval.py"]
        con["consolidation.py · 11-pass"]
        bel["belief.py · AGM revision"]
        gr["graph.py · PPR"]
        pf["prefetch.py"]
        par["parametric.py"]
    end
    subgraph BG["④ Background · Learning"]
        jobs["jobs.py"]
        q["queue.py"]
        lc["lifecycle.py · forgetting"]
        learn["learning.py"]
        opt["self_optimization.py"]
        um["user_model.py"]
    end
    subgraph EVAL["⑤ Eval · Calibration"]
        cal["calibration.py · conformal"]
        ev["eval.py"]
        bench["benchmarks.py"]
        obs["observability.py"]
    end
    subgraph SEC["⑥ Security · Provenance"]
        sec["security.py"]
        gate["gate.py · write gate"]
        guard["guard.py · read guard"]
        pol["policy.py"]
        priv["privacy.py · erasure"]
        red["evidence_redaction.py"]
        prov["provenance.py"]
        st["source_truth.py"]
        oidc["oidc_jwks.py"]
    end
    subgraph STORE["⑦ Storage · State · Providers"]
        sto["storage.py"]
        rs["runtime_state.py"]
        prs["postgres_runtime_state.py"]
        med["media.py"]
        prov2["providers/__init__.py"]
    end
    IF --> CORE --> PIPE --> BG
    CORE --> SEC
    PIPE --> EVAL
    CORE --> STORE
    eng -. swappable .- pg
    ret --> prov2
```

## The seven subsystems

| # | Subsystem | Modules | Read more |
|---|---|---|---|
| ① | **Interface** | `cli.py`, `mcp_server.py`, `mcp_tools.py` | [[CLI Reference]], [[MCP Server and Tools]] |
| ② | **Engine core** | `engine.py`, `postgres_engine.py`, `models.py`, `ids.py`, `text.py` | [[Engine Internals]] |
| ③ | **Memory pipelines** | `ingestion.py`, `retrieval.py`, `consolidation.py`, `belief.py`, `graph.py`, `prefetch.py`, `parametric.py` | [[Memory Pipelines]] |
| ④ | **Background & learning** | `jobs.py`, `queue.py`, `lifecycle.py`, `learning.py`, `self_optimization.py`, `user_model.py` | [[Background Jobs and Lifecycle]] |
| ⑤ | **Eval & calibration** | `calibration.py`, `eval.py`, `benchmarks.py`, `observability.py` | [[Calibration and Evaluation]] |
| ⑥ | **Security & provenance** | `security.py`, `gate.py`, `guard.py`, `policy.py`, `privacy.py`, `evidence_redaction.py`, `provenance.py`, `source_truth.py`, `oidc_jwks.py` | [[Security Privacy and Provenance]] |
| ⑦ | **Storage, state & providers** | `storage.py`, `runtime_state.py`, `postgres_runtime_state.py`, `media.py`, `providers/__init__.py` | [[Engine Internals]], [[Deployment and Infrastructure]] |

## Key architectural decisions

- **Derive everything from evidence.** The `evidence` table is an append-only, content-addressed ledger. All knowledge (`assertions`, `relations`, `entities`, …) is a *rebuildable projection* over evidence, and every projection cites its `source_evidence_cids`. You can throw away projections and recompute them; you never throw away evidence (you crypto-shred it). See **[[Data Model]]**.
- **Two interchangeable backends, one contract.** `MemoryEngine` is a Python `Protocol`. `LocalMemoryEngine` (in-memory, O(n) scans, dev/test) and `PostgresEngine` (ACID, RLS, FTS, pgvector, recursive PPR) implement the same contract; parity tests (`tests/test_parity_*.py`) prove they behave identically. See **[[Engine Internals]]**.
- **Local-first, provider-pluggable.** Embedding, reranking, lexical, graph, KMS, and C2PA are swappable adapters resolved from env/flags, each with a zero-dependency local fallback (e.g. a deterministic SHA-256 hashing embedder). The engine runs fully offline by default. See **[[Configuration]]**.
- **Calibrated, not confident.** Retrieval ends in a conformal-prediction gate that makes the engine **abstain** when evidence is thin or contested — measured by **ECE ≤ 0.05** (proven 0.0063). See **[[Calibration and Evaluation]]**.
- **Invariant rails.** A set of hard, machine-checked invariants (blueprint §31) bound how aggressively memory may be mutated, deleted, or trusted (e.g. ≥2 corroborations to delete, ≤2 % prune per pass, monotonic trust tiers, reward only from external signals). See **[[Calibration and Evaluation]]**.
- **Minimal dependencies, deliberately.** No SQLAlchemy (raw `psycopg3` + hand-written SQL), no Pydantic (stdlib dataclasses), no LangChain, no Torch in core (the embedding service is a separate optional process). See **[[Development Guide]]**.

## Two pipelines in one breath

- **Write:** `gate → ingestion → content-address + store → evidence (append-only) → enqueue → 11-pass consolidation (extract → resolve entities → AGM belief revision → induce lessons → summarize → demote → embed → promotion gate) → active projections`.
- **Read:** `query → verify identity → route → embed → {lexical FTS ∥ vector ANN ∥ graph PPR} → rerank → calibrate (abstain?) → read guard (sensitivity + access policy + sanitize) → result with provenance`.

Full diagrams: **[[Memory Pipelines]]**.

## Deployment shape

```mermaid
flowchart LR
    APP["mneme / mneme-mcp"] --> PG[("postgres :54329")]
    APP --> EMB["embedding svc :8000"]
    APP -. OIDC .-> KC["keycloak :8089"]
    APP -. KMS .-> VA["vault :8200"]
    APP -. verify .-> C2["c2patool"]
```

`docker-compose.yml` brings up Postgres; `infra/docker-compose.providers.yml` brings up Keycloak + Vault + the C2PA builder. See **[[Deployment and Infrastructure]]**.
