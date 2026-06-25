# Mnemosyne Wiki

**Mnemosyne** is a **local-first memory compiler for AI agents**. It turns a stream of raw interactions into a durable, auditable, queryable memory: a **content-addressed evidence ledger** plus **rebuildable typed projections** (entities, relations, assertions, preferences, procedures, lessons), with **bitemporal validity**, **branchable memory**, **hybrid retrieval** (vector + lexical + graph), **provenance & signing**, **calibrated confidence + abstention**, **capability-mediated writes**, **fidelity-tiered forgetting**, and **shadow-mode self-optimization**.

> **Local-first** means the engine runs entirely in-process with effectively **zero heavy dependencies** (core runtime dependency = `cryptography`). PostgreSQL, an embedding/reranker service, Keycloak, Vault, and C2PA are *optional real-provider upgrades* — each has a deterministic local fallback so nothing is required to get started.

| | |
|---|---|
| **Package** | `mnemosyne-memory` v0.1.0 |
| **Language** | Python ≥ 3.12 · Apache-2.0 |
| **Entry points** | `mneme` (CLI · 91 subcommands) · `mneme-mcp` (MCP server · 48 tools) |
| **Backends** | In-memory (`local`) ⟷ PostgreSQL 16 + pgvector (`postgres`) |
| **Source size** | ~35K LOC across ~40 modules in `src/mnemosyne/` |
| **Status** | `main` · **6 / 6 headline SLOs proven** · ~**82 %** blended complete |

---

## Start here

- 🚀 **[[Getting Started]]** — install, run your first capture + search, go Postgres-backed.
- 🏛️ **[[Architecture Overview]]** — the system at a glance, with diagrams.
- 🧠 **[[Glossary]]** — every term (evidence, assertion, CID, AGM, PPR, ECE, conformal, fidelity tiers…) defined.

## Understand the design

| Page | What it covers |
|---|---|
| **[[Architecture Overview]]** | System context, layered component map, the seven subsystems |
| **[[Data Model]]** | The canonical PostgreSQL schema — 17 tables, ER diagram, RLS, bitemporal, pgvector |
| **[[Memory Pipelines]]** | Write/ingest path, read/retrieve path, the 11-pass consolidation loop |
| **[[Engine Internals]]** | `MemoryEngine` protocol, Local vs Postgres, retrieval, belief revision, graph/PPR |
| **[[Security Privacy and Provenance]]** | Trust tiers, write-gate + read-guard, OIDC, Vault KMS, C2PA, erasure, residency |
| **[[Background Jobs and Lifecycle]]** | Durable job queue, fidelity-tier forgetting, learning, self-optimization, parametric tier |
| **[[Calibration and Evaluation]]** | Conformal abstention, the SLO scoreboard, the eval harness, §31 invariant rails |

## Build & operate

| Page | What it covers |
|---|---|
| **[[CLI Reference]]** | The `mneme` command surface, grouped by function |
| **[[MCP Server and Tools]]** | `mneme-mcp` transports, the 48 tools, session/OIDC auth |
| **[[Configuration]]** | Every `MNEMOSYNE_*` env var and CLI flag, grouped; config-drift checks |
| **[[Deployment and Infrastructure]]** | Docker Compose topology, Keycloak/Vault/C2PA setup, embedding service, ops-evidence checks |
| **[[Development Guide]]** | Repo layout, dev setup, the test suite, CI, parity tests, conventions, contributing |
| **[[Roadmap and Status]]** | Completion model (Tier A / Tier B), SLO results, what's left to 100 % |

---

## The one-paragraph mental model

Everything Mnemosyne knows is **derived** from an append-only **evidence** ledger. Raw inputs are content-addressed (a `cid`) and stored immutably. A background **consolidation** worker compiles evidence into typed **projections** — `assertions` (subject-predicate-object beliefs), `relations`, `entities`, `preferences`, `procedures`, `lessons` — each one citing the evidence CIDs that support it, so every belief is traceable back to its source. Beliefs are **bitemporal** (they have validity windows) and revisable via an **AGM truth-maintenance** core (add / update / supersede / contest). Retrieval is **hybrid** (lexical FTS + pgvector ANN + graph personalized-PageRank), reranked, then **calibrated** — if support is thin or contested, the engine **abstains** rather than guess. A layered **security** model gates writes (anti-poisoning) and guards reads (confidentiality + sensitivity ceilings), while **provenance** (signatures, C2PA, Vault-wrapped keys) and **forgetting** (graduated fidelity demotion) keep the store trustworthy and bounded over time.

*This wiki was generated from a structural read of the repository at `main`.*
