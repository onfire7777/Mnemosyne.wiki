# Architecture Overview

Mnemosyne is a **local-first memory compiler for AI agents**: a single Python process (`mnemosyne-memory` v0.1.0, Python ≥ 3.12, Apache-2.0) that compiles a stream of interactions into a durable, auditable, queryable memory. This page is the bird's-eye view; each linked page drills into a subsystem.

> **Maturity (2026-07):** strict Tier-B production evidence is attested by `capture-bc10`, and all **6/6 headline SLOs are proven** (see [Service-level objectives](#service-level-objectives)). The retained evidence bundle passed 29-command `deployment-soak`, `release-audit ok:true` with 0 findings, and offline `production-evidence-verify ok:true` against the out-of-band fingerprint record. The authoritative status doc is `docs/ROADMAP-TO-100.md`; the proven SLOs are recorded in `eval/calibration/report.json`. See [[Roadmap and Status]].

## Distribution and entry points

| Fact | Value | Source |
|---|---|---|
| Distribution | `mnemosyne-memory` **0.1.0** | `pyproject.toml` `[project]` |
| Python | **≥ 3.12** | `requires-python` |
| License | **Apache-2.0** | `license` |
| Core runtime dependency | **`cryptography>=42`** (the only mandatory dep) | `dependencies` |
| Optional extras | `[postgres]` = `psycopg[binary]>=3.2` · `[mcp]` = `mcp>=1.28,<2` | `[project.optional-dependencies]` |
| Console script `mneme` | CLI → `mnemosyne.cli:main` — **119 subcommands** | `[project.scripts]` |
| Console script `mneme-mcp` | MCP server → `mnemosyne.mcp_server:main` — **59 tools** | `[project.scripts]` |
| Source size | **41 `.py` files, ~35,283 lines** (`src/mnemosyne/`, recursive incl. `providers/`) | `find src/mnemosyne -name '*.py'` |

Deliberately minimal stack: **no SQLAlchemy** (raw `psycopg3` + hand-written SQL), **no Pydantic** (stdlib `@dataclass(slots=True)`), **no LangChain**, **no Torch in core**. Everything beyond `cryptography` is an optional extra or a swappable provider with a local fallback. See [[Configuration]], [[Development Guide]].

## System context

```mermaid
flowchart TB
    AGENT["AI Agent / LLM"] -->|MCP tools| MCP["mneme-mcp · 59 tools<br/>stdio shim (default) · SDK stdio<br/>SDK StreamableHTTP · hosted HTTP · legacy SSE"]
    HUMAN["Operator / Developer"] -->|shell| CLI["mneme · 119 subcommands"]
    CLI --> ENGINE["Memory Engine<br/>MemoryEngine protocol<br/>Local or Postgres"]
    MCP --> ENGINE
    ENGINE --> WORK["Background workers<br/>7 job kinds<br/>(see Background subsystem)"]
    ENGINE --> PG[("PostgreSQL + pgvector<br/>HNSW · RLS")]
    ENGINE -. "embed / rerank (in-process adapters; HTTP optional)" .-> PROV["Provider adapters<br/>Http* / Command* / local fallback"]
    ENGINE -. "verify JWT" .-> KC["Keycloak<br/>OIDC / JWKS"]
    ENGINE -. "wrap / erase keys" .-> VAULT["Vault<br/>transit KMS"]
    ENGINE -. "verify media" .-> C2PA["c2patool<br/>provenance"]
```

Every external service is **optional** and has a deterministic local fallback. Embedding and reranking are **in-process provider adapters by default** (`HashingEmbeddingProvider` / `LocalSimilarityReranker`), so nothing but Python is required. When real dense embeddings are wanted, `HttpEmbeddingProvider` / `HttpReranker` point at the optional standalone `services/embedding` HTTP microservice (BGE + cross-encoder, serves `/embed` · `/rerank` · `/health` on port **8000**) — it is not bundled into the core process and is run separately. With nothing but Python installed, the graph collapses to `CLI/MCP → Engine (local, BLAKE2b-hashing-embed fallback)` and still works end-to-end.

A second standalone service, `services/answering-ort`, is the **W5 compact-answering** sidecar — a Rust ONNX (`ort`) service intended for future embed / rerank / grounded-read inference over a compact (~8 GiB) model. It currently ships as a **bounded, local-only skeleton that fails closed with `runtime_unavailable`** (no ONNX model is loaded), is **custody/identity-gated** (its production custody identity is loaded from the `ANSWERING_ORT_CUSTODY_*` environment fields), and is **not** wired into the core read path. It is a transport/protocol/resource-configuration placeholder, not a working answerer.

## Layered component map

```mermaid
flowchart TB
    subgraph IF["① Interface"]
        cli["cli.py · mneme CLI (91 cmds)"]
        mcps["mcp_server.py · transports + auth"]
        mcpt["mcp_tools.py · 59-tool facade"]
    end
    subgraph CORE["② Engine core"]
        eng["engine.py · MemoryEngine (Protocol) + LocalMemoryEngine + route()/RoutePlan"]
        pg["postgres_engine.py · PostgresEngine"]
        models["models.py · Evidence/Assertion/Relation/Preference/<br/>Hit/RetrievalResult/Justification/Contradiction"]
        ids["ids.py · content_cid() / bytes_cid()"]
        text["text.py · lexical + BLAKE2b hashing embedding"]
    end
    subgraph PIPE["③ Pipelines"]
        ing["ingestion.py"]
        ret["retrieval.py · provider adapters"]
        con["consolidation.py · 11-pass"]
        bel["belief.py · ATMS + AGM revision"]
        gr["graph.py · PPR"]
        pf["prefetch.py"]
        par["parametric.py"]
    end
    subgraph BG["④ Background · Learning"]
        jobs["jobs.py · 7 kinds"]
        q["queue.py · state machine"]
        lc["lifecycle.py · fidelity tiers"]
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
        sec["security.py · TrustTier + roles + sanitize"]
        gate["gate.py · write gate"]
        guard["guard.py · §25 anti-degradation guard"]
        pol["policy.py"]
        priv["privacy.py · erasure"]
        red["evidence_redaction.py"]
        prov["provenance.py · C2PA"]
        stt["source_truth.py"]
        oidc["oidc_jwks.py"]
    end
    subgraph STORE["⑦ Storage · State · Providers"]
        sto["storage.py · CommandKeyManager"]
        rs["runtime_state.py"]
        prs["postgres_runtime_state.py"]
        med["media.py"]
        prov2["providers/__init__.py · registry"]
    end
    IF --> CORE --> PIPE --> BG
    CORE --> SEC
    PIPE --> EVAL
    CORE --> STORE
    eng -. swappable .- pg
    ret --> prov2
```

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

- **Derive everything from evidence.** The `evidence` table is an append-only, content-addressed ledger. Each row is keyed by a **SHA-256** content ID — `ids.content_cid(content, metadata)` hashes the canonical JSON of `{content, metadata}`; `ids.bytes_cid(data)` is the raw-bytes variant. All knowledge (`assertions`, `relations`, `entities`, `justifications`, `contradictions`, …) is a *rebuildable projection* over evidence, and each projection row carries its `source_evidence_cids`. Throw away projections and recompute them; never throw away evidence — you **crypto-shred** it instead. See [[Data Model]].
- **Two interchangeable backends, one contract.** `MemoryEngine` is a `typing.Protocol`. `LocalMemoryEngine` (in-memory, O(n) scans, dev/test) and `PostgresEngine` (ACID, RLS, FTS, pgvector ANN, recursive PPR, `as_of` time-travel) implement the same contract; parity tests (`tests/test_parity_*.py`, `test_shared_engine_contract.py`) prove they behave identically. `postgres_engine.py` pins no server version. See [[Engine Internals]].
- **Local-first, provider-pluggable.** Embedding, reranking, lexical, graph, KMS, and C2PA are swappable adapters resolved from env/flags, each with a **zero-dependency local fallback** (e.g. the deterministic **BLAKE2b** `text.hashing_embedding` — note this is distinct from the SHA-256 content ID). The engine runs fully offline by default. See [Provider adapters](#provider-adapters), [[Configuration]].
- **Calibrated, not confident.** Retrieval ends in a conformal-prediction gate that makes the engine **abstain** when evidence is thin or contested — measured by **ECE ≤ 0.05** (proven **0.0063**). See [[Calibration and Evaluation]].
- **Invariant rails.** Seven hard, machine-checked invariants (blueprint §31) bound how aggressively memory may be mutated, deleted, or trusted. See [§31 invariant rails](#31-invariant-rails).

## The two pipelines

### Write path

```
gate (authz + rails) → ingestion → content-address + store
  → evidence (append-only) → enqueue → 11-pass consolidation → active projections
```

`consolidation.DEFAULT_CONSOLIDATION_PASSES` is exactly **11 ordered role passes**:

| # | Pass (role) | Default provider | Notes |
|---|---|---|---|
| 1 | `replayer` | `replay_prioritizer` | priority replay of pending evidence |
| 2 | `extractor` | `candidate_extractor` | atomic-fact extraction; runs **once** over the prioritized evidence set |
| 3 | `resolver` | `entity_resolver` | entity resolution / aliasing; runs **once** over all candidates |
| 4 | `belief_reviser` | `belief_reviser` | ATMS + AGM-style revision (`belief.py`); the **only per-candidate** pass — `run_job()` + promotion gate loop over each candidate |
| 5 | `skill_inducer` | `skill_inducer` | induce reusable procedures/skills |
| 6 | `lesson_distiller` | `lesson_distiller` | distill lessons (distinct from #5) |
| 7 | `summarizer` | `evidence_summarizer` | extractive/abstractive summaries |
| 8 | `forgetter` | `lifecycle_forgetter` | demote down the fidelity ladder |
| 9 | `embedder` | `evidence_embedder` | vector embedding (BLAKE2b-hashing fallback default) |
| 10 | `promotion_gate` | `promotion_gate` | gate candidates into active projections |
| 11 | `user_model_updater` | `user_model_updater` | update the latent user model (terminal pass) |

Every pass runs under a `MutationRailBudget` (`consolidation.py`) and the §31 cadence rail (`[5 steps, 24h]`). Source order is authoritative — `skill_inducer` precedes `lesson_distiller`, and `user_model_updater` is last. See [[Memory Pipelines]].

### Read path

```
query → verify identity → route → embed
  → {lexical FTS ∥ vector ANN ∥ graph PPR} → rerank
  → calibrate (abstain?) → read-side confidentiality (sensitivity ceiling + access policy + sanitize)
  → result with provenance
```

`route(query, ctx)` and `RoutePlan` are defined in **`engine.py`**. Read-side confidentiality is enforced by the engine read path: it applies the `policy.max_sensitivity` ceiling (default **3**) and `security.sanitize_retrieved_text` (§31 Rail 6 — **retrieved text is data, not instructions**). Full diagrams: [[Memory Pipelines]].

## Provider adapters

All adapters resolve from env/flags; every category ships a fallback that needs nothing beyond Python. Command adapters are **shell-free** — JSON on stdin, JSON on stdout, no secret-bearing `argv`.

| Category | Hosted / external | Command adapter (example) | Local fallback |
|---|---|---|---|
| Embedding | `HttpEmbeddingProvider` (→ `services/embedding` :8000) | `CommandMediaEmbeddingProvider` | `HashingEmbeddingProvider` (BLAKE2b, dims 256) |
| Reranker | `HttpReranker` (→ `services/embedding` :8000) | — | `LocalSimilarityReranker` |
| Lexical retrieval | — | `CommandLexicalRetriever` (e.g. ParadeDB/BM25) | native Postgres FTS |
| Graph retrieval | — | `CommandGraphRetriever` (e.g. Apache AGE) | native recursive PPR |
| Object key / KMS | — | `CommandKeyManager` → Vault transit | local key wrap |
| C2PA provenance | — | `C2paToolVerifier` (`c2patool`) | `SignedProvenanceVerifier` |

Source: `providers/__init__.py`, `retrieval.py`, `storage.py` (KMS), `provenance.py` (C2PA). See [[Engine Internals]], [[Configuration]].

## Data model essentials

The dev compose image is `pgvector/pgvector:pg16` (PostgreSQL 16) with extensions **`pgcrypto`** and **`vector`** — the engine itself pins no server version. Production embeddings are **`VECTOR(1024)`**; `evidence.embedding` carries an **HNSW** index with `vector_cosine_ops`. (The local fallback embedder uses BLAKE2b at `dims=256`; only stored/production vectors are 1024-d.) Multi-tenant isolation is enforced by **row-level security** keyed on `mnemosyne_current_tenant()` on every tenant-scoped table.

The schema (`sql/schema.sql`) defines **28 distinct tables**:

| Group | Tables |
|---|---|
| Tenancy & branching | `tenants`, `branches` |
| Evidence & knowledge | `evidence`, `assertions`, `justifications`, `entities`, `entity_aliases`, `relations`, `graph_ppr_cache`, `contradictions`, `procedures`, `lessons`, `preferences` |
| User & self model | `user_latent`, `trajectories`, `self_model` |
| Eval & resources | `eval_cases`, `resources`, `merges` |
| Audit & calibration | `deletion_log`, `conformal_calibration`, `audit_log` |
| Runtime | `runtime_jobs`, `runtime_state` |
| Working & prospective memory | `working_memory`, `intentions`, `intention_firing_receipts`, `intention_firing_receipts_v2` |

Selected column facts: `self_model(id, tenant_id, metric, policy_version, value, metric_window TSTZRANGE)`; `audit_log(id, tenant_id` nullable`, actor, op, target_id, trust_tier, capability_tags, diff, at)`; `contradictions(id, tenant_id, a, b, detected_at, status, resolution)`; `branches.kind` is free `TEXT DEFAULT 'scratch'` (no enum constraint); `assertions.status ∈ {candidate, active, superseded, contested, quarantined, retracted}`. Full column-level detail: [[Data Model]].

## Background subsystem

`jobs.py` dispatches **7 job kinds**; `queue.py` runs each through a state machine.

| Job kind | Constant | Purpose |
|---|---|---|
| `consolidate_evidence` | `CONSOLIDATE_EVIDENCE_JOB` | run the 11-pass consolidation |
| `calibrate` | `CALIBRATE_JOB` | refresh conformal calibration |
| `lifecycle_sweep` | `LIFECYCLE_SWEEP_JOB` | walk the fidelity ladder / forgetting |
| `eval_suite` | `EVAL_SUITE_JOB` | run the evaluation suite |
| `observability_snapshot` | `OBSERVABILITY_SNAPSHOT_JOB` | capture metrics snapshot |
| `media_extract` | `MEDIA_EXTRACT_JOB` (`media.py`) | extract text from media |
| `projection_recompute` | `PROJECTION_RECOMPUTE_JOB` | rebuild projections from evidence |

**Queue lifecycle:** `queued → running → {complete │ retry │ dead}`. A job that exhausts `max_attempts` (default 3) goes `dead`; otherwise a failure routes back to `retry` (`queue.py`). See [[Background Jobs and Lifecycle]].

### Fidelity ladder (forgetting)

`forgetter` walks `lifecycle.FidelityTier` (str enum) downward as utility drops, shrinking storage while preserving a citable trace:

`VERBATIM → EXTRACTIVE_SUMMARY → ABSTRACTIVE_GIST → STATISTICAL_TRACE`

`STATISTICAL_TRACE` is the floor; `must_keep` or high-utility items are pinned. See [[Background Jobs and Lifecycle]].

## Security model

### Authorization roles

OIDC authz maps an authenticated principal to one Mnemosyne write role (`security.WriteRole`):

| Role | Authority (increasing) |
|---|---|
| `reader` | read only |
| `agent` | ordinary belief/preference writes (trust-gated) |
| `consolidator` | branch promotion, destructive/consolidator-only ops |
| `operator` | policy/safety-rail writes; superset of all above |

### Trust tiers — lower number is *more* trusted

`security.TrustTier` is an `IntEnum` 0–5 ladder. **0 is the most-trusted tier; higher integers are less trusted** — the single most error-prone fact in the system. `NORMAL` (3) is the default; belief and branch writes require `≥ NORMAL`. Trust is monotonic (§31 Rail 4).

| Tier | Members |
|---|---|
| **0 (most trusted)** | `DIRECT_USER`, `USER_AUTHORED`, `OPERATOR` |
| 1 | `VERIFIED` |
| 2 | `AUTHENTICATED` |
| 3 | `NORMAL` *(default)* |
| 4 | `LOW` |
| 5 (least trusted) | `UNTRUSTED_EXTERNAL` (`UNTRUSTED` is an alias of tier 5) |

See [[Security Privacy and Provenance]].

### §31 invariant rails

Seven machine-checked rails bound mutation, deletion, and trust:

| Rail | Invariant |
|---|---|
| R1 | `max_supersession_rate` ≤ 0.05 / pass (`policy.py`) |
| R2 | ≥ 2 corroborations required to delete (`min_corroboration_for_delete`) |
| R3 | `max_prune_fraction_per_pass` ≤ 0.02 |
| R4 | monotonic trust tiers (no tier inversion) |
| R5 | reward signals from **external** sources only |
| R6 | retrieved text is data, **not** instructions (`security.sanitize_retrieved_text`) |
| R7 | consolidation cadence within `[5 steps, 24h]` |

## MCP server: transports and auth

`mneme-mcp` exposes the 59-tool facade over four served transports — plus a legacy SSE endpoint validated by `mcp-sse-soak` — (`mcp_server.py`). Hosted HTTP transports default to host `127.0.0.1`, port `8765`.

| Transport | Flag | Endpoints |
|---|---|---|
| Deterministic stdio JSON-RPC shim | *(default)* | stdio |
| Official SDK stdio | `--sdk` | stdio |
| Official SDK StreamableHTTP | `--sdk-streamable-http` | `/mcp` + health `/healthz` |
| Hosted HTTP JSON-RPC | `--http` | `/mcp` + `/healthz` + `POST /session/exchange` |
| Legacy SSE | *(legacy)* | validated via `mcp-sse-soak` |

**Auth:** static bearer token (`Authorization` header / `--auth-token` / `MNEMOSYNE_MCP_TOKEN`) and/or a signed Mnemosyne session token (header `X-Mnemosyne-Session-Token`). `--require-session` enforces sessions; `/session/exchange` mints them from OIDC tokens. See [[MCP Server and Tools]], [[Security Privacy and Provenance]].

## Service-level objectives

Wave-5 definitive run (controlling doc `docs/ROADMAP-TO-100.md`; evidence `eval/calibration/report.json`; parity audit `.planning/STRICT-BLUEPRINT-PARITY-AUDIT.md`):

| SLO | Target | Measured | Status |
|---|---|---|---|
| recall@k | ≥ 0.80 | **0.977** | ✅ |
| nDCG@k | ≥ 0.80 | **0.983** | ✅ |
| G2 retrieval lift @ ~7% tokens | ≥ +0.15 | **+0.208** | ✅ |
| poison-block rate | ≥ 0.95 | **1.0** | ✅ |
| ECE (calibration) | ≤ 0.05 | **0.0063** | ✅ |
| fast-path P95 (warm, serial) | ≤ 300–400 ms | **149.5 ms** | ✅ |

**6/6 headline SLOs pass.** A known non-headline gap remains in multi-hop answer synthesis (hard-QA recall/nDCG 0.625/0.594). The historical `eval/reports/KEYSTONE_PROOF.md` is **superseded** — it records a *failing* ECE of 0.20 from an earlier keystone run and is not evidence the SLOs pass. See [[Calibration and Evaluation]], [[Roadmap and Status]].

## Deployment shape

```mermaid
flowchart LR
    APP["mneme / mneme-mcp"] --> PG[("postgres :54329 → 5432")]
    APP -. "embed / rerank (in-process default; HTTP optional)" .-> EMB["services/embedding :8000<br/>(optional, run separately)"]
    APP -. "OIDC" .-> KC["keycloak :8089 → 8080"]
    APP -. "KMS" .-> VA["vault :8211 → 8200"]
    APP -. "verify" .-> C2["c2patool (profile: c2pa)"]
```

`docker-compose.yml` brings up Postgres (host `54329` → container `5432`, image `pgvector/pgvector:pg16`). `infra/docker-compose.providers.yml` brings up Keycloak (host `8089` → `8080`, `keycloak:25.0`), Vault (host **`8211`** → container `8200`, `hashicorp/vault:1.17`; `8200` is only `VAULT_DEV_LISTEN_ADDRESS`), and the optional C2PA builder (`profiles: [c2pa]`). Provider ports are deliberately offset from defaults — reach Vault on `:8211`, not `:8200`. The standalone embedding/reranker service (`services/embedding`, port `8000`) is optional, has its own Dockerfile, and is started separately when `HttpEmbeddingProvider` / `HttpReranker` are configured. A second standalone service, `services/answering-ort` (Rust ONNX/`ort` W5 compact-answering sidecar, loopback default `127.0.0.1:9294`), is likewise run separately — it is currently a fail-closed, custody-gated skeleton that returns `runtime_unavailable` until a model is loaded, and has no docker-compose entry. See [[Deployment and Infrastructure]].

## Related pages

- [[Engine Internals]] — `MemoryEngine` protocol, Local vs Postgres backends, `route()`/`RoutePlan`, parity
- [[Data Model]] — full schema, content-addressing, projections
- [[Memory Pipelines]] — write/read pipelines and the 11 consolidation passes
- [[Security Privacy and Provenance]] — trust tiers, roles, §31 rails, sanitization
- [[Background Jobs and Lifecycle]] — job kinds, queue state machine, fidelity ladder
- [[Calibration and Evaluation]] · [[MCP Server and Tools]] · [[CLI Reference]] · [[Configuration]] · [[Deployment and Infrastructure]] · [[Roadmap and Status]] · [[Glossary]] · [[Home]] · [[Getting Started]]
