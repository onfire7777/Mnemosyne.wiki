# Data Model

The canonical schema lives in [`sql/schema.sql`](https://github.com/onfire7777/Mnemosyne/blob/main/sql/schema.sql). It defines **28 tables** plus the `mnemosyne_current_tenant()` function and is enforced per tenant by **Row-Level Security**. The dev compose image is `pgvector/pgvector:pg16`, but `postgres_engine.py` pins no server version, so the engine targets **PostgreSQL with `pgvector`** rather than a specific major. This page is the authoritative reference for every table, column, index, and access control; where the in-memory `local` backend differs from Postgres, those differences are called out explicitly.

> **How it loads.** `docker-compose.yml` runs the `pgvector/pgvector:pg16` image and bind-mounts `./sql/schema.sql` to `/docker-entrypoint-initdb.d/001-schema.sql:ro`. The PostgreSQL entrypoint executes everything in that directory **once, only on an empty data volume** (first container start). Re-running against a populated volume is a no-op; the schema is otherwise idempotent (`CREATE TABLE IF NOT EXISTS`, `ADD COLUMN IF NOT EXISTS`) so it can also be applied to a live database to bring it up to the canonical structure.

## Extensions

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;   -- gen_random_uuid() default for UUID PKs
CREATE EXTENSION IF NOT EXISTS vector;     -- pgvector: VECTOR(1024) columns + HNSW indexes
```

## Table inventory

The 28 tables group into six tiers. The ER diagram and detailed catalogue below cover the **core projection tables**; the remaining infrastructure, calibration, and memory-plane tables are documented in [Prospective & working-memory tables](#prospective--working-memory-tables) and [Infrastructure & calibration tables](#infrastructure--calibration-tables).

| Tier | Tables |
|---|---|
| Tenancy & ledger | `tenants`, `branches`, `evidence` |
| Beliefs & graph | `assertions`, `justifications`, `relations`, `graph_ppr_cache`, `contradictions`, `entities`, `entity_aliases` |
| Derived memory | `preferences`, `procedures`, `lessons`, `trajectories`, `user_latent`, `resources` |
| Working & prospective memory | `working_memory`, `intentions`, `intention_firing_receipts`, `intention_firing_receipts_v2` |
| Calibration & eval | `self_model`, `eval_cases`, `conformal_calibration` |
| Runtime & audit | `runtime_jobs`, `runtime_state`, `audit_log`, `merges`, `deletion_log` |

## Entity-relationship overview

The interesting edges are the **foreign keys that are not just `tenant_id`**: the composite `(tenant_id, branch)` FK from `evidence`/`assertions`/`relations` into `branches`, the `entity_aliases → entities` map, the two `contradictions` references into `assertions`, and `justifications → assertions`. Every table also has an implicit `tenant_id → tenants(id)` FK (omitted from the diagram for clarity).

> **FK directions worth noting.** The only DB-enforced justification FK is `justifications.assertion_id → assertions(id) ON DELETE CASCADE` (one assertion, many justification rows pointing back at it). The `assertions.justification_id` column is a plain UUID with **no** foreign key. Likewise, `branches.head` (a BYTEA commit pointer) is unrelated to the `(tenant_id, branch)` FK — `evidence`/`assertions`/`relations` are *scoped to* a branch, they do not point at its head.

```mermaid
erDiagram
    tenants ||--o{ branches : "owns"
    branches ||--o{ evidence : "scopes"
    branches ||--o{ assertions : "scopes"
    branches ||--o{ relations : "scopes"
    entities ||--o{ entity_aliases : "aliased by"
    assertions ||--o{ contradictions : "side a"
    assertions ||--o{ contradictions : "side b"
    justifications }o--|| assertions : "assertion_id FK"

    tenants {
        uuid id PK "gen_random_uuid()"
        text name UK
    }
    branches {
        uuid tenant_id "PK, FK"
        text name PK "default 'main'"
        text from_branch
        text kind "default 'scratch' (free text)"
        bytea head "commit pointer"
    }
    evidence {
        uuid tenant_id "PK, FK"
        text branch "PK, FK (default 'main')"
        bytea cid PK "content address"
        uuid user_id "NOT NULL"
        text actor "user|assistant|tool|system|external"
        text source_type "NOT NULL"
        text content "nullable"
        text content_pointer "externalized payload"
        smallint trust_tier "0 = most trusted"
        smallint sensitivity "default 0"
        vector embedding "VECTOR(1024), HNSW cosine"
        bool erased "tombstone flag"
    }
    assertions {
        uuid id PK
        text subject
        text predicate
        text object
        real confidence "0..1"
        real calibrated_confidence "0..1, nullable"
        real salience "default 0.5"
        timestamptz valid_from "valid-time"
        timestamptz valid_to "CHECK > valid_from"
        text status "candidate|active|superseded|contested|quarantined|retracted"
        uuid justification_id "plain UUID, no FK"
        bytea source_evidence_cids "BYTEA[]"
    }
    relations {
        uuid id PK
        text source
        text predicate
        text target
        real confidence
        timestamptz valid_from
        timestamptz valid_to "CHECK > valid_from"
        text status "active|superseded|retracted"
    }
    entities {
        uuid id PK
        text canonical "UNIQUE per tenant"
        text type "default 'unknown'"
        real salience "default 0.5"
        vector embedding "VECTOR(1024)"
    }
```

## Core table catalogue

### tenants
| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK | `DEFAULT gen_random_uuid()` |
| `name` | TEXT | `NOT NULL UNIQUE` |
| `created_at` | TIMESTAMPTZ | `DEFAULT now()` |

Multi-tenant isolation root. Every other tenant-scoped table references `tenants(id) ON DELETE CASCADE`. The `tenants` registry itself has no `tenant_id` column and therefore no RLS policy; every *other* table is RLS-protected.

### branches
Git-like branchable memory ledger, one row per branch.

| Column | Type | Notes |
|---|---|---|
| `tenant_id`, `name` | UUID, TEXT | **PK `(tenant_id, name)`**; `name` defaults to `'main'` |
| `from_branch` | TEXT | parent branch, nullable |
| `kind` | TEXT | `DEFAULT 'scratch'` — **free text, no CHECK** (`'scratch'`/`'merge'`/`'canary'` is a convention, not an enforced enum; the §31 promotion gate creates `'canary'` branches) |
| `head` | BYTEA | commit pointer |
| `created_at` | TIMESTAMPTZ | `DEFAULT now()` |

### evidence — the backbone
Content-addressed, append-only raw log. The primary key is the **content address**, which is what makes the store deduplicating and tamper-evident.

| Column | Type | Constraint / default | Meaning |
|---|---|---|---|
| `cid` | BYTEA | part of PK | SHA-256 content address (see [Content addressing](#content-addressing)) |
| `branch` | TEXT | part of PK, `DEFAULT 'main'` | branch this evidence lives on |
| `tenant_id` | UUID | part of PK, FK→`tenants` | owning tenant |
| `user_id` | UUID | **NOT NULL** | originating user |
| `session_id` | UUID | nullable | originating session |
| `actor` | TEXT | `CHECK IN ('user','assistant','tool','system','external')` | who produced it |
| `source_type` | TEXT | **NOT NULL** | provenance class |
| `source_identity` | TEXT | nullable | source identifier |
| `content` | TEXT | nullable | inline payload |
| `content_pointer` | TEXT | nullable | pointer to externalized payload |
| `modality` | TEXT | `DEFAULT 'text'` | text/image/audio/video/binary/multimodal |
| `metadata` | JSONB | `DEFAULT '{}'` | free metadata |
| `trust_tier` | SMALLINT | `DEFAULT 0` | **0 = most trusted**, higher = less trusted/external |
| `capability_tags` | TEXT[] | `DEFAULT '{}'` | write-capability tags |
| `sensitivity` | SMALLINT | `DEFAULT 0` | read ceiling (higher = more sensitive) |
| `signed_provenance` | JSONB | nullable | C2PA / signed-provenance attestation |
| `access_policy` | JSONB | `DEFAULT '{}'` | fine-grained allow rules |
| `embedding` | VECTOR(1024) | nullable | dense embedding |
| `erased` | BOOLEAN | `DEFAULT false` | right-to-be-forgotten tombstone marker |
| `created_at` | TIMESTAMPTZ | `DEFAULT now()` | ingest time |

**PK** `(tenant_id, branch, cid)`. **Composite FK** `(tenant_id, branch) → branches(tenant_id, name)`. **Index** `evidence_embedding_hnsw` (HNSW, cosine).

### assertions
Bitemporal subject-predicate-object beliefs — the core of the belief-revision engine. Carries the calibration and activation columns that back the calibration/lifecycle SLOs.

| Column | Type | Constraint / default | Meaning |
|---|---|---|---|
| `id` | UUID PK | `gen_random_uuid()` | |
| `tenant_id` / `user_id` / `branch` | UUID / UUID / TEXT | FK→`tenants`; `branch DEFAULT 'main'` | scope |
| `subject`, `predicate`, `object` | TEXT | NOT NULL | the belief triple |
| `scope` | JSONB | `DEFAULT '{}'` | applicability scope |
| `confidence` | REAL | `CHECK 0..1` | raw confidence |
| `calibration` | JSONB | `DEFAULT '{}'` | calibration state blob |
| `calibrated_confidence` | REAL | `CHECK NULL or 0..1` | post-calibration confidence |
| `salience` | REAL | `DEFAULT 0.5` | activation salience |
| `valid_from` / `valid_to` | TIMESTAMPTZ | `valid_from DEFAULT now()`; `CHECK (valid_to IS NULL OR valid_to > valid_from)` | **valid-time** interval |
| `transaction_time` / `recorded_time` | TIMESTAMPTZ | `DEFAULT now()` | **transaction-time** |
| `expired_at` | TIMESTAMPTZ | nullable | logical expiry |
| `justification_id` | UUID | nullable | pointer to `justifications.id` (**no FK**) |
| `source_evidence_cids` | BYTEA[] | `DEFAULT '{}'` | citing evidence CIDs |
| `status` | TEXT | `DEFAULT 'candidate'`, `CHECK IN ('candidate','active','superseded','contested','quarantined','retracted')` | belief status |
| `version` / `superseded_by` | INT / UUID | `version DEFAULT 1` | revision chain |
| `trust_tier` / `sensitivity` | SMALLINT | `DEFAULT 0` | projection-level access controls |
| `access_policy` | JSONB | `DEFAULT '{}'` | fine-grained allow rules |
| `embedding` | VECTOR(1024) | nullable | dense embedding |
| `lexeme` | TSVECTOR | nullable | native Postgres FTS column |
| `last_accessed` / `access_count` | TIMESTAMPTZ / INT | `access_count DEFAULT 0` | activation telemetry |

**Indexes:** `assertions_embedding_hnsw` (HNSW cosine on `embedding`), `assertions_lexeme_gin` (GIN on `lexeme` — backs lexical FTS), `assertions_current` (`tenant_id, subject, predicate, branch, status, valid_from DESC` — current-belief lookup).

> The six `status` values are a **CHECK set, not a linear sequence.** Transitions between them are decided by the belief-revision core (see [[Engine Internals]]); there is no implied `candidate → … → retracted` ordering.

### justifications
Belief-support / dependency records — the structure that `assertions.justification_id` points at, and the enforced `assertion_id` FK pointing back.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK | |
| `tenant_id` | UUID | FK→`tenants` |
| `assertion_id` | UUID | FK→`assertions(id) ON DELETE CASCADE`, nullable — **the only enforced justification↔assertion FK** |
| `evidence_cids` | BYTEA[] | `DEFAULT '{}'` |
| `rule` | TEXT | nullable inference rule |
| `dependency_ids` | UUID[] | `DEFAULT '{}'` — dependency edges walked by the ATMS label |
| `kind` | TEXT | `DEFAULT 'support'` (`support`/`assumption`) |
| `label` | JSONB | `DEFAULT '{}'` — backs the ATMS in/out label (`belief.py: atms_label`) |
| `hypothesis_prob` | REAL | `CHECK NULL or 0..1` |

### entities & entity_aliases
| `entities` column | Type | Notes |
|---|---|---|
| `id` | UUID PK | |
| `tenant_id` | UUID | FK→`tenants` |
| `canonical` | TEXT | NOT NULL; **UNIQUE per tenant** via `entities_tenant_canonical_unique (tenant_id, canonical)` |
| `type` | TEXT | `DEFAULT 'unknown'` |
| `summary` | TEXT | nullable |
| `salience` | REAL | `DEFAULT 0.5` |
| `embedding` | VECTOR(1024) | nullable |
| `source_evidence_cids` | BYTEA[] | `DEFAULT '{}'` |
| `access_policy` | JSONB | `DEFAULT '{}'` |
| `updated_at` | TIMESTAMPTZ | `DEFAULT now()` |

`entity_aliases` maps an alias string to an entity: PK `(tenant_id, alias)`, `entity_id` FK→`entities(id) ON DELETE CASCADE`.

### relations & graph_ppr_cache
Typed graph edges `source —predicate→ target`.

| `relations` column | Type | Notes |
|---|---|---|
| `id` | UUID PK | |
| `tenant_id` / `branch` | UUID / TEXT | FK; `branch DEFAULT 'main'` |
| `source`, `predicate`, `target` | TEXT | NOT NULL |
| `confidence` | REAL | `DEFAULT 0.7`, `CHECK 0..1` |
| `weight` | REAL | `DEFAULT 1.0` — PPR edge weight |
| `valid_from` / `valid_to` | TIMESTAMPTZ | `CHECK (valid_to IS NULL OR valid_to > valid_from)` |
| `recorded_at` / `expired_at` | TIMESTAMPTZ | bitemporal transaction-time |
| `justification_id` | UUID | belief-core link |
| `status` | TEXT | `DEFAULT 'active'`, `CHECK IN ('active','superseded','retracted')` |
| `source_evidence_cids` | BYTEA[] | `DEFAULT '{}'` |
| `access_policy` | JSONB | `DEFAULT '{}'` |

`graph_ppr_cache` memoizes Personalized PageRank results for the graph retriever: PK `(tenant_id, branch, seed_hash, as_of_key)`, plus `as_of`, `relation_fingerprint` (invalidation key), `cache_depth` (`CHECK >= 0`), `hits` JSONB, `refreshed_at`. Composite FK `(tenant_id, branch) → branches`.

### contradictions
Detected logical conflicts between two assertions. The conflicting beliefs are referenced by the columns **`a`** and **`b`** (not `assertion_id_a`/`assertion_id_b`); the resolution is a single TEXT column.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK | |
| `tenant_id` | UUID | FK→`tenants` |
| `a` | UUID | FK→`assertions(id) ON DELETE CASCADE` |
| `b` | UUID | FK→`assertions(id) ON DELETE CASCADE` |
| `detected_at` | TIMESTAMPTZ | `DEFAULT now()` |
| `status` | TEXT | `DEFAULT 'open'` |
| `resolution` | TEXT | nullable |

### preferences
Time-bound user/domain preferences.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK | |
| `tenant_id` / `user_id` | UUID | `user_id NOT NULL` |
| `category` | TEXT | `CHECK IN ('format','tone','workflow','tooling','domain','constraint')` |
| `statement` | TEXT | NOT NULL |
| `scope` | JSONB | `DEFAULT '{}'` |
| `confidence` | REAL | `DEFAULT 0.7`, `CHECK 0..1` |
| `explicit` | BOOLEAN | `DEFAULT false` |
| `exceptions` | JSONB | `DEFAULT '{}'` |
| `source_evidence_cids` | BYTEA[] | `DEFAULT '{}'` |
| `access_policy` | JSONB | `DEFAULT '{}'` |
| `valid_from` / `valid_to` | TIMESTAMPTZ | valid-time (**no** `> valid_from` CHECK) |
| `status` / `superseded_by` | TEXT / UUID | `status DEFAULT 'active'` |

### procedures
Learned executable workflows. The workflow body lives in `body`/`signature` — there are **no** `steps`/`preconditions`/`postconditions` columns.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK | |
| `tenant_id` | UUID | FK→`tenants` |
| `kind`, `name`, `body` | TEXT | all NOT NULL |
| `signature` | JSONB | `DEFAULT '{}'` — typed I/O signature |
| `embedding` | VECTOR(1024) | nullable |
| `status` | TEXT | `DEFAULT 'candidate'` |
| `version` / `superseded_by` | INT / UUID | revision chain |
| `success_rate` / `n_trials` | REAL / INT | validation stats; `n_trials DEFAULT 0` |
| `validated_by` | UUID | nullable |
| `source_evidence_cids` | BYTEA[] | `DEFAULT '{}'` |

### lessons
Extracted rules / generalizations. **No bitemporal columns** — lessons do not carry `valid_from`/`valid_to`.

| Column | Type | Notes |
|---|---|---|
| `id` | UUID PK | |
| `tenant_id` / `user_id` | UUID | |
| `lesson_type` | TEXT | NOT NULL |
| `failure_signature` | TEXT | nullable |
| `content` | TEXT | NOT NULL |
| `votes` | INT | `DEFAULT 2` |
| `status` | TEXT | `DEFAULT 'candidate'` |
| `source_evidence_cids` | BYTEA[] | `DEFAULT '{}'` |
| `embedding` | VECTOR(1024) | nullable |

### trajectories & user_latent
`trajectories` records task execution paths for learning/replay: `id`, `tenant_id`, `user_id`, `session_id`, `task` (NOT NULL), `steps` JSONB, `outcome`, `reward` REAL, `memory_version` BYTEA, `created_at`.

`user_latent` is the compressed user-model embedding: PK `(tenant_id, user_id)`, `embedding VECTOR(1024)`, `summary`, `updated_at`.

## Prospective & working-memory tables

Two authenticated short-horizon memory planes — merged across the **Local, Postgres, and Sqlite** engines behind the shared `MemoryEngine` contract — add four tables. See [[Engine Internals]] and [[Memory Pipelines]] for the contract and routing.

### intentions
Prospective-memory records: scheduled, session-bound, recurring **intentions** that fire when their trigger is due. PK `(tenant_id, intention_id)`.

| Column | Type | Notes |
|---|---|---|
| `tenant_id` | UUID | FK→`tenants ON DELETE CASCADE`; part of PK |
| `intention_id` | TEXT | part of PK |
| `user_id` / `external_user_id` | UUID / TEXT | owning principal |
| `agent_id` | TEXT | scheduling agent |
| `trigger_type` | TEXT | `CHECK IN ('exact_time','time_window','event','condition','dependency_completion')` |
| `trigger_expression` | JSONB | NOT NULL — the trigger definition |
| `action` | JSONB | `DEFAULT '{}'` — the fired action payload |
| `due_at` | TIMESTAMPTZ | NOT NULL — firing deadline / watermark |
| `status` | TEXT | `DEFAULT 'scheduled'`, `CHECK IN ('scheduled','cancelled','fired')` |
| `priority` | TEXT | `DEFAULT 'normal'` |
| `dependencies` | TEXT[] | `DEFAULT '{}'` — dependency-completion inputs |
| `reschedule_history` | JSONB | `DEFAULT '[]'` |
| `cancellation_state` | JSONB | nullable — owner-bound cancellation record |
| `evidence_ids` | BYTEA[] | `DEFAULT '{}'` — must be non-empty, unique, and live to schedule |
| `session_id` | TEXT | nullable — binds the intention to a session |
| `recurrence_policy` | JSONB | `DEFAULT '{"type":"none"}'` |
| `recurrence_state` | JSONB | `DEFAULT '{"occurrence":0}'` — occurrence watermark |
| `created_at` | TIMESTAMPTZ | `DEFAULT now()` |

Firing is idempotent per occurrence: **`intention_firing_receipts`** (PK `(tenant_id, intention_id, operation)`, `operation CHECK = 'fire'`) and the occurrence-aware **`intention_firing_receipts_v2`** (PK adds `occurrence INTEGER CHECK >= 0`) each persist a `canonical_event_id`, so a re-evaluated intention never double-fires.

### working_memory
Tenant/session/item-scoped **short-TTL** store for in-flight task context. PK `(tenant_id, session_id, item_id)`.

| Column | Type | Notes |
|---|---|---|
| `tenant_id` | UUID | FK→`tenants ON DELETE CASCADE`; part of PK |
| `session_id` / `external_session_id` | UUID / TEXT | session scope; `session_id` part of PK |
| `item_id` | TEXT | part of PK |
| `user_id` / `external_user_id` / `agent_id` | UUID / TEXT / TEXT | owning principal |
| `kind` / `task_id` | TEXT | classification + task binding |
| `content` | TEXT | NOT NULL — the working payload |
| `created_at` / `expires_at` | TIMESTAMPTZ | NOT NULL; `CHECK (expires_at > created_at)` and `CHECK (expires_at <= created_at + interval '24 hours')` — TTL in `(0, 24 h]` |
| `trust_tier` | SMALLINT | `DEFAULT 0`, `CHECK 0..5` |
| `capability_tags` | TEXT[] | `DEFAULT '{}'` |
| `sensitivity` | SMALLINT | `DEFAULT 0`, `CHECK >= 0` |
| `status` | TEXT | `DEFAULT 'active'`, `CHECK IN ('active','expired')` |
| `expired_at` | TIMESTAMPTZ | nullable — set on deterministic expiry |
| `evidence_ids` | BYTEA[] | `DEFAULT '{}'` — active items must cite live evidence (`cardinality > 0`) |
| `access_policy` / `metadata` | JSONB | `DEFAULT '{}'`, each `CHECK jsonb_typeof = 'object'` |

A lifecycle CHECK ties the two states together: `active` items must have `expired_at IS NULL` and at least one evidence id, while `expired` items must carry an `expired_at`. Working content is **never** promoted to durable memory implicitly — only an explicit `PromotionGate` (`working_promote`) can do so.

## Infrastructure & calibration tables

| Table | PK | Key columns | Purpose |
|---|---|---|---|
| **self_model** | `id` BIGSERIAL | `tenant_id`, `metric`, `policy_version`, `value` REAL, `metric_window` TSTZRANGE | Engine **metric time-series** (one row per metric/window) — not a JSONB blob |
| **eval_cases** | `id` UUID | `origin`, `signature`, `query`, `expected` JSONB, `tier` (`DEFAULT 'smoke'`), **`protected` BOOLEAN** (`DEFAULT false`) | Protected-regression eval corpus; `protected` powers the §31 promotion gate |
| **conformal_calibration** | `(tenant_id, memory_type)` | `scores` REAL[], `target_coverage` REAL, `updated_at` | Per-memory-type conformal scores backing the ECE / calibration SLO |
| **resources** | `id` UUID | `kind`, `uri`, `version`, `content_hash` BYTEA, `metadata` JSONB, `access_policy` JSONB | External resource registry |
| **merges** | `id` UUID | `frm`, `into_`, `report` JSONB, `at` | Branch-merge reports |
| **deletion_log** | `id` BIGSERIAL | `evidence_cid` BYTEA, `requested_by`, `propagated` JSONB, `at` | Right-to-be-forgotten propagation log |
| **audit_log** | `id` BIGSERIAL | `tenant_id` (**nullable**), `actor`, **`op`** NOT NULL, `target_id` UUID, `trust_tier`, `capability_tags` TEXT[], `diff` JSONB, `at` | Immutable mutation trail — the action column is `op`; subject is a single `target_id` |
| **runtime_jobs** | `id` UUID | `kind`, `payload` JSONB, `status`, `attempts`, `max_attempts`, `last_error`, `result` JSONB | Durable async job queue |
| **runtime_state** | `(tenant_id, key)` | `payload` JSONB, `updated_at` | Durable runtime key-value state |

`runtime_jobs` constraints are **DB-enforced**: `status CHECK IN ('queued','running','retry','complete','dead')` (`DEFAULT 'queued'`), `attempts CHECK (attempts >= 0)` (`DEFAULT 0`), `max_attempts CHECK (max_attempts > 0)` (`DEFAULT 3`). Index `runtime_jobs_tenant_status_kind_idx (tenant_id, status, kind, created_at)` serves the queue poller. The job `kind`s and queue state machine are documented in [[Background Jobs and Lifecycle]].

> **Durable state lives in these tables only.** `postgres_runtime_state.py` *creates* just the `runtime_state` table and reads/writes the existing `runtime_jobs`, `eval_cases`, `preferences`, `trajectories`, `lessons`, `procedures`, and `user_latent` tables. There are no `mnemosyne_queue_jobs` / `mnemosyne_lifecycle_state` / `mnemosyne_calibration_sets` / `mnemosyne_self_model_records` / `mnemosyne_observability_counters` tables.

## Cross-cutting design properties

### Content addressing
`evidence.cid` is computed by `ids.content_cid(content, metadata)` (`src/mnemosyne/ids.py`):

```python
def content_cid(content: str, metadata: dict[str, Any] | None = None) -> str:
    payload = {"content": content, "metadata": metadata or {}}
    return hashlib.sha256(canonical_json(payload).encode("utf-8")).hexdigest()
```

The function **internally** wraps `content` plus `metadata` into a payload and **SHA-256**s its `canonical_json` (`canonical_json` is *not* applied by the caller). The append path (`engine.py`) passes `ev.content` plus a **specific metadata subset** — `{tenant_id, source_type, content_pointer, modality}` — so the address depends on content **and that subset only**, not on the full evidence row. `ids.bytes_cid(data)` is the raw-bytes SHA-256 variant for binary payloads. This gives:

- **Deduplication** — identical `(content, metadata-subset)` yields the same CID, so re-appending is a `noop_dedup` (a previously-erased row blocks the replay instead).
- **Tamper evidence** — any change to the addressed fields changes the CID.
- **Traceability** — every projection carries `source_evidence_cids[]`, so a belief is always traceable to the exact evidence that produced it.

> **CID vs embedding — two different hashes.** The CID is **SHA-256** (content addressing). The local fallback *embedding* is **BLAKE2b** (`text.hashing_embedding`, default `dims=256`, retrieval fallback also 256-d). Keep them distinct: SHA-256 addresses content; BLAKE2b feature-hashes tokens into the offline embedding when no embedding provider is configured. `VECTOR(1024)` is the schema/production embedding dimension, not the local-fallback default.

> **BYTEA ↔ hex parity.** CIDs and `source_evidence_cids` are stored as **`BYTEA`/`BYTEA[]`** in Postgres but as hex **`str`** / `list[str]` in the Python models (`cid: str | None`, `source_evidence_cids: list[str]`). The row↔model converters do the hex-encode/decode; anyone touching that boundary must preserve it for backend parity.

### Bitemporality
`valid_from`/`valid_to` valid-time columns exist on **`assertions`**, **`relations`**, and **`preferences`** (not `lessons`). The `CHECK (valid_to IS NULL OR valid_to > valid_from)` constraint is present on **`assertions` and `relations` only**; `preferences` has the columns but no such CHECK. `assertions` additionally carries a transaction-time triplet (`transaction_time`, `recorded_time`, `expired_at`). This supports **time-travel queries** — "what did memory believe *as of* T" — via `graph-as-of` and the engine's `as_of()` path.

### Vectors & hybrid search
`VECTOR(1024)` columns appear on `evidence`, `assertions`, `entities`, `procedures`, `lessons`, and `user_latent`. Retrieval fuses three channels:

| Channel | Backing |
|---|---|
| Vector ANN | HNSW (`vector_cosine_ops`) on `evidence.embedding` and `assertions.embedding` |
| Lexical FTS | native Postgres FTS over `assertions.lexeme` (TSVECTOR) via the GIN index `assertions_lexeme_gin` (or a pluggable BM25 retriever, e.g. ParadeDB) |
| Graph | recursive Personalized PageRank over `relations`, memoized in `graph_ppr_cache` (or a pluggable graph retriever, e.g. Apache AGE) |

```sql
CREATE INDEX IF NOT EXISTS evidence_embedding_hnsw   ON evidence   USING hnsw (embedding vector_cosine_ops);
CREATE INDEX IF NOT EXISTS assertions_embedding_hnsw ON assertions USING hnsw (embedding vector_cosine_ops);
CREATE INDEX IF NOT EXISTS assertions_lexeme_gin     ON assertions USING gin  (lexeme);
```

When no embedding provider is configured, both backends fall back to the deterministic 256-d BLAKE2b feature-hash embedding, keeping `local` and Postgres byte-identical. See [[Memory Pipelines]] for the fusion and reranking logic, and [[Engine Internals]] for `route()`/`RoutePlan` (both defined in `engine.py`).

### Trust, sensitivity & access
`evidence`, `assertions`, and `relations` each carry projection-level access controls (`assertions` also has `scope`; `preferences` has `confidence`/`scope`):

- `trust_tier` (SMALLINT) — a named **0–5 IntEnum ladder** (`security.TrustTier`): **0 = `DIRECT_USER`/`USER_AUTHORED`/`OPERATOR` (most trusted)**, 1 `VERIFIED`, 2 `AUTHENTICATED`, 3 `NORMAL` (default), 4 `LOW`, 5 `UNTRUSTED_EXTERNAL`/`UNTRUSTED` (least). Belief and branch writes require **≥ `NORMAL` (3)**; the tier is monotonic per §31 Rail 4.
- `sensitivity` (plain SMALLINT, `DEFAULT 0`; higher = more sensitive) — enforced as a **read ceiling** per role, defaulting to `policy.max_sensitivity = 3`.
- `capability_tags[]` — write-capability tags.
- `access_policy` (JSONB) — fine-grained allow rules (tenants, roles, residencies).

Reads are gated by the **engine read path** (read-side confidentiality): it filters by `policy.max_sensitivity` and runs `security.sanitize_retrieved_text` so retrieved text is treated as data, not instructions. (The §25 anti-degradation `guard.py` is a separate evaluation/promotion guard, not a read-side filter.) The write-gate roles are **reader / agent / consolidator / operator**. See [[Security Privacy and Provenance]] for enforcement detail.

### Erasure (right-to-be-forgotten)
`evidence.erased` is a **tombstone marker**: the row stays for ledger integrity, but its content is treated as unavailable and a re-append of the same CID is blocked rather than replayed. `privacy.py` classifies erasure into exactly two modes via the `ErasureMode` enum — **`TOMBSTONE_RECOMPUTE`** (default) and **`HARD_DELETE_LEGAL`** (`classify_privacy(..., legal_erasure=True)`). The actual crypto-shred mechanics live in the object-key/storage layer (`storage.shred()` returns a `crypto_shredded` flag) and the `deletion_log` table records propagation, not `privacy.py`. See [[Security Privacy and Provenance]].

**Signed deletion manifest.** Hard-delete and erasure also emit a signed **deletion manifest** — a JSON document under the versioned schema **`mnemosyne.deletion_manifest.v1`** (`src/mnemosyne/deletion_manifest.py`), *not* a table. It enumerates every custody **surface** that must be swept (e.g. `postgres`, `sqlite`, `object_storage`, `lexical_index`, `intentions`, `journal`, `queue`, `backups`, `kms`, `manifest_store`, `cache:*`, …) with per-surface verification state, plus a `policy` (`required_surfaces`), a `fence` (generation / ledger position), and a `summary` (expected / visited / verified / failed / complete). Verification is **fail-closed**: the verifier signs the manifest and refuses to report completion unless every declared required surface is verified swept, and it echoes only vocabulary field names in errors so custody data never leaks. The resumable saga and receipts live in `deletion.py` (`DeletionCoordinator` + resumable `SQLiteDeletionLedger`). See [[Security Privacy and Provenance]].

### Row-Level Security
Every **tenant-scoped** table (all 27 tables other than the `tenants` registry itself (which has no `tenant_id` column and therefore no RLS)) runs **both** `ENABLE ROW LEVEL SECURITY` and `FORCE ROW LEVEL SECURITY`, so the policy applies even to the **table owner** (not just non-owner roles). The standard policy is:

```sql
USING      (tenant_id = mnemosyne_current_tenant())   -- reads
WITH CHECK (tenant_id = mnemosyne_current_tenant())   -- writes
```

`audit_log` is the one exception — its `tenant_id` is **nullable** and its policy also admits `tenant_id IS NULL` (system-level audit rows):

```sql
USING      (tenant_id IS NULL OR tenant_id = mnemosyne_current_tenant())
WITH CHECK (tenant_id IS NULL OR tenant_id = mnemosyne_current_tenant())
```

The tenant is read from a GUC, **per-transaction** (`SET LOCAL` semantics): `PostgresEngine` calls `set_config('mnemosyne.tenant_id', <id>, true)` (the `true` = `is_local`) at the start of each transaction, and `mnemosyne_current_tenant()` reads it via `nullif(current_setting('mnemosyne.tenant_id', true), '')::uuid`. Cross-tenant access is therefore impossible even on a shared connection pool.

## Mapping to in-memory dataclasses

The `local` backend mirrors this schema with `@dataclass(slots=True)` records in `src/mnemosyne/models.py`. Parity tests (`tests/test_parity_*.py`, `tests/test_shared_engine_contract.py`) assert the `local` and Postgres backends return identical results for the same operations.

| Dataclass | Mirrors table | Notes |
|---|---|---|
| `Evidence` | `evidence` | `cid: str \| None`; hex CID |
| `Assertion` | `assertions` | bitemporal + calibration fields |
| `Relation` | `relations` | |
| `Preference` | `preferences` | |
| `Resource` | `resources` | |
| `Justification` | `justifications` | `kind: 'support' \| 'assumption'` |
| `Contradiction` | `contradictions` | fields `a`, `b`, `status`, `resolution`, `detected_at` |
| `Hit`, `RetrievalResult` | (retrieval DTOs) | not table-backed; see below |
| `MergeReport` | `merges.report` payload | branch-merge summary |
| `BeliefRevisionReport` | (engine output) | not table-backed |

A retrieval `Hit` carries `kind: Literal["evidence", "assertion", "relation", "preference"]` and a `provenance: list[str]` of supporting evidence CIDs — **not** a `source_evidence_cids` field. (The projection rows themselves — `Assertion`/`Relation`/`Preference` — separately carry `source_evidence_cids`.) `Actor`, `AssertionStatus`, and `BeliefOperation` are `Literal` type aliases that mirror the corresponding CHECK sets.

## Related pages

- [[Architecture Overview]] — where the schema sits in the system
- [[Engine Internals]] — belief revision, status transitions, `route()`/`RoutePlan`, `as_of()`
- [[Memory Pipelines]] — hybrid retrieval and consolidation over these tables
- [[Security Privacy and Provenance]] — RLS, trust/sensitivity, the read path, erasure
- [[Background Jobs and Lifecycle]] — `runtime_jobs` queue and job kinds
- [[Calibration and Evaluation]] — `self_model`, `eval_cases`, `conformal_calibration`
- [[Deployment and Infrastructure]] — Postgres image and schema bootstrap
- [[Glossary]] — ATMS, CID, trust tier, sensitivity, RLS