# Data Model

The canonical schema lives in [`sql/schema.sql`](https://github.com/onfire7777/Mnemosyne/blob/main/sql/schema.sql) and is auto-loaded into Postgres on first container start. It targets **PostgreSQL 16** with two extensions:

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;   -- gen_random_uuid(), crypto
CREATE EXTENSION IF NOT EXISTS vector;     -- pgvector: VECTOR(1024) + HNSW
```

Every tenant-scoped table is protected by **Row-Level Security** keyed on a per-connection setting (`mnemosyne.tenant_id`, read by the `mnemosyne_current_tenant()` SQL function), so a connection can only ever see and write its own tenant's rows.

## Entity-relationship overview

```mermaid
erDiagram
    tenants ||--o{ branches : owns
    tenants ||--o{ evidence : owns
    branches ||--o{ evidence : contains
    tenants ||--o{ entities : owns
    entities ||--o{ entity_aliases : "aliased by"
    tenants ||--o{ relations : owns
    tenants ||--o{ assertions : owns
    tenants ||--o{ preferences : owns
    tenants ||--o{ contradictions : owns
    tenants ||--o{ procedures : owns
    tenants ||--o{ lessons : owns
    tenants ||--o{ trajectories : owns
    tenants ||--o{ user_latent : owns
    tenants ||--o{ self_model : owns
    tenants ||--o{ runtime_jobs : owns
    tenants ||--o{ runtime_state : owns
    tenants ||--o{ audit_log : owns

    tenants {
        uuid id PK
        text name UK
    }
    branches {
        uuid tenant_id PK_FK
        text name PK
        text from_branch
        text kind "scratch|merge"
        bytea head "commit pointer"
    }
    evidence {
        uuid tenant_id PK_FK
        text branch PK_FK
        bytea cid PK "content address"
        text actor "user|assistant|tool|system|external"
        text content
        text content_pointer "externalized payload"
        smallint trust_tier "0=most trusted"
        smallint sensitivity "0=public..4=secret"
        text_arr capability_tags
        jsonb signed_provenance
        jsonb access_policy
        vector embedding "1024 · HNSW cosine"
        bool erased "crypto-shred flag"
    }
    assertions {
        uuid id PK
        text subject
        text predicate
        text object
        real confidence "0..1"
        timestamptz valid_from "bitemporal"
        timestamptz valid_to
        text status "candidate|active|superseded|contested|quarantined"
        text_arr source_evidence_cids
    }
    relations {
        uuid id PK
        text source
        text predicate
        text target
        real confidence
        text status "active|superseded|retracted"
    }
    entities {
        uuid id PK
        text canonical
        real salience
        vector embedding "1024"
    }
```

## Table catalogue

| Table | Purpose | Key columns |
|---|---|---|
| **tenants** | Multi-tenant isolation root | `id` (UUID PK), `name` (unique) |
| **branches** | Branchable memory ledger per tenant (git-like) | PK `(tenant_id, name)`, `from_branch`, `kind` (`scratch`/`merge`), `head` (commit pointer) |
| **evidence** | **The backbone** — content-addressed, append-only raw log | PK `(tenant_id, branch, cid)`, `actor`, `source_type`, `content`/`content_pointer`, `modality`, `trust_tier`, `sensitivity`, `capability_tags[]`, `signed_provenance`, `access_policy`, `embedding VECTOR(1024)`, `erased` |
| **entities** | Canonical entities resolved from evidence | `canonical`, `type`, `salience`, `embedding`, `source_evidence_cids[]` |
| **entity_aliases** | alias-string → canonical entity map | PK `(tenant_id, alias)` → `entity_id` |
| **relations** | Typed graph edges (`source —predicate→ target`) | `confidence`, `valid_from`/`valid_to`, `status`, `source_evidence_cids[]` |
| **assertions** | Bitemporal belief statements (subject-predicate-object) | `confidence`, `valid_from`/`valid_to`, `status`, `justification_id`, `source_evidence_cids[]`, optional `embedding` |
| **preferences** | Time-bound user/domain preferences | `category` (format/tone/workflow/tooling/domain/constraint), `statement`, `scope`, `explicit`, `exceptions`, `superseded_by` |
| **contradictions** | Detected logical conflicts between beliefs | `assertion_id_a`, `assertion_id_b`, `kind`, `severity`, `resolution_evidence_cids[]`, `status` |
| **procedures** | Learned executable workflows | `steps` (JSONB), `preconditions`, `postconditions`, `confidence`, `status` |
| **lessons** | Extracted rules / generalizations | `statement`, `applicability_scope`, `confidence`, `valid_from`/`valid_to` |
| **trajectories** | Task execution paths for learning & replay | `task`, `steps`, `outcome`, `reward`, `memory_version` |
| **user_latent** | Compressed user-model embedding | PK `(tenant_id, user_id)`, `embedding`, `summary` |
| **self_model** | Engine self-model + calibration state | `schema_version`, `calibration` (JSONB) |
| **runtime_jobs** | Durable async job queue rows | `kind`, `payload`, `status` (queued/running/retry/complete/dead), `attempts`, `max_attempts`, `last_error`, `result` |
| **runtime_state** | Ephemeral runtime key-value state | PK `(tenant_id, key)`, `payload` |
| **audit_log** | Immutable mutation trail | `action`, `resource_type`, `resource_id`, `diff`, `trust_tier`, `capability_tags[]`, `at` |

## Cross-cutting design properties

### Content addressing
`evidence.cid = content_cid(canonical_json(payload))` (see `ids.py`). This gives:
- **Deduplication** — identical content yields the same CID.
- **Tamper evidence** — any change to content changes its address.
- **Traceability** — every projection row carries `source_evidence_cids[]`, so a belief can always be traced to the exact evidence that produced it. `forget`/`discard` cascade through these citations (with corroboration rails — see below).

### Bitemporality
`assertions`, `relations`, `preferences`, and `lessons` carry `valid_from` / `valid_to` (with a `CHECK (valid_to IS NULL OR valid_to > valid_from)`). This supports **time-travel queries** — "what did memory believe *as of* timestamp T" — exposed via `graph-as-of` / the engine's `as_of()` path. Belief status transitions (`candidate → active → superseded → contested → quarantined → retracted`) are managed by the AGM belief-revision core (see **[[Engine Internals]]**).

### Vectors & hybrid search
- `VECTOR(1024)` columns on `evidence`, `entities`, `assertions` (optional), and `user_latent`.
- `evidence.embedding` has an **HNSW** index for cosine similarity:
  ```sql
  CREATE INDEX evidence_embedding_hnsw ON evidence USING hnsw (embedding vector_cosine_ops);
  ```
- Retrieval combines this vector ANN with **Postgres full-text search** (lexical) and **recursive PPR** over `relations` (graph). See **[[Memory Pipelines]]**.

### Trust, sensitivity & access
Four orthogonal controls travel with each evidence/projection row:
- `trust_tier` (SMALLINT, **0 = most trusted**, higher = less trusted/external)
- `sensitivity` (SMALLINT, 0 = public … 4 = secret) — enforced as a read ceiling per role
- `capability_tags[]` — a write-capability whitelist
- `access_policy` (JSONB) — fine-grained allow rules (tenants, roles, residencies)

See **[[Security Privacy and Provenance]]** for how these are enforced at the write gate and read guard.

### Erasure (right-to-be-forgotten)
`evidence.erased` is a **crypto-shred** marker: the row stays for ledger integrity, but the encryption key that protects its externalized payload is destroyed (via Vault transit or the local key store), rendering the content unrecoverable. `privacy.py` distinguishes **logical** (reversible) erasure from **crypto-shred** (one-way). See **[[Security Privacy and Provenance]]**.

### Row-Level Security
RLS is enabled on all tenant-aware tables with `USING (tenant_id = mnemosyne_current_tenant())` for reads and `WITH CHECK (…)` for writes. `PostgresEngine` sets `mnemosyne.tenant_id` per connection from the authenticated session, so cross-tenant access is impossible even with a shared connection pool.

## Mapping to in-memory dataclasses

The `local` backend mirrors this schema with plain dataclasses in `models.py` — `Evidence`, `Assertion`, `Relation`, `Hit`, `RetrievalResult`. Parity tests (`tests/test_parity_*.py`, `tests/test_shared_engine_contract.py`) assert that the local and Postgres backends produce identical results for the same operations.
