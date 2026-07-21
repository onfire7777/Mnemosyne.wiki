# CLI Reference (`mneme`)

The Mnemosyne CLI exposes **119 subcommands** over the same engine the [[MCP Server and Tools|MCP server]] uses. Invoke it as `mneme <command>` (the `mneme` console script, from `[project.scripts]` → `mnemosyne.cli:main`) or as `python -m mnemosyne.cli <command>`.

- **Discoverability:** `mneme tools` prints every MCP tool contract as JSON (the `TOOL_SPEC` list); `mneme <command> --help` prints a command's flags and required arguments.
- **Output contract:** nearly every command emits a single JSON object on **stdout** (via the internal `emit(...)` helper). This is the integration surface for agents and scripts — pipe it to `jq`, never screen-scrape prose.
- **Global flags go first.** The parser is built with `allow_abbrev=False` and all global options are attached to the top-level parser before the subcommand is parsed, so they **must precede** the subcommand name (e.g. `mneme --backend postgres search ...`, never `mneme search --backend postgres ...`).

> Grouping below is **editorial** (organized by task), not the source's definition order. Every command, flag, choice set, and default is grounded in `src/mnemosyne/cli.py` at the current `HEAD`.

## Global options

Attach before the subcommand. Each flag has a paired environment variable; the CLI value wins, otherwise the env var (or a function-derived default) applies.

### Backend, store & durable queue

| Flag | Choices / Default | Env var | Purpose |
|---|---|---|---|
| `--backend` | `local`\|`postgres` (default `local`) | `MNEME_BACKEND` | Storage engine: in-memory/JSON `LocalMemoryEngine` vs `PostgresEngine` |
| `--store` | path (default `.mnemosyne/store.json`) | `MNEME_STORE` | Local JSON store path (used by `--backend local`) |
| `--postgres-dsn` | DSN string | `MNEMOSYNE_POSTGRES_DSN` | PostgreSQL connection string for `--backend postgres` |
| `--queue-backend` | `local`\|`postgres` (default `local`) | `MNEMOSYNE_QUEUE_BACKEND` | Durable runtime-job queue backend |
| `--queue-tenant` | string (default `system`) | `MNEMOSYNE_QUEUE_TENANT` | Tenant for standalone Postgres queue commands (and the tenant for `consolidate-once`) |

### Object store & key custody

| Flag | Choices / Default | Env var | Purpose |
|---|---|---|---|
| `--object-store` | path (default `.mnemosyne/objects`) | `MNEMOSYNE_OBJECT_STORE` | Local object storage for externalized payloads |
| `--object-store-encryption` | `none`\|`aesgcm` (default `none`) | `MNEMOSYNE_OBJECT_STORE_ENCRYPTION` | Per-object AES-GCM encryption of stored payloads |
| `--object-key-store` | path | `MNEMOSYNE_OBJECT_KEY_STORE` | JSON key store for `aesgcm` and `--object-key-provider json` |
| `--object-key-provider` | `json`\|`command` (default `json`) | `MNEMOSYNE_OBJECT_KEY_PROVIDER` | Envelope-key manager for encrypted object storage |
| `--object-key-command` (+`--object-key-timeout`, default `30`s) | command / float | `MNEMOSYNE_OBJECT_KEY_COMMAND` / `_TIMEOUT` | Shell-free key provider (`<command> <action>`, JSON stdin → e.g. Vault transit) |

> **Provider default flip.** When `MNEMOSYNE_OBJECT_KEY_COMMAND` is set, `--object-key-provider` defaults to `command` instead of `json`. Selecting `--object-key-provider command` without a command exits (`--object-key-provider command requires --object-key-command.`).

### Data residency

| Flag | Choices / Default | Env var | Purpose |
|---|---|---|---|
| `--allowed-residency` (repeatable) | label list | `MNEMOSYNE_ALLOWED_RESIDENCIES` | Allowed data-residency labels for ingestion |
| `--runtime-residency` | label | `MNEMOSYNE_RUNTIME_RESIDENCY` | Runtime processing residency |
| `--allowed-residency-transfer` (repeatable) | `source->target` | `MNEMOSYNE_ALLOWED_RESIDENCY_TRANSFERS` | Allowed cross-region transfers |
| `--require-runtime-residency` | flag | `MNEMOSYNE_REQUIRE_RUNTIME_RESIDENCY` | Fail ingestion unless a runtime residency is set |

### Retrieval providers — embedding & reranker

| Flag | Choices / Default | Env var | Purpose |
|---|---|---|---|
| `--embedding-provider` | `local`\|`http` (default `local`) | `MNEMOSYNE_EMBEDDING_PROVIDER` | Embedding backend (`http` → hosted endpoint; `local` → BLAKE2b hashing fallback, `dims=256`) |
| `--embedding-url` / `--embedding-model` / `--embedding-api-key` | strings | `MNEMOSYNE_EMBEDDING_URL` / `_MODEL` / `_API_KEY` | HTTP embedding endpoint config |
| `--embedding-dims` | int (default `1024`) | `MNEMOSYNE_EMBEDDING_DIMS` | Production embedding dimensionality (the `VECTOR(1024)` schema column); the `local` fallback hashes to 256 dims |
| `--reranker-provider` | `local`\|`http` (default `local`) | `MNEMOSYNE_RERANKER_PROVIDER` | Reranker backend (`http` → hosted; `local` → similarity fallback) |
| `--reranker-url` / `--reranker-model` / `--reranker-api-key` | strings | `MNEMOSYNE_RERANKER_URL` / `_MODEL` / `_API_KEY` | HTTP reranker endpoint config |
| `--retrieval-timeout` | float (default `30`s) | `MNEMOSYNE_RETRIEVAL_TIMEOUT` | Timeout for retrieval-provider calls |

> Embedding and reranker accept **`local` or `http` only** — *not* `command`. The shell-free `command` adapter applies to lexical/graph, object-key, media, the consolidation strategy providers, parametric, session-secret, and provenance — not to embedding/reranker.

### Retrieval providers — lexical & graph (Postgres backend)

| Flag | Choices / Default | Env var | Purpose |
|---|---|---|---|
| `--lexical-provider` | `postgres`\|`command` (default `postgres`) | `MNEMOSYNE_LEXICAL_PROVIDER` | Lexical retriever (`command` → e.g. ParadeDB/BM25) |
| `--lexical-command` | command | `MNEMOSYNE_LEXICAL_COMMAND` | Shell-free lexical adapter |
| `--lexical-backend` | label (default `postgres-fts`) | `MNEMOSYNE_LEXICAL_BACKEND` | Lexical backend label |
| `--graph-provider` | `postgres`\|`command` (default `postgres`) | `MNEMOSYNE_GRAPH_PROVIDER` | Graph retriever (`command` → e.g. Apache AGE) |
| `--graph-command` | command | `MNEMOSYNE_GRAPH_COMMAND` | Shell-free graph adapter |
| `--graph-backend` | label (default `postgres-recursive-ppr`) | `MNEMOSYNE_GRAPH_BACKEND` | Graph backend label (native = recursive PPR) |

### Provenance (C2PA)

| Flag | Choices / Default | Env var | Purpose |
|---|---|---|---|
| `--c2pa-tool` | command | `MNEMOSYNE_C2PA_TOOL` | External C2PA verifier tool |
| `--trusted-provenance-issuer` (repeatable) | string | `MNEMOSYNE_TRUSTED_PROVENANCE_ISSUERS` | Trusted provenance issuers |
| `--trusted-provenance-root` (repeatable) | string | `MNEMOSYNE_TRUSTED_PROVENANCE_ROOTS` | Trusted provenance roots (C2PA trust roots) |
| `--provenance-trust-policy` | string | `MNEMOSYNE_PROVENANCE_TRUST_POLICY` | Provenance trust policy |
| `--provenance-timeout` | float (default `30`s) | `MNEMOSYNE_PROVENANCE_TIMEOUT` | Timeout for provenance verification |

### Multimodal media

| Flag | Choices / Default | Env var | Purpose |
|---|---|---|---|
| `--media-extractor-command` (+`--media-extractor-timeout`, default `30`s) | command / float | `MNEMOSYNE_MEDIA_EXTRACTOR_COMMAND` / `_TIMEOUT` | Shell-free media text/feature extractor |
| `--media-embedding-provider` | `none`\|`command` (default `none`) | `MNEMOSYNE_MEDIA_EMBEDDING_PROVIDER` | Image/audio/video embedding provider |
| `--media-embedding-command` (+`--media-embedding-timeout`, default `30`s) | command / float | `MNEMOSYNE_MEDIA_EMBEDDING_COMMAND` / `_TIMEOUT` | Shell-free media embedder (`<command> <file>`, JSON stdin) |
| `--media-embedding-dims` | int (default `1024`) | `MNEMOSYNE_MEDIA_EMBEDDING_DIMS` | Media embedding dimensionality |

### Consolidation strategy providers

Each of these five role passes is pluggable; default is `deterministic`, with a shell-free `command` alternative (`<command> <action>`, JSON stdin) plus a matching `-command` and `-timeout` (default `30`s).

| Flag (provider) | Choices / Default | Env var | Consolidation role |
|---|---|---|---|
| `--entity-resolver-provider` | `deterministic`\|`command` | `MNEMOSYNE_ENTITY_RESOLVER_PROVIDER` | `resolver` |
| `--candidate-extractor-provider` | `deterministic`\|`command` | `MNEMOSYNE_CANDIDATE_EXTRACTOR_PROVIDER` | `extractor` |
| `--summarizer-provider` | `deterministic`\|`command` | `MNEMOSYNE_SUMMARIZER_PROVIDER` | `summarizer` |
| `--lesson-distiller-provider` | `deterministic`\|`command` | `MNEMOSYNE_LESSON_DISTILLER_PROVIDER` | `lesson_distiller` |
| `--skill-inducer-provider` | `deterministic`\|`command` | `MNEMOSYNE_SKILL_INDUCER_PROVIDER` | `skill_inducer` |

### Parametric tier (LoRA / test-time-training adapters)

| Flag | Choices / Default | Env var | Purpose |
|---|---|---|---|
| `--parametric-provider` | `local`\|`command` (default `local`) | `MNEMOSYNE_PARAMETRIC_PROVIDER` | Adapter-artifact provider |
| `--parametric-command` (+`--parametric-timeout`, default `300`s) | command / float | `MNEMOSYNE_PARAMETRIC_COMMAND` / `_TIMEOUT` | Shell-free trainer (`<command> <action>`, JSON stdin) |
| `--parametric-artifact-store` | path | `MNEMOSYNE_PARAMETRIC_ARTIFACT_STORE` | Adapter artifact store |
| `--parametric-adapter-kind` | label (default `command-parametric-adapter`) | `MNEMOSYNE_PARAMETRIC_ADAPTER_KIND` | Adapter kind label |

### Signed-session identity & write authority

| Flag | Choices / Default | Env var | Purpose |
|---|---|---|---|
| `--session-token` | token | `MNEMOSYNE_SESSION_TOKEN` | Signed Mnemosyne session token binding CLI identity |
| `--session-secret` | secret | `MNEMOSYNE_SESSION_SECRET` | HMAC secret for token verification (prefer the env var) |
| `--session-keyring` | JSON / `kid=secret,…` | `MNEMOSYNE_SESSION_KEYRING` | HMAC keyring for signed session tokens |
| `--session-secret-command` (+`--session-secret-command-timeout`, default `10`s) | command / float | `MNEMOSYNE_SESSION_SECRET_COMMAND` / `_TIMEOUT` | Shell-free session-secret provider |
| `--session-key-id` | kid | `MNEMOSYNE_SESSION_KEY_ID` | Active key id when issuing keyring-backed tokens |
| `--session-revoked-key-ids` | csv | `MNEMOSYNE_SESSION_REVOKED_KEY_IDS` | Key ids to reject |
| `--session-revoked-ids` | csv | `MNEMOSYNE_SESSION_REVOKED_IDS` | Session ids to reject |

A signed session resolves to one of four write roles — **reader, agent, consolidator, operator** — and a `TrustTier` (the `0`–`5` ladder where `0` is most trusted and `3 = NORMAL` is the default floor for belief/branch writes). See **[[Configuration]]** for the complete env-var matrix and **[[Security Privacy and Provenance]]** for the trust model behind these flags.

## Commands by group

Required flags are highlighted per group; run `mneme <command> --help` for the authoritative per-command list.

### Capture & write

`capture` / `ingest` require `--tenant --user --source-type` (and `--content`; `ingest` may use `--file` instead). `--actor` is one of `user`\|`assistant`\|`tool`\|`system`\|`external` (default `user`). The `--role` on writes is one of `reader`\|`agent`\|`consolidator`\|`operator` (default `agent` for assertion/relation/preference).

| Command | Purpose |
|---|---|
| `capture` | Ingest a chat/text snippet as evidence |
| `ingest` | Ingest a file/blob/multimodal payload (`--modality text\|image\|audio\|video\|binary\|multimodal`, with externalization + signed provenance) |
| `assert` | Write an explicit assertion (subject–predicate–object) |
| `relation` | Write an explicit graph relation |
| `preference` | Record a preference; `--category format\|tone\|workflow\|tooling\|domain\|constraint` (required) |
| `source-sync` | Reconcile human source-of-record statements (default `--role operator`) |

### Retrieve & inspect

`search` / `deep-search` / `explain` require `--tenant --query`; `get` requires `--tenant --id`. `search` also accepts `--min-trust-tier` / `--max-trust-tier` / `--max-sensitivity` (sensitivity is a plain `SMALLINT`; the read ceiling defaults to `max_sensitivity=3`).

| Command | Purpose |
|---|---|
| `search` | Hybrid retrieval (fast path) |
| `deep-search` | Multi-hop retrieval (deep path) |
| `get` | Fetch evidence/projection by id/cid |
| `explain` | Retrieve and show adapters, confidence, and provenance CIDs |
| `export` | Export memory/projections for a tenant |
| `prefetch` | Anticipatory cache warm |

> A retrieval `Hit` (`models.py`) carries `provenance` (a list of supporting evidence CIDs) and a `kind` ∈ {`evidence`, `assertion`, `relation`, `preference`}. The `source_evidence_cids` field belongs to projection rows (assertions/relations/preferences), **not** to a hit.

### Graph

| Command | Purpose |
|---|---|
| `graph-neighbors` | Neighbors of an entity |
| `graph-query` | Query relations by subject/predicate/object |
| `graph-timeline` | Temporal view of an entity |
| `graph-as-of` | Bitemporal "as of T" graph query |

### Correction & belief revision

`forget` requires `--tenant --cid` and accepts `--role` (default `operator`), `--source-trust-tier` (default `0`), and `--erasure-mode tombstone_recompute\|hard_delete_legal`. The ≥2-corroborations deletion rule (`min_corroboration_for_delete`, default `2`) is the §31 RAIL-2 invariant enforced in the engine, **not** a CLI flag; a `hard_delete_legal` request is corroboration-blind. `discard` requires `--branch`.

| Command | Purpose |
|---|---|
| `propose` · `confirm` | Propose a candidate belief / confirm it |
| `correct` | Correct an existing belief |
| `supersede` | Replace a belief with a newer one |
| `forget` | Retract evidence by `--cid` (rail-bounded deletion) |
| `discard` | Discard a branch |
| `belief-revision-check` | Validate TMS/AGM belief-revision cases (ATMS labels) |

### Branching & consolidation

| Command | Purpose |
|---|---|
| `branch` · `merge` | Create a memory branch (`--name`, `--from`/`--from-branch`, free-text `--kind` default `scratch`) / merge branches (`--from-branch`, `--into` default `main`) |
| `consolidate-once` | Run one consolidation **cycle** — the full `DEFAULT_CONSOLIDATION_PASSES` pipeline (11 role passes), not a single role pass. Takes **no arguments**; the tenant comes from the global `--queue-tenant` |
| `projection-recompute-once` · `projection-recompute-enqueue` | Recompute affected projections inline / via the queue |
| `residency-policy` | Inspect/apply residency policy |

### Learning & induction

| Command | Purpose |
|---|---|
| `trajectory-log` · `trajectory-record` · `trajectory-attribute` | Log task trajectories / attribute failures |
| `lesson-induce` · `lesson-propose` · `lesson-promote` · `lesson-search` | Lesson lifecycle |
| `procedure-induce` · `procedure-propose` · `procedure-validate` · `procedure-promote` · `procedure-search` · `procedure-rollback` | Procedure lifecycle |
| `outcome-evaluate` | Evaluate an outcome |

### Parametric tier

| Command | Purpose |
|---|---|
| `parametric-propose` · `parametric-evaluate` · `parametric-rollback` | Learned promotion-boundary lifecycle (operator-gated) |
| `parametric-trainer-check` | Validate production trainer evidence |

### User profile

`profile-add` requires `--tenant --user --kind --statement`, where `--kind` is one of `identity`\|`hard_instruction`\|`explicit_preference`\|`inferred_preference`\|`situational_preference`\|`temporary_state`.

| Command | Purpose |
|---|---|
| `profile-add` · `profile-context` · `profile-get-relevant` | Build / read the user model |
| `profile-record-explicit` · `profile-propose-inference` · `profile-correct` | Explicit vs inferred profile updates |

### Working & prospective memory

The **working-memory** commands manage a tenant/session-scoped short-TTL store; the **prospective-memory** commands schedule and fire session-bound *intentions*. Scheduling and working-seed writes are session-authenticated (fail closed on the trust ceiling and write-taint); intention cancellation is owner-bound. Working items are never auto-promoted — `working-promote` runs the protected-regression `PromotionGate`. Five intention trigger types are supported: `exact_time`, `time_window`, `event`, `condition`, `dependency_completion`.

| Command | Purpose |
|---|---|
| `working-seed` · `working-query` · `working-expire` | Put a short-TTL working item / list active items / deterministically expire items |
| `working-promote` | Gated promotion of a working item into durable memory (runs the `PromotionGate`) |
| `intention-schedule` · `intention-update` · `intention-cancel` | Schedule / mutate / owner-bound-cancel a prospective intention |
| `intention-evaluate` · `intention-list` | Fire due intentions at a caller-supplied precision/recall operating point / list a tenant's intentions |

### Runtime workers & queue

| Command | Purpose |
|---|---|
| `worker-run` | Bounded, supervised job-worker loop (`--max-cycles`, `--idle-exit-after`, `--fail-on-dead`) |
| `queue-enqueue` · `queue-drain` · `queue-snapshot` | Operate the durable queue |

### Calibration, gate & policy checks

| Command | Purpose |
|---|---|
| `eval` | Run the seeded evaluation suite (`run_seed_suite`) — a quick self-test that emits per-case pass/fail |
| `calibration-tune` | Tune conformal abstention from labeled data |
| `forgetting-policy-check` | Validate demotion/rehearsal/gist-risk cases (operator-supplied via `--cases`/`--cases-json`) |
| `gate-case-add` · `gate-case-list` · `gate-suite-check` | Curate & verify the protected gate suite |
| `policy-ops-check` | Validate shadow policy variants + invariant rails |

### Identity, TLS & sessions

| Command | Purpose |
|---|---|
| `session-exchange` | Mint a signed Mnemosyne session from an OIDC token |
| `idp-jwks-live-check` | Live JWKS/token preflight (no token minted) |
| `idp-authz-policy-check` · `idp-authz-policy-rollout-check` | Validate / roll out authz policy (roles: reader, agent, consolidator, operator) |
| `tls-cert-check` · `tls-rotation-plan-check` | Certificate + rotation gates |

### Providers & hosted checks

| Command | Purpose |
|---|---|
| `provider-check` | Smoke-test all configured providers (fails closed) |
| `hosted-llm-check` | Validate hosted extractor/summarizer/etc. endpoints (requires `--hosted-llm-manifest`) |
| `provenance-trust-check` · `provenance-ops-check` | C2PA trust-root + provenance ops evidence |

### MCP transport soak

The MCP server (`mneme-mcp`) exposes four transports — a deterministic stdio JSON-RPC shim (default), official-SDK stdio (`--sdk`), official-SDK StreamableHTTP (`--sdk-streamable-http`), and hosted HTTP JSON-RPC (`--http`) — plus legacy SSE handling. These soak commands exercise them:

| Command | Purpose |
|---|---|
| `mcp-http-soak` | Hosted HTTP JSON-RPC health/contract loop |
| `mcp-streamable-http-soak` | Official-SDK StreamableHTTP transport soak |
| `mcp-sse-soak` | Legacy SSE handshake/event soak |
| `mcp-ops-check` | Validate hosted MCP runtime evidence |

### Production-operations evidence (Tier-B gates)

| Command | Purpose |
|---|---|
| `deployment-soak` | Run an allowlisted manifest of preflights (requires `--soak-manifest`, or `MNEMOSYNE_DEPLOYMENT_SOAK_MANIFEST`; shell-free). The allowlist is `DEPLOYMENT_SOAK_COMMANDS` (**29 commands**) |
| `release-audit` | Second-stage release gate over the **29-command** `PRODUCTION_RELEASE_REQUIRED_COMMANDS` (requires production-validated evidence) |
| `production-evidence-verify` | Verify retained production evidence — takes a **positional `bundle_dir`** (not `--bundle`), preferably with `--fingerprint-record` |
| `auth-ops-check` · `worker-ops-check` · `retrieval-ops-check` · `privacy-ops-check` · `consolidation-ops-check` · `multimodal-ops-check` · `tls-lifecycle-ops-check` · `ops-dashboard-check` | Subsystem-specific production-evidence bundles |
| `ops-report` | Static observability dashboard with an `ok` tripwire |

> The current `PRODUCTION_RELEASE_REQUIRED_COMMANDS` profile contains 29 commands and includes `postgres-role-check`. Treat older command-count references as historical.

> **Redaction guarantee.** The `*-ops-check`, `*-soak`, `deployment-soak`, `release-audit`, and `production-evidence-verify` commands operate on **redacted evidence bundles** — they never echo tokens, keys, queries, embeddings, or PII. They prove a *deployment* (not just the code) is correct, which is the Tier-B evidence path described in **[[Roadmap and Status]]**.

## Consolidation pipeline (what `consolidate-once` runs)

`consolidate-once` and the `consolidate_evidence` background job both execute `worker.run_once(CONSOLIDATE_EVIDENCE_JOB)`, which runs the full `DEFAULT_CONSOLIDATION_PASSES` sequence in this exact order, bounded by the mutation-rail budget and the §31 RAIL-7 cadence rail (`[5 steps, 24h]`). Only `belief_reviser` runs per-candidate (each candidate is gated by `run_job` + the promotion gate); `extractor` and `resolver` each run once over the prioritized evidence set.

```mermaid
flowchart LR
    A["replayer"] --> B["extractor"]
    B --> C["resolver"]
    C --> D["belief_reviser"]
    D --> E["skill_inducer"]
    E --> F["lesson_distiller"]
    F --> G["summarizer"]
    G --> H["forgetter"]
    H --> I["embedder"]
    I --> J["promotion_gate"]
    J --> K["user_model_updater"]
```

See **[[Memory Pipelines]]** for the role→provider defaults and **[[Background Jobs and Lifecycle]]** for the `queued → running → {complete | retry | dead}` job-queue lifecycle.

## Worked examples

```bash
# Capture + retrieve (local backend, default)
mneme capture --tenant t --user u --source-type chat --content "Prefer Postgres." --trust-tier 0
mneme search  --tenant t --query "preferred database"

# Ingest a file with a modality + provenance, then inspect adapters/CIDs
mneme ingest --tenant t --user u --source-type upload \
  --file ./notes.md --modality text --media-type text/markdown
mneme explain --tenant t --query "preferred database"

# Postgres-backed retrieval with hosted HTTP embedding/reranker (embedding service on :8000)
mneme --backend postgres \
  --embedding-provider http --embedding-url http://127.0.0.1:8000/embed \
  --reranker-provider  http --reranker-url  http://127.0.0.1:8000/rerank \
  search --tenant t --query "preferred database"

# Session-bound write (signed-session identity)
MNEMOSYNE_SESSION_SECRET="$S" mneme --session-token "$TOKEN" \
  assert --tenant t --subject Mnemosyne --predicate has --object "session-bound writes"

# Branch, then run one consolidation cycle (full 11-pass pipeline).
# consolidate-once takes the tenant from the GLOBAL --queue-tenant, never a subcommand flag.
mneme branch --name experiment --from main --tenant t
mneme --backend postgres --queue-tenant t consolidate-once

# Supervised worker loop against the durable Postgres queue
mneme --backend postgres --queue-backend postgres --queue-tenant t \
  worker-run --max-cycles 20 --idle-exit-after 2 --fail-on-dead

# Quick self-test + a Tier-B subsystem evidence bundle
mneme eval
mneme auth-ops-check
```

## Related pages

- [[Getting Started]] — install and first run
- [[Configuration]] — full flag/env-var matrix
- [[MCP Server and Tools]] — the agent-facing tool surface
- [[Memory Pipelines]] — consolidation passes and providers
- [[Engine Internals]] — `route()`, retrieval adapters, and belief revision
- [[Security Privacy and Provenance]] — roles, trust tiers, and the read ceiling
- [[Background Jobs and Lifecycle]] — queue and job kinds
- [[Roadmap and Status]] — SLOs and Tier-B evidence
