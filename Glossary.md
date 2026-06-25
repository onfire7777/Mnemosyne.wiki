# Glossary

Core terms used throughout Mnemosyne and this wiki.

## Memory model

- **Evidence** — an immutable, content-addressed record of a raw input (chat, tool output, file, media). The append-only ledger from which everything else is derived. Table: `evidence`.
- **CID (content identifier)** — the content address of evidence: `content_cid(canonical_json(payload))`. Identical content → identical CID (dedup + tamper-evidence).
- **Projection** — a rebuildable, typed view *derived* from evidence: assertions, relations, entities, preferences, procedures, lessons. Can be recomputed; always cites `source_evidence_cids`.
- **Assertion** — a belief stated as **subject–predicate–object** with a confidence and a bitemporal validity window. Table: `assertions`.
- **Relation** — a typed graph edge `source —predicate→ target`. Table: `relations`.
- **Entity** — a canonical named thing resolved from evidence (with aliases). Tables: `entities`, `entity_aliases`.
- **Preference / Procedure / Lesson** — projection types for user/domain preferences, learned executable workflows, and induced rules/generalizations.
- **Trajectory** — a recorded task execution (steps + outcome + reward) used for learning.
- **Branch** — a git-like line of memory development with a `head` commit pointer; lets consolidation work speculatively then merge or discard.

## Retrieval & ranking

- **Hybrid retrieval** — combining **lexical** (full-text), **vector** (semantic ANN), and **graph** (PPR) retrieval, then reranking.
- **pgvector / HNSW** — the Postgres extension and approximate-nearest-neighbor index used for `VECTOR(1024)` cosine search.
- **FTS (full-text search)** — Postgres lexical search (`tsvector`); production can swap **BM25 / ParadeDB**.
- **PPR (Personalized PageRank)** — graph ranking from query-seeded entities; multi-hop relevance over `relations`. Postgres runs it as a recursive traversal; **Apache AGE** is the optional production backend.
- **Reranker** — a model (cross-encoder, or local cosine fallback) that reorders candidate hits.
- **Route plan** — the engine's decision to use the **fast** (single-hop) or **deep** (multi-hop) retrieval path.
- **Hashing embedder** — the deterministic, dependency-free SHA-256 → 1024-d local fallback embedding.

## Belief & truth maintenance

- **AGM belief revision** — the truth-maintenance discipline (Alchourrón–Gärdenfors–Makinson) for adding/updating/superseding/contesting beliefs without destroying history.
- **Supersede** — replace a belief with a newer one; the old becomes `superseded` and points forward.
- **Contest / Contradiction** — conflicting evidence marks beliefs `contested`; conflicts are logged in `contradictions`.
- **Bitemporal** — beliefs carry `valid_from`/`valid_to`, enabling "as of time T" queries (`as_of` / `graph-as-of`).

## Calibration & evaluation

- **Conformal prediction** — distribution-free method to set a confidence threshold from labeled data; drives **abstention**.
- **Abstention** — choosing *not to answer* when support is thin, ambiguous, or below the calibrated threshold.
- **ECE (Expected Calibration Error)** — mean gap between confidence and accuracy across bins; SLO ≤ 0.05, proven **0.0063**.
- **Brier score** — squared-error of probabilistic predictions (proven 0.0002).
- **Recall@k / nDCG@k / MRR** — standard ranking quality metrics.
- **G2 context-lift** — answer-quality gain from injecting retrieved memory at ≤10 % token budget.
- **Poison-block rate** — fraction of poisoning attacks blocked (proven 1.0 on a 59-attack corpus).
- **SLO** — Service-Level Objective; the fixed quality/latency bars Mnemosyne is proven against.
- **§31 invariant rails** — seven hard, machine-checked limits on memory mutation/deletion/trust/reward/cadence.

## Security, privacy & provenance

- **Trust tier** — source credibility; **0 = most trusted**, higher = less trusted. Monotonic (no laundering).
- **Sensitivity** — confidentiality level (0 public … 4 secret); a per-role read ceiling.
- **Capability tags** — per-row write-capability whitelist.
- **Access policy** — JSONB allow rules (tenants/roles/residencies) enforced by the read guard.
- **Write gate** — pre-ingest integrity check: `pass` / `quarantine` / `reject` (anti-poisoning).
- **Read guard** — fail-closed post-retrieval chokepoint: sensitivity ceiling + access policy + sanitization.
- **Data-never-instruction** — retrieved low-trust text is marked as data, never executed as instructions (prompt-injection defense, Rail 6).
- **Quarantine** — stored-but-hidden state for suspected-poison evidence.
- **OIDC / JWKS / JWT** — external identity tokens verified against a key set; mapped to a Mnemosyne signed session.
- **Signed session** — a bounded Mnemosyne-minted token carrying `tenant_id`, `user_id`, `role`, `source_trust_tier`, `jti`, `exp`.
- **Role** — `reader` < `agent` < `consolidator` < `operator` (write authority + read ceiling).
- **C2PA** — Coalition for Content Provenance and Authenticity; media signing/verification via `c2patool`.
- **Vault transit / KMS** — key wrap/unwrap/rotate/shred for encryption and crypto-erase.
- **Crypto-shred** — irreversible erasure by destroying the protecting key (right-to-be-forgotten) while the ledger row remains.
- **Residency** — constraints on where data may live and move.

## Lifecycle & learning

- **Consolidation** — the background 11-pass compiler turning evidence into promoted projections, through the promotion gate.
- **Promotion gate** — a protected regression suite that candidates must pass before becoming `active`; failures roll back the branch.
- **Fidelity tiers** — graduated forgetting: `VERBATIM → EXTRACTIVE_SUMMARY → ABSTRACTIVE_GIST → STATISTICAL_TRACE`.
- **Salience / decay** — utility score driving demotion; recency (exponential or ACT-R power-law) + importance + access boost.
- **Confabulation risk** — flag on low-fidelity memories that forces abstention when they're the sole support.
- **Rehearsal** — re-strengthening of memories scheduled to resist demotion.
- **Self-optimization** — shadow-mode policy search (rail-bounded) over retrieval/consolidation/calibration parameters.
- **Parametric tier** — an isolated, operator-gated learned promotion boundary with rollback rails.

## Architecture & infra

- **MemoryEngine** — the Python `Protocol` both backends implement.
- **LocalMemoryEngine / PostgresEngine** — the in-memory dev backend and the production Postgres backend.
- **Provider / adapter** — a swappable backend (embedding, reranker, lexical, graph, KMS, C2PA) with a local fallback.
- **Command adapter** — an external provider invoked shell-free with JSON stdin/stdout.
- **MCP (Model Context Protocol)** — the agent-facing tool protocol served by `mneme-mcp`.
- **Runtime job / queue** — durable async work units (consolidate, calibrate, lifecycle_sweep, media_extract, …) with queued→running→retry→complete/dead lifecycle.
- **Tier A / Tier B** — source-correctness (done) vs. real-infrastructure operational evidence (remaining). See **[[Roadmap and Status]]**.
- **Ops-check / soak / release-audit** — commands that validate redacted production evidence bundles.
- **Config drift** — divergence between the declared baseline (`config/drift-baseline.toml`) and the implemented configuration, caught in CI.
