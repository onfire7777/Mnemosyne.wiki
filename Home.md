# Mnemosyne Wiki

**Mnemosyne** is a **local-first memory compiler for AI agents**. It turns a stream of raw interactions into a durable, auditable, queryable memory: a **content-addressed evidence ledger** plus **rebuildable typed projections**, with **bitemporal validity**, **branchable memory**, **hybrid retrieval** (vector + lexical + graph), **provenance and signing**, **calibrated confidence + abstention**, **capability-mediated writes**, **working- and prospective-memory planes**, **signed deletion manifests**, **fidelity-tiered forgetting**, and **shadow-mode self-optimization**.

> **Local-first** means the engine runs entirely in-process with effectively **zero heavy dependencies** — the only hard runtime dependency is `cryptography` (`>=42`). PostgreSQL, an embedding/reranker service, a lexical/graph backend, an OIDC IdP (e.g. Keycloak), a KMS (e.g. Vault), and C2PA verification are *optional real-provider upgrades*. Every one of them is a **shell-free command or HTTP adapter** with a **deterministic local fallback**, so nothing external is required to get started — and adapters never accept secrets on `argv` (JSON in on stdin, JSON out on stdout).

## At a glance

| | |
|---|---|
| **Package** | `mnemosyne-memory` v0.1.0 |
| **Language / license** | Python ≥ 3.12 · Apache-2.0 |
| **Entry points** | `mneme` — CLI (console script `mnemosyne.cli:main`) · `mneme-mcp` — MCP server (`mnemosyne.mcp_server:main`) |
| **Backends** | In-memory (`local`) ⟷ PostgreSQL + pgvector (`postgres`; dev compose image `pgvector/pgvector:pg16`) |
| **Install model** | `pip install -e .` (core) · `.[postgres]` adds `psycopg[binary]>=3.2` · `.[mcp]` adds `mcp>=1.28,<2` |
| **Source size** | ~35,283 lines across 41 `.py` files in `src/mnemosyne/` (recursive: 39 substantive modules + 2 package `__init__.py`, including the `providers/` subpackage) |
| **Status** | `main` · **6 / 6 headline SLOs proven** · **Tier-B production evidence attested** |

> **Why the extras matter:** `pip install -e .` alone gives you the in-memory engine and CLI. The `mneme-mcp` server runs its default stdio shim and `--http` hosted JSON-RPC transport from core; only the **official-SDK transports (`--sdk`, `--sdk-streamable-http`) require the `[mcp]` extra**, and the **PostgreSQL backend requires the `[postgres]` extra**. Install `.[postgres,mcp]` for the full surface.

### Counts at a glance — and how they are derived

These numbers are grep-derived from source at `main` and drift with the code; each is reproducible:

| Fact | Value | How it is computed |
|---|---|---|
| CLI subcommands | **119** | `grep -oE 'add_parser\("[^"]+"' src/mnemosyne/cli.py \| wc -l` |
| MCP tools | **59** | `grep -c '"name":' src/mnemosyne/mcp_tools.py` |
| Schema tables | **28** distinct | `grep -ioE 'create table if not exists [a-z_]+' sql/schema.sql` → 28 unique names (29 statements; `graph_ppr_cache` is declared twice) |
| Consolidation passes | **11** | `DEFAULT_CONSOLIDATION_PASSES` in `consolidation.py` |
| Background job kinds | **7** | dispatcher map in `jobs.py` |
| Headline SLOs | **6 / 6 pass** | `docs/ROADMAP-TO-100.md`, `eval/calibration/runner.py` |

---

## Start here

- 🚀 **[[Getting Started]]** — install, run your first capture + search, then go Postgres-backed.
- 🏛️ **[[Architecture Overview]]** — the system at a glance, with diagrams.
- 🧠 **[[Glossary]]** — every term (evidence, assertion, CID, AGM/ATMS, PPR, ECE, conformal, fidelity tiers…) defined.

## Understand the design

| Page | What it covers |
|---|---|
| **[[Architecture Overview]]** | System context, layered component map, the engine ⟷ adapter ⟷ provider model, with diagrams |
| **[[Data Model]]** | The canonical PostgreSQL schema — **28 tables**, ER diagram, RLS, bitemporal validity, pgvector, working/prospective-memory planes |
| **[[Memory Pipelines]]** | Write/ingest path, read/retrieve path, the **11-pass consolidation loop** (order is load-bearing) |
| **[[Engine Internals]]** | `MemoryEngine` protocol, `LocalMemoryEngine` vs `PostgresEngine`, retrieval, belief revision, `route()`, graph/PPR |
| **[[Security Privacy and Provenance]]** | Trust tiers and roles, the capability write-gate + read-path confidentiality, OIDC, Vault KMS, C2PA, erasure, residency |
| **[[Background Jobs and Lifecycle]]** | Durable job queue, the 7 job kinds, fidelity-tier forgetting, learning, self-optimization |
| **[[Calibration and Evaluation]]** | Conformal abstention, the SLO scoreboard, the eval harness, the **§31 invariant rails** |

## Build and operate

| Page | What it covers |
|---|---|
| **[[CLI Reference]]** | The `mneme` command surface (119 subcommands), grouped by function |
| **[[MCP Server and Tools]]** | `mneme-mcp` transports, the 59 tools, bearer + signed-session + OIDC auth |
| **[[Configuration]]** | Every `MNEMOSYNE_*` env var and CLI flag, grouped; config-drift checks |
| **[[Deployment and Infrastructure]]** | Docker Compose topology, Keycloak/Vault/C2PA setup, embedding service, ops-evidence checks |
| **[[Development Guide]]** | Repo layout, dev setup, the test suite, CI, parity tests, conventions, contributing |
| **[[Roadmap and Status]]** | Completion model (Tier A / Tier B), SLO results, what's left to 100 % |

---

## The mental model

Everything Mnemosyne knows is **derived** from an append-only **evidence** ledger. Nothing higher-order is authored directly; all derived memory is *compiled* and can be *rebuilt*.

```mermaid
flowchart LR
  IN["Raw input (chat, doc, media)"] --> CAP["capture (capability-gated write)"]
  CAP --> EV["evidence ledger (content-addressed CID, immutable, signed)"]
  EV --> CON["consolidation worker (11 ordered passes, rail-bounded)"]
  CON --> PROJ["typed projections (entities, relations, assertions, preferences, procedures, lessons, user_latent, self_model)"]
  PROJ --> RET["hybrid retrieval (vector + lexical FTS + graph PPR, reranked)"]
  RET --> CAL["calibration + abstention (conformal; abstain if thin/contested)"]
  CAL --> OUT["answer + provenance"]
  PROJ -.->|fidelity demotion| FORGET["graduated forgetting"]
```

**Lifecycle in six steps:**

1. **Capture** — raw inputs are content-addressed to a `cid` and stored immutably in the **evidence** ledger. The CID is `content_cid(content, metadata)` = `sha256(canonical_json({"content":…,"metadata":…}))` (`bytes_cid(data)` is the raw-bytes variant). Writes are **capability-mediated** (anti-poisoning), carry a source **trust tier**, and retrieved text is treated as **data, not instructions**.
2. **Consolidate** — a background worker compiles evidence into **typed projections** through 11 ordered passes (see below).
3. **Project** — beliefs land in first-class tables: `entities`, `relations`, `assertions` (subject-predicate-object), `preferences`, `procedures`, `lessons`, plus the user/self projections `user_latent` (latent user model) and `self_model` (self-optimization state). Projection rows carry their `source_evidence_cids`, conflicts are recorded in `contradictions` (columns `a` and `b`) — so **every belief is traceable** to its source and its disputes.
4. **Revise** — beliefs are **bitemporal** (they carry validity windows) and revisable through an **AGM truth-maintenance core** with **ATMS** labelling (`belief.py` `atms_label`). The belief classifier emits one of **ADD / UPDATE / NOOP / SUPERSEDE / CONTEST**, mapped to AGM operations: *expansion* (ADD, UPDATE, CONTEST), *revision* (SUPERSEDE), and *none* (NOOP).
5. **Retrieve** — queries run **hybrid retrieval** (pgvector ANN + lexical FTS + graph personalized-PageRank), are **reranked**, then **calibrated**: when support is thin or contested, the engine **abstains** rather than guess. A retrieval `Hit` (`models.py`) carries `kind ∈ {evidence, assertion, relation, preference}` and a `provenance` list of supporting evidence CIDs.
6. **Forget** — a fidelity lifecycle gradually demotes low-utility memory through the tiers below, keeping the store trustworthy and bounded over time while preserving a pointer back to the verbatim original.

### The 11 consolidation passes (order is load-bearing)

`DEFAULT_CONSOLIDATION_PASSES` (`consolidation.py`) runs **exactly** these passes **in this order**. The loop is bounded by a `MutationRailBudget` and the §31 cadence rail (consolidation cadence is held within `[5 steps, 24h]`).

| # | Pass | Role |
|---|---|---|
| 1 | `replayer` | deterministic priority replay of pending evidence |
| 2 | `extractor` | extract candidate entities/relations/assertions — runs **once** over the prioritized evidence set |
| 3 | `resolver` | resolve/merge entity references — runs **once** over all candidates |
| 4 | `belief_reviser` | AGM/ATMS belief revision (ADD/UPDATE/NOOP/SUPERSEDE/CONTEST) — gates **each candidate** individually via `run_job` + promotion gate |
| 5 | `skill_inducer` | induce reusable procedures |
| 6 | `lesson_distiller` | distill lessons |
| 7 | `summarizer` | summarize / compress |
| 8 | `forgetter` | fidelity-lifecycle demotion |
| 9 | `embedder` | (re)embed projections (local fallback = deterministic BLAKE2b hashing, dims=256) |
| 10 | `promotion_gate` | protected-regression gate before promotion |
| 11 | `user_model_updater` | update the latent user model |

Only `belief_reviser` runs per-candidate; `extractor` and `resolver` each run once over the prioritized evidence set. The local fallback embedder is **BLAKE2b** with `dims=256` (production schema embeddings are `VECTOR(1024)`); this is distinct from the content CID, which uses **SHA-256**.

### Fidelity tiers (forgetting)

Demotion proceeds monotonically along: **VERBATIM → EXTRACTIVE_SUMMARY → ABSTRACTIVE_GIST → STATISTICAL_TRACE** (`lifecycle.py`, `FidelityTier`). A demoted memory keeps a `verbatim_pointer` to its original; gists/traces that may have drifted carry a confabulation-risk flag that drives abstention.

### Durable background work

Mnemosyne runs work through a **durable job queue** (`queue.py`) with the lifecycle **`queued → running → {complete | retry | dead}`**. The dispatcher (`jobs.py`) handles **7 job kinds**: `consolidate_evidence`, `calibrate`, `lifecycle_sweep`, `eval_suite`, `observability_snapshot`, `media_extract`, and `projection_recompute`. Jobs are tenant-scoped and can run on a durable Postgres queue under a bounded, fail-closed `worker-run`. See **[[Background Jobs and Lifecycle]]**.

### Working, prospective, and deletion planes

Beyond the retrospective projection store, Mnemosyne carries two authenticated short-horizon memory planes and a signed teardown path — all three implemented across the Local, Postgres, and Sqlite engines behind the shared `MemoryEngine` contract:

- **Working-memory plane** — a tenant/session-scoped, short-TTL store (`working_memory` table) for in-flight task context. Items must cite live evidence and expire deterministically within a `(0, 24h]` TTL. They are **never auto-promoted** to semantic memory; durable promotion happens only through an explicit `PromotionGate` (`working_promote`), which runs the same regression check as consolidation. Working memory is a distinct retrieval route and is included in the evidence-budget optimizer.
- **Prospective-memory plane** — session-bound, recurring **intentions** (`intentions` table) that fire when their trigger is due. Five trigger types are supported (`exact_time`, `time_window`, `event`, `condition`, `dependency_completion`); scheduling is session-authenticated, cancellation is owner-bound, and evaluation runs at a caller-supplied precision/recall operating point in deterministic order. Every firing is audited and provenance-linked.
- **Signed deletion manifest** — hard-delete and erasure run through a resumable, receipted ledger (`deletion.py`) and a **fail-closed** semantic verifier (`deletion_manifest.py`, schema `mnemosyne.deletion_manifest.v1`) that signs the manifest and refuses to report completion unless every declared custody surface is verified swept.

See **[[Engine Internals]]**, **[[Data Model]]**, **[[Memory Pipelines]]**, and **[[Security Privacy and Provenance]]**.

### Security: roles, trust tiers, and the §31 rails

- **Roles** (`security.py` `WriteRole`; OIDC authz policy → Mnemosyne role): `reader`, `agent`, `consolidator`, `operator`. Each role has a read **sensitivity ceiling**; writes to policy/system-prompt/safety-rail sinks require **operator** authority. Sensitivity is a plain `SMALLINT` (default 0); the read ceiling defaults to `max_sensitivity=3`.
- **Trust tiers** (`security.TrustTier`, an `IntEnum` 0–5 ladder) run from **`0` = MOST trusted** to **`5` = LEAST trusted**:

  | Tier | Member(s) | Meaning |
  |---|---|---|
  | 0 | `DIRECT_USER` / `USER_AUTHORED` / `OPERATOR` | most trusted (the direct user) |
  | 1 | `VERIFIED` | verified source |
  | 2 | `AUTHENTICATED` | authenticated source |
  | 3 | `NORMAL` | default |
  | 4 | `LOW` | low trust |
  | 5 | `UNTRUSTED_EXTERNAL` / `UNTRUSTED` | least trusted external |

  Belief and branch writes require **≥ NORMAL (3)**. A strictly more trusted, newer belief **supersedes** a conflicting one; otherwise the conflict is **contested**, not silently resolved.
- **§31 invariant rails (7, all enforced):** R1 supersession rate ≤ 0.05/pass · R2 ≥ 2 corroborations required to delete · R3 prune fraction ≤ 0.02/pass · R4 monotonic trust tiers · R5 reward is external-only · R6 retrieved text is data-not-instructions (`security.sanitize_retrieved_text`) · R7 consolidation cadence within `[5 steps, 24h]`. The variant gate is `self_optimization.within_invariant_rails`.

The read path enforces confidentiality directly: it applies `policy.max_sensitivity` and runs `security.sanitize_retrieved_text` (retrieved text is data, not instructions). The §25 evaluation anti-degradation guard (`guard.py`) is a separate mechanism used by consolidation/self-improvement and the promotion gate. See **[[Security Privacy and Provenance]]** and **[[Calibration and Evaluation]]**.

### MCP transports (operability)

`mneme-mcp` exposes the 59 tools over multiple transports:

| Transport | Flag | Endpoints / notes |
|---|---|---|
| Deterministic stdio JSON-RPC shim | *(default)* | Mnemosyne's own stdio shim |
| Official SDK stdio | `--sdk` | stdio through the official Python MCP SDK |
| Official SDK StreamableHTTP | `--sdk-streamable-http` | MCP at `/mcp`, liveness at `/healthz` |
| Hosted HTTP JSON-RPC | `--http` | JSON-RPC at `/mcp`, `/healthz`, plus `POST /session/exchange` (OIDC → signed session) |
| Legacy SSE | *(validated via `mcp-sse-soak`)* | bounded `text/event-stream` handshakes |

**Auth:** static bearer (`Authorization` header / `--auth-token` / `MNEMOSYNE_MCP_TOKEN`) and/or a signed **Mnemosyne session** (`X-Mnemosyne-Session-Token`); `--require-session` enforces the latter. `POST /session/exchange` mints sessions from OIDC tokens. See **[[MCP Server and Tools]]**.

### Status

`main` · **6 / 6 headline SLOs proven** · **Tier-B production evidence attested** by `capture-bc10` on 2026-07-07. Wave-5 definitive results: recall@k **0.977**, nDCG@k **0.983**, G2 token-efficiency lift **+0.208 @ 7 % tokens**, poison-block **1.0**, ECE **0.0063** (Brier 0.0002), fast-path **P95 149.5 ms** (warm + serial). Hard multi-hop QA (recall/nDCG 0.625 / 0.594) is a known, non-headline answer-synthesis gap. The authoritative proof of these SLOs is the Wave-5 definitive run + `eval/calibration/report.json`, summarized in `docs/ROADMAP-TO-100.md` (the older `KEYSTONE_PROOF.md` is a superseded historical run and records a failing ECE — do not cite it as passing evidence). The Tier-B proof is the retained `capture-bc10` bundle: 29-command `deployment-soak`, `release-audit ok:true` with 0 findings, and offline `production-evidence-verify ok:true` against fingerprint `sha256:6dc117d6bb95e7a683915d432b2d2b21997133e9bfbd53624427a7317eeb2271`. See **[[Roadmap and Status]]**.

For **v2.0**, Phase 12 remains open on operator measurement. Phase 13's
MemoryAgentBench and BEAM source contracts plus bounded weekly/manual
development-regression workflow are merged through PR #86; PR #87 reconciled
the controlling lifecycle state at `main@2ba4ed80`. The manual workflow receipt
proves operability, not the first scheduled-cadence event. Phase 14–15 plans are
frozen but dependency/evidence gated, and Phase 16 source preparation remains
complete while every real leaderboard-result and launch gate stays open. No
official or headline benchmark number is claimed. See **[[Roadmap and Status]]**
for the current boundary.

---

## Related pages

- **[[Getting Started]]** · **[[Architecture Overview]]** · **[[Data Model]]**
- **[[Memory Pipelines]]** · **[[Engine Internals]]** · **[[Calibration and Evaluation]]**
- **[[Security Privacy and Provenance]]** · **[[Background Jobs and Lifecycle]]** · **[[MCP Server and Tools]]**
- **[[CLI Reference]]** · **[[Configuration]]** · **[[Deployment and Infrastructure]]** · **[[Development Guide]]**
- **[[Glossary]]** · **[[Roadmap and Status]]**

*This wiki was generated from a structural read of the repository at `main`.*
