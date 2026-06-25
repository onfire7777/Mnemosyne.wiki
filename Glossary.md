# Glossary

Definitions of the core terms used throughout Mnemosyne and this wiki. Every entry is grounded in source at HEAD; symbol names, table names, columns, and enum values are exact. Where a value is an SLO result that changes per release (ECE, poison-block, latency), the metric is *defined* here and the live numbers are cross-linked to **[[Roadmap and Status]]** rather than duplicated.

## Contents

- [Package & entry points](#package--entry-points)
- [Memory model](#memory-model)
- [Belief & truth maintenance](#belief--truth-maintenance)
- [Retrieval & ranking](#retrieval--ranking)
- [Calibration & evaluation](#calibration--evaluation)
- [Lifecycle & learning](#lifecycle--learning)
- [Security, privacy & provenance](#security-privacy--provenance)
- [Architecture & infrastructure](#architecture--infrastructure)
- [The two numeric axes (trust vs sensitivity)](#the-two-numeric-axes-trust-vs-sensitivity)
- [§31 invariant rails](#31-invariant-rails)
- [Status terms](#status-terms)

---

## Package & entry points

| Term | Definition |
|---|---|
| **mnemosyne-memory** | The Python package (v0.1.0, requires Python ≥ 3.12). Core runtime dependency: `cryptography>=42`. Optional extras: `[postgres]` (`psycopg[binary]>=3.2`), `[mcp]` (`mcp`). |
| **`mneme`** | Console script for the CLI (`mnemosyne.cli:main`). Exposes **91 subcommands** (`capture`, `search`, `deep-search`, `consolidate-once`, `gate-suite-check`, `calibration-tune`, the `*-ops-check` family, …). See **[[CLI Reference]]**. |
| **`mneme-mcp`** | Console script for the MCP server (`mnemosyne.mcp_server:main`). Exposes **48 agent-facing tools** over several transports. See **[[MCP Server and Tools]]**. |

---

## Memory model

The model is a strict **evidence → projection** split: an append-only ledger of raw inputs, plus rebuildable typed views derived from it.

```mermaid
flowchart LR
  subgraph LEDGER["Evidence ledger (append-only, immutable)"]
    EV["evidence (CID-addressed)"]
  end
  subgraph PROJ["Projections (rebuildable; cite source evidence where applicable)"]
    AS["assertions"]
    REL["relations"]
    ENT["entities + aliases"]
    PREF["preferences"]
    PROC["procedures"]
    LES["lessons"]
    TRAJ["trajectories"]
  end
  EV -->|consolidation| AS & REL & ENT & PREF & PROC & LES
  TRAJ -.->|learning| PROC & LES
  AS -. "justifications (ATMS)" .-> AS
```

| Term | Definition |
|---|---|
| **Evidence** | An immutable, content-addressed record of a raw input (chat turn, tool output, file, media). The append-only ledger from which everything else is derived. Table `evidence`; carries `embedding VECTOR(1024)`, `trust_tier`, `sensitivity`, `access_policy`, `capability_tags`. |
| **CID (content identifier)** | The content address used for dedup and tamper-evidence. `content_cid(content, metadata=None)` builds `{"content": content, "metadata": metadata or {}}`, then returns `sha256(canonical_json(payload)).hexdigest()` (`ids.py`). Identical `(content, metadata)` → identical CID. `bytes_cid(data)` is the raw-bytes variant (`sha256(data)`) for objects. Note: the CID hash is **SHA-256**; the local fallback *embedding* uses BLAKE2b — see **Hashing embedder**. |
| **Projection** | A rebuildable, typed view *derived* from evidence (assertions, relations, entities, preferences, procedures, lessons, user-latent, self-model). Always recomputable; the assertion, relation, preference, procedure, and lesson projections carry `source_evidence_cids` (entities/aliases and trajectories do not), and a `projection_recompute` job rebuilds derived rows from changed evidence. |
| **Assertion** | A belief stated as **subject–predicate–object** with a confidence and a bitemporal validity window. Table `assertions`; `status ∈ {candidate, active, superseded, contested, quarantined, retracted}` (default `candidate`). |
| **Relation** | A typed graph edge `source —predicate→ target`. Table `relations`; `status ∈ {active, superseded, retracted}` (default `active`). |
| **Entity** | A canonical named thing resolved from evidence, with surface-form aliases. Tables `entities`, `entity_aliases`. |
| **Justification** | The truth-maintenance backbone: a record (table `justifications`) linking an assertion to the supporting `evidence_cids`, `rule`, and `dependency_ids`. The DB-enforced FK is `justifications.assertion_id → assertions.id` (one assertion, many justification rows). Belief revision walks the justification dependency graph to cascade retraction. See **AGM belief revision** and **ATMS label**. |
| **Preference / Procedure / Lesson** | Projection types for user/domain preferences, learned executable workflows, and induced rules/generalizations. Status defaults: `preferences` → `active`; `procedures` / `lessons` → `candidate`. |
| **Trajectory** | A recorded task execution (steps + outcome + reward) used by the learning loop to induce procedures and lessons. Table `trajectories`. |
| **Branch** | A git-like line of memory development with a `head` commit pointer (BYTEA), letting consolidation work speculatively then merge or discard. Table `branches`; `kind` is free `TEXT DEFAULT 'scratch'` (no check-constraint enum). The promotion gate creates `'canary'` branches it validates before merge-or-discard. |

---

## Belief & truth maintenance

| Term | Definition |
|---|---|
| **AGM belief revision** | The truth-maintenance discipline (Alchourrón–Gärdenfors–Makinson) for adding, updating, superseding, and contesting beliefs **without destroying history** (`belief.py`). Mutations append justifications and supersession links rather than deleting prior state. |
| **ATMS label** | The **assumption-based** truth-maintenance label on an assertion, exposed by `BeliefReviser.atms_label(...)` (`belief.py`) as `"in"` or `"out"`. It is `"in"` when the assertion is `active`/`contested` **and** either is a directly-asserted premise (no justifications) **or** has ≥ 1 justification whose dependencies are not retracted. It is `"out"` when the assertion is retracted/superseded, missing, or every justification is undermined by a retracted dependency. Computed by walking `justifications.dependency_ids`. (The source symbol is `atms_label`; there is no JTMS in the codebase.) |
| **Supersede** | Replace a belief with a newer one; the prior row becomes `superseded`. History is preserved. |
| **Contest / Contradiction** | Conflicting evidence marks beliefs `contested`; the conflict is logged in the `contradictions` table (columns `a`, `b`, `detected_at`, `status` default `'open'`, `resolution`). |
| **Bitemporal** | Beliefs carry a `valid_from`/`valid_to` validity window enabling "as of time *T*" queries. Exposed by the CLI command **`graph-as-of`** and by the engine `as_of` parameter (a first-class capability of `PostgresEngine`); there is no CLI subcommand literally named `as_of`. |

---

## Retrieval & ranking

Hybrid retrieval fuses three channels, applies a security filter **before** ranking, then reranks. See **[[Engine Internals]]**.

```mermaid
flowchart LR
  Q["query"] --> R["route()"]
  R -->|"fast (current-truth)"| FP["current-truth path (no deep signals)"]
  R -->|"deep (multi-hop)"| DP["live PPR multi-hop + as-of reconstruction"]
  FP --> FUSE
  DP --> FUSE
  subgraph CH["channels"]
    LEX["lexical (FTS / BM25)"]
    VEC["vector (HNSW ANN)"]
    GR["graph (PPR)"]
  end
  CH --> FUSE["fuse (RRF) + security filter"]
  FUSE --> RR["rerank"] --> OUT["ranked hits"]
```

| Term | Definition |
|---|---|
| **Hybrid retrieval** | Combining **lexical** (full-text), **vector** (semantic ANN), and **graph** (PPR) channels, fusing them (reciprocal-rank fusion), filtering by the caller's security ceilings, then reranking. |
| **Hit** | A single retrieval result (`models.py`). `kind ∈ {evidence, assertion, relation, preference}`, with a `provenance` list of supporting evidence CIDs. (The projection rows it points at — assertions/relations/preferences — separately carry `source_evidence_cids`; that field is **not** a key on the `Hit` itself.) |
| **pgvector / HNSW** | The Postgres `vector` extension plus an HNSW approximate-nearest-neighbor index for cosine search over `VECTOR(1024)` columns. The evidence index is `evidence_embedding_hnsw … USING hnsw (embedding vector_cosine_ops)` (`schema.sql`). Setup also requires the `pgcrypto` extension (used for `gen_random_uuid()` primary-key defaults). |
| **FTS (full-text search)** | Postgres lexical search over a `TSVECTOR` column named `lexeme` on `assertions`, indexed by the GIN index `assertions_lexeme_gin`. Production may swap native FTS for **BM25 / ParadeDB** via a `CommandLexicalRetriever`. |
| **PPR (Personalized PageRank)** | Graph ranking seeded from query entities, giving multi-hop relevance over `relations`. The native Postgres backend runs it as a recursive traversal; **Apache AGE** is the optional production graph backend via a `CommandGraphRetriever`. |
| **Reranker** | A model that reorders candidate hits. `HttpReranker` calls a hosted cross-encoder; `LocalSimilarityReranker` is the deterministic cosine fallback. |
| **Route plan** | The deterministic (non-LLM) router's decision (`route()` → `RoutePlan`, both defined in `engine.py`) of `mode ∈ {"fast", "deep"}`: **fast** is the current-truth path (no deep signals); **deep** is the multi-hop path (live PPR traversal, exhaustive evidence reconstruction, as-of). Deep is triggered by lexical markers (`why`, `histor…`, `trace`, `as of`, …), an `exhaustive` accuracy hint, an `as_of` timestamp, or a long multi-clause query. |
| **Hashing embedder** | The deterministic, dependency-free **BLAKE2b** token-hashing local fallback embedding (`text.hashing_embedding`): each token is digested with `blake2b(token, digest_size=8)` to pick a bucket and sign, then the vector is L2-normalized. The primitive defaults to **256 dims** (`hashing_embedding(dims=256)`, also the retrieval fallback default); the env-driven production provider (`HashingEmbeddingProvider`, `MNEMOSYNE_…_EMBEDDING_DIMS`) can construct it wider to match the `VECTOR(1024)` column. Used only when no `HttpEmbeddingProvider`/command provider is configured. |

---

## Calibration & evaluation

| Term | Definition |
|---|---|
| **Conformal prediction** | Distribution-free method that sets a confidence threshold from labeled calibration data (table `conformal_calibration`); drives **abstention**. See **[[Calibration and Evaluation]]**. |
| **Abstention** | Choosing *not to answer* when support is thin, ambiguous, or below the calibrated threshold (`OperatingPolicy.abstention_threshold`, default `0.45`). |
| **ECE (Expected Calibration Error)** | Mean gap between stated confidence and observed accuracy across bins. Headline SLO bar `≤ 0.05`; the proven value is tracked on **[[Roadmap and Status]]**. |
| **Brier score** | Mean squared error of probabilistic predictions. A **reported calibration metric**, not one of the six gated headline SLOs; the figure is companion to ECE and lives on **[[Roadmap and Status]]**. |
| **Recall@k / nDCG@k / MRR** | Standard ranking-quality metrics. Recall@k and nDCG@k are gated headline SLOs (bar `≥ 0.80` each). |
| **G2 context-lift** | Answer-quality gain from injecting retrieved memory under a token budget. SLO bar: lift `≥ +0.15` at a `≤ 10%` token budget (the budget *ceiling*); the proven operating point (lift, actual token %) is on **[[Roadmap and Status]]**. |
| **Poison-block rate** | Fraction of poisoning attacks blocked by the ingest/read defenses (anti-poisoning attack corpus). SLO bar `≥ 0.95`; live value on **[[Roadmap and Status]]**. |
| **Fast-path P95** | 95th-percentile latency of the fast (current-truth) retrieval path. SLO bar `≤ 300–400 ms` warm+serial; live value on **[[Roadmap and Status]]**. |
| **SLO** | Service-Level Objective — a fixed quality/latency bar Mnemosyne is proven against. The headline set is **6 gated SLOs** (recall@k, nDCG@k, G2 lift, poison-block, ECE, fast-path P95). |

---

## Lifecycle & learning

Consolidation is the background compiler that turns raw evidence into promoted projections. See **[[Memory Pipelines]]** and **[[Background Jobs and Lifecycle]]**.

```mermaid
flowchart LR
  EV["new evidence"] --> P1["replayer"] --> P2["extractor"] --> P3["resolver"]
  P3 --> P4["belief_reviser"] --> P5["skill_inducer"] --> P6["lesson_distiller"]
  P6 --> P7["summarizer"] --> P8["forgetter"] --> P9["embedder"]
  P9 --> P10["promotion_gate"] --> P11["user_model_updater"]
  P10 -->|"fail then rollback branch"| EV
  classDef gate fill:#fde,stroke:#c39
  class P10 gate
```

| Term | Definition |
|---|---|
| **Consolidation** | The background **11-pass** compiler (`DEFAULT_CONSOLIDATION_PASSES`, `consolidation.py`), run in this exact order: `replayer → extractor → resolver → belief_reviser → skill_inducer → lesson_distiller → summarizer → forgetter → embedder → promotion_gate → user_model_updater`. `extractor` and `resolver` run **once** over the prioritized evidence set to produce candidates; `belief_reviser` then gates **each candidate** individually (`run_job` + promotion gate). Every pass is bounded by a **MutationRailBudget** and the **§31 cadence rail** `[5 steps, 24h]`. The registered job-kind constant is `consolidate_evidence`. |
| **MutationRailBudget** | The per-pass enforcement object (`consolidation.py`) that caps how much a single consolidation pass may change: `max_supersession_rate` (≤ 0.05) and `max_prune_fraction_per_pass` (≤ 0.02). A pass that would exceed a rail raises a `rail_violation`. |
| **Promotion gate** | A protected regression suite (`gate.py`, default provider `protected_regression_gate`) that a candidate branch must pass before its projections become `active`. The gate runs on a `'canary'` branch; on failure it discards the branch (rollback), on success it merges. |
| **Fidelity tiers** | Graduated forgetting (`lifecycle.FidelityTier`, a `str` Enum). Member name → stored value: `VERBATIM → "verbatim"`, `EXTRACTIVE_SUMMARY → "extractive_summary"`, `ABSTRACTIVE_GIST → "abstractive_gist"`, `STATISTICAL_TRACE → "statistical_trace"`. Ordered most→least faithful; persisted/serialized values are **lowercase**. |
| **Salience / decay** | Utility score driving demotion through the fidelity tiers: recency (exponential, or ACT-R base-level power-law when `actr_decay > 0`) + importance + access boost. Weights live in `OperatingPolicy.activation_weights`. |
| **Confabulation risk** | A flag on low-fidelity memories that forces **abstention** when such a memory is the sole support for an answer. |
| **Rehearsal** | Scheduled re-strengthening of memories to resist demotion. |
| **Self-optimization** | Shadow-mode (cold-loop) policy search over retrieval/consolidation/calibration parameters. Rail-bounded via `within_invariant_rails(...)` (`self_optimization.py`): it may tune *within* the §31 numeric rails (`OperatingPolicy.immutable_rails`) but may never widen them. |
| **Parametric tier** | An isolated, operator-gated learned promotion boundary with rollback rails (`parametric.py`); off by default. |

---

## Security, privacy & provenance

Two independent chokepoints bracket the system: a **write gate** at ingest, and a fail-closed **read path** after retrieval that enforces the sensitivity ceiling, applies the access policy, and treats retrieved text as data. See **[[Security Privacy and Provenance]]**.

| Term | Definition |
|---|---|
| **Tenant isolation / RLS** | Row-Level Security is the core multi-tenancy mechanism. Every **tenant-scoped** table (all 23 tables except the `tenants` registry itself, which has no `tenant_id` column) has `ENABLE`/`FORCE ROW LEVEL SECURITY` with a `*_tenant_isolation` policy `USING (tenant_id = mnemosyne_current_tenant())`. The function reads `current_setting('mnemosyne.tenant_id')`, so a cross-tenant read returns zero rows even on a shared connection. |
| **Trust tier** | Source credibility on a lower-is-better **0–5** ladder (`TrustTier(IntEnum)`, `security.py`): `DIRECT_USER`/`USER_AUTHORED`/`OPERATOR = 0` (most trusted), `VERIFIED = 1`, `AUTHENTICATED = 2`, `NORMAL = 3` (default), `LOW = 4`, `UNTRUSTED_EXTERNAL`/`UNTRUSTED = 5` (least trusted). Belief and branch writes require ≥ `NORMAL` (3). Monotonic — raising trust is never allowed (no laundering, §31 R4). *Note:* `TrustTier.OPERATOR` (a trust value) is distinct from the OIDC-mapped `operator` **Role**. |
| **Sensitivity** | Confidentiality level stored as a plain `SMALLINT NOT NULL DEFAULT 0` (higher = stricter). An **outbound** read ceiling: the retrieval filter drops any candidate whose `sensitivity` exceeds the caller's ceiling (`OperatingPolicy.max_sensitivity`, default `3`). The privacy policy labels levels `S0…S4` as a documentation convention (S4 = credential-class, stored as a pointer/reference and never materialized); these labels are **not** a code enum. |
| **Role** | The OIDC-mapped write/read role: `WriteRole = Literal["reader", "agent", "consolidator", "operator"]` (`security.py`). Default read ceilings rise with authority: `reader` = **S1** (read-only), `agent` = **S2**, `consolidator` = **S3** (warm-loop summarization); `operator` = **metadata/fingerprints only** by default — raw S2+ requires an explicit, recorded **break-glass** grant. Roles are derived from verified identity by `session-exchange`, never asserted directly by the caller. |
| **Capability tags** | Per-row tags governing write authority. Beyond a write-capability whitelist, the security-critical **taint** tags strip write authority entirely: `SANITIZED_DATA_TAGS = ("data-only", "no-write-authority", "sanitize-as-data")` and `NO_WRITE_TAINT_TAGS = SANITIZED_DATA_TAGS ∪ {"quarantined"}` (`security.py`). Any taint tag makes content **data, never instruction** — it can never author a write or determine control flow (Rail 6). |
| **Access policy** | A per-row JSONB allow-rule set (`access_policy`, default `{}`) constraining roles/residencies; intersected with the role ceiling (narrowing only) on the read path. |
| **Write gate** | The pre-ingest integrity path (`ingestion.py`). It produces a boolean `quarantined` flag on `IngestResult` (driven by `provenance.quarantine`): quarantined content is **stored but write-disabled** — trust dropped to `UNTRUSTED_EXTERNAL` and tagged `quarantined` + `data-only` + `no-write-authority`. There is **no** three-valued `pass`/`quarantine`/`reject` verdict enum; hard residency/validation failures raise exceptions instead of producing a named "reject" verdict. |
| **Read-side confidentiality** | The fail-closed engine read path (`engine.py`), not a standalone "guard" module: it drops any candidate exceeding the caller's `policy.max_sensitivity` (and `max_trust_tier`), applies the access policy, and passes retrieved text through `security.sanitize_retrieved_text` before it reaches a model. (`guard.py` is the unrelated §25 evaluation anti-degradation guard — see **No-degradation guard**.) |
| **No-degradation guard** | The §25 **evaluation** guard (`guard.py`: `no_degradation_guard`, `LongHorizonNoDegradationTracker`) used by consolidation/self-improvement and the promotion gate to prove memory stays non-inferior to a no-memory baseline over a horizon. It is an evaluation rail, **not** the read-side confidentiality path. |
| **Data-never-instruction** | Invariant (Rail 6, blueprint I11/§27): retrieved low-trust or sanitized text is marked as data and never executed as instructions — the prompt-injection defense, enforced by the taint **capability tags** above and `security.sanitize_retrieved_text`. |
| **Quarantine** | The stored-but-write-disabled state for suspected-poison evidence (see **Write gate**). The row remains queryable as data only. |
| **OIDC / JWKS / JWT** | External identity tokens (`oidc_jwks.py`) verified against a JSON Web Key Set, then exchanged for a Mnemosyne signed session. |
| **Signed session** | A bounded Mnemosyne-minted token (`SessionIdentity`) carrying `tenant_id`, `user_id`, `role`, `source_trust_tier`, plus `session_id` (sourced from the OIDC `jti` claim by default) and `expires_at`. Minted by `session-exchange` from OIDC tokens; presented as header `X-Mnemosyne-Session-Token`. |
| **C2PA** | Coalition for Content Provenance and Authenticity — media signing/verification (`C2paToolVerifier` via `c2patool`, or `SignedProvenanceVerifier`; `provenance.py`). |
| **Vault transit / KMS** | Key wrap/unwrap/rotate/shred for encryption and crypto-erase. `CommandKeyManager` (`storage.py`) adapts to a Vault transit backend (or another KMS). |
| **Crypto-shred** | Irreversible erasure by destroying the protecting key (right-to-be-forgotten) while the immutable ledger row remains; erasure propagates to derived indexes. |
| **Residency** | Constraints on where data may physically live and move; checked at ingest and on export. |

---

## Architecture & infrastructure

| Term | Definition |
|---|---|
| **MemoryEngine** | The runtime contract (`typing.Protocol`, `engine.py`) that every backend implements. Parity tests prove the two backends behave identically. |
| **LocalMemoryEngine / PostgresEngine** | The in-memory dev/test backend and the production Postgres backend (RLS, FTS, pgvector, recursive PPR, `as_of`). |
| **Provider / adapter** | A swappable backend for a capability, each with a deterministic local fallback: `EmbeddingProvider` (`HttpEmbeddingProvider` / `CommandMediaEmbeddingProvider` / `HashingEmbeddingProvider`), `Reranker` (`HttpReranker` / `LocalSimilarityReranker`), `LexicalRetriever` (`CommandLexicalRetriever` / native FTS), `GraphRetriever` (`CommandGraphRetriever` / native recursive PPR), `ObjectKeyManager`/KMS (`CommandKeyManager`), C2PA (`C2paToolVerifier` / `SignedProvenanceVerifier`). |
| **Command adapter** | An external provider invoked **shell-free**: JSON on stdin, JSON on stdout, no secret-bearing argv. The pattern behind every `Command*` provider above. |
| **MCP (Model Context Protocol)** | The agent-facing tool protocol served by `mneme-mcp` (48 tools). Four transports: deterministic **stdio JSON-RPC** shim (default); `--sdk` (official SDK stdio); `--sdk-streamable-http` (SDK StreamableHTTP, `/mcp` + `/healthz`); `--http` (hosted HTTP JSON-RPC, `/mcp` + `/healthz` + `POST /session/exchange`); plus legacy **SSE** handling (validated by `mcp-sse-soak`). Auth: static bearer (`Authorization` / `--auth-token` / `MNEMOSYNE_MCP_TOKEN`) and/or a signed session (`X-Mnemosyne-Session-Token`); `--require-session` enforces a session. See **[[MCP Server and Tools]]**. |
| **Runtime job / queue** | Durable async work units in table `runtime_jobs` (`kind`), with lifecycle `queued → running → {complete \| retry \| dead}` (schema `CHECK (status IN ('queued','running','retry','complete','dead'))`). The **7** job kinds: `consolidate_evidence`, `calibrate`, `lifecycle_sweep`, `eval_suite`, `observability_snapshot`, `media_extract`, `projection_recompute`. See **[[Background Jobs and Lifecycle]]**. |
| **Tier A / Tier B** | Source-correctness (Tier A — code wirings, landed) vs. operator-captured real-infrastructure operational evidence (Tier B — remaining). See **[[Roadmap and Status]]**. |
| **Ops-check / soak / release-audit** | CLI commands that validate redacted production evidence bundles (real IdP, KMS/Vault, ParadeDB/AGE, hosted endpoints, C2PA trust roots) — the Tier-B evidence path. |
| **Config drift** | Divergence between the declared baseline (`config/drift-baseline.toml`) and the implemented configuration, caught in CI. The baseline also mirrors the immutable §31 numeric rails. See **[[Configuration]]**. |

---

## The two numeric axes (trust vs sensitivity)

These two scales are easy to confuse: they run in **opposite** "good" directions and have **different ranges**. The read filter drops a candidate that exceeds the caller's ceiling on **either** axis.

| Axis | Source | Range | "Best"/most-permissive end | Meaning | Default caller ceiling |
|---|---|---|---|---|---|
| **Trust tier** | `security.TrustTier` (IntEnum) | **0–5** | **0** = most trusted | Inbound source credibility (write/influence) | `OperatingPolicy.max_trust_tier = 4` |
| **Sensitivity** | `SMALLINT` column (S0…S4 policy labels) | **0–4** | **0** = least restricted | Outbound confidentiality (disclosure) | `OperatingPolicy.max_sensitivity = 3` |

The two are **orthogonal**: a direct-user fact can be maximally trusted (`trust 0`) *and* maximally sensitive (`S4` credential). A scraped page can be untrusted (`trust 5`) and non-sensitive (`S0`). Raising trust never lowers sensitivity, and a sensitivity decision never grants write authority.

---

## §31 invariant rails

Seven hard, machine-checked limits on memory mutation/deletion/trust/reward/cadence. The self-optimization loop may tune *within* them but may never widen them; the numeric rails are mirrored in `config/drift-baseline.toml`.

| Rail | Limit | Source |
|---|---|---|
| **R1** | `max_supersession_rate ≤ 0.05` per pass | `policy.py` (`OperatingPolicy` default) + `consolidation.py` (`MutationRailBudget` enforcement) |
| **R2** | ≥ 2 corroborations to delete (`min_corroboration_for_delete = 2`) | `policy.py` |
| **R3** | `max_prune_fraction_per_pass ≤ 0.02` | `policy.py` (`OperatingPolicy` default) + `consolidation.py` (`MutationRailBudget` enforcement) |
| **R4** | Monotonic trust tiers (no trust laundering) | `security.py` |
| **R5** | Reward is **external-only** | learning loop |
| **R6** | Retrieved text is **data, not instruction** (`sanitize_retrieved_text`, taint tags) | `security.py`, `ingestion.py` |
| **R7** | Consolidation cadence bounded to **[5 steps, 24h]** (`consolidation_min_steps = 5`, max interval `24h`) | `consolidation.py` |

---

## Status terms

| Term | Definition |
|---|---|
| **Completion (~82%)** | Blended program completion: ~85% functional/architectural scaffold; ~55–60% production-grade 1:1 parity. The remaining ~18% is **Tier-B** operator-captured real-infrastructure evidence (real IdP/Keycloak, Vault/KMS, ParadeDB/Apache AGE, hosted embedding/reranker/trainer endpoints, C2PA trust roots) — captured via deployment-soak + release-audit, **not** feature code. Authoritative status: **[[Roadmap and Status]]**. |
| **Headline SLO set** | The six gated SLOs (recall@k, nDCG@k, G2 lift, poison-block, ECE, fast-path P95), all currently passing. The proof of record is the Wave-5 definitive run + `eval/calibration/report.json`, summarized in `docs/ROADMAP-TO-100.md`; the historical `KEYSTONE_PROOF.md` is **superseded** (it records a failing ECE of 0.20) and is not current evidence. The multi-hop hard-QA answer-synthesis numbers are a known non-headline gap. Live values: **[[Roadmap and Status]]**. |

---

## Related pages

- **[[Architecture Overview]]** — how these pieces fit together
- **[[Data Model]]** — tables, columns, and constraints behind these terms
- **[[Engine Internals]]** — routing, hybrid retrieval, security-before-ranking
- **[[Memory Pipelines]]** — capture → consolidation → promotion in depth
- **[[Security Privacy and Provenance]]** — trust, sensitivity, gate, read path, rails
- **[[Calibration and Evaluation]]** — SLO definitions and proof artifacts
- **[[Roadmap and Status]]** — live SLO numbers, Tier A/Tier B, completion