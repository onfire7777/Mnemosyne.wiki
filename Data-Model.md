# Data model

A memory can have several representations. The source records what was said. A projection records a claim the system derived from that source. An index helps find it. A receipt records how the system used it. Keeping those roles separate makes it possible to correct an answer, explain its history and withdraw support when a source becomes unavailable.

## Start with the evidence

The storage key for evidence is `(tenant_id, branch, cid)` in both SQL engines. A CID is a content identifier. It is insufficient on its own to establish that a reader may see the content. Use the scoped engine or tool API when resolving a citation.

| Question | Fields or records to inspect |
| --- | --- |
| Who supplied the information? | `user_id`, `actor`, `source_type`, `session_id` and signed provenance when present |
| What was stored? | `content` or `content_pointer`, modality, metadata and the optional source and segment identities |
| Can this reader use it? | Tenant, branch, caller, access policy, sensitivity, trust, retirement and erasure status |
| When did the event happen? | Distinguish storage time, the original mention time, extracted intervals and the validity of a claim. |
| Why was a particular assertion retrieved? | Its supporting CIDs, status, justifications and current access to each source |
| Was the result helpful? | The receipt, episode and qualifying feedback or observed tool outcome |

### A correction with history

Suppose an invoice was addressed to Valencia in January and the user changed the billing city to Seville in March. A current address, an address as of February and the provenance of the March correction are three different questions. Keep the dated sources, let the correction supersede the applicable claim and use a time-scoped read for the February question. Deleting one of the sources has different consequences for what the system can still show.

Document updates have a related distinction. A new segment generation can replace a previous generation. Stable source identity allows idempotent retries. See [source identity and atomic updates](https://github.com/onfire7777/Mnemosyne/blob/main/docs/source-transactions.md) before choosing document and segment IDs.

## Store layout

- **Local.** The in-process engine can run without a path. A configured file persists its serialized state. It has no SQL tables.

- **SQLite.** A store path identifies a directory. Each tenant has a database. Use the engine to resolve the path because file names can be encoded. WAL and shared-memory files can be present while the database is open.

- **PostgreSQL.** Run the [schema](https://github.com/onfire7777/Mnemosyne/blob/main/sql/schema.sql) with the appropriate setup identity and provision the runtime roles. The schema requests `pgcrypto` and `vector`. Database privileges and the application’s authenticated scope both matter.

- **Skills and books.** The [skills store](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/skills.py) is a separate SQLite database. A copy of the evidence database alone does not include these revisions. Keep configured source material, attachments and any required external objects with your recovery plan.

## Physical inventory

This inventory comes from clean initialization of the [SQLite engine](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/sqlite_engine.py), [SQLite schema](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/sqlite_schema.py), the PostgreSQL schema on PostgreSQL 17 and a separate skills store. It covers 41 SQLite application tables including the FTS virtual table, 46 PostgreSQL tables in `public` and 4 skills tables. It excludes SQLite internals and FTS shadow tables. A migrated or extended store can have additional objects.

The columns list primary keys. A dash means the fresh schema for that backend has no table of that name. Storage layouts differ even where API behavior is shared. Legacy tables can coexist with the active learning store. Do not infer whether a feature is supported solely from the presence of a table.

### Sources, identity and branch history

| Table | SQLite key | PostgreSQL key |
| --- | --- | --- |
| `tenants` | — | `id` |
| `branches` | `tenant_id, name` | `tenant_id, name` |
| `branch_copies` | `tenant_id, branch, kind, id` | — |
| `evidence` | `tenant_id, branch, cid` | `tenant_id, branch, cid` |
| `documents` | `tenant_id, branch, owner_id, document_id` | `tenant_id, branch, owner_id, document_id` |
| `entities` | `tenant_id, canonical` | `id` |
| `entity_aliases` | — | `tenant_id, alias` |
| `resources` | — | `id` |
| `merges` | — | `id` |
| `merge_log` | `seq` | — |
| `deletion_log` | `seq` | `id` |
| `audit_log` | `seq` | `id` |
| `memory_source_revisions` | `tenant_id` | `tenant_id` |
| `memory_source_changes` | `tenant_id, revision` | `tenant_id, revision` |

### Search and structured knowledge

| Table | SQLite key | PostgreSQL key |
| --- | --- | --- |
| `evidence_fts` | Virtual table | — |
| `evidence_segment_vectors` | `seq` | `tenant_id, branch, cid, segment_index` |
| `embedding_cache` | `tenant_id, cache_key, model_id` | — |
| `graph_ppr_cache` | `tenant_id, branch, seed_hash, as_of_key` | `tenant_id, branch, seed_hash, as_of_key` |
| `assertions` | `tenant_id, branch, id` | `id` |
| `justifications` | `id` | `id` |
| `relations` | `tenant_id, branch, id` | `id` |
| `contradictions` | `id` | `id` |
| `observations` | `tenant_id, branch, observation_id` | `id` |
| `preferences` | `id` | `id` |
| `knowledge_pages` | `tenant_id, branch, page_id` | `id` |

### Session state and ongoing work

| Table | SQLite key | PostgreSQL key |
| --- | --- | --- |
| `working_memory` | `tenant_id, session_id, item_id` | `tenant_id, session_id, item_id` |
| `intentions` | `tenant_id, intention_id` | `tenant_id, intention_id` |
| `intention_fire_receipts` | `event_id` | — |
| `intention_firing_receipts` | — | `tenant_id, intention_id, operation` |
| `intention_firing_receipts_v2` | — | `tenant_id, intention_id, operation, occurrence` |
| `mental_models` | `tenant_id, branch, model_id` | `tenant_id, branch, model_id` |
| `runtime_jobs` | `id` | `id` |
| `runtime_state` | — | `tenant_id, key` |

### Learning and evaluation

| Table | SQLite key | PostgreSQL key |
| --- | --- | --- |
| `learning_receipts` | `tenant_id, record_key` | `tenant_id, record_key` |
| `learning_episodes` | `tenant_id, record_key` | `tenant_id, record_key` |
| `learning_credit` | `tenant_id, record_key` | `tenant_id, record_key` |
| `learning_stats` | `tenant_id, record_key` | `tenant_id, record_key` |
| `learning_artifacts` | `tenant_id, record_key` | `tenant_id, record_key` |
| `learning_defects` | `tenant_id, record_key` | `tenant_id, record_key` |
| `learning_policy_state` | `tenant_id, record_key` | `tenant_id, record_key` |
| `learning_revisions` | `tenant_id` | `tenant_id` |
| `learning_changes` | `tenant_id, record_table, record_key` | `tenant_id, record_table, record_key` |
| `learning_audit_lookup` | `ref, seq` | — |
| `learning_audit_key_slots` | `tenant_id, record_key` | — |
| `learning_audit_keys` | `tenant_id, record_key` | — |
| `trajectories` | — | `id` |
| `procedures` | — | `id` |
| `lessons` | — | `id` |
| `user_latent` | — | `tenant_id, user_id` |
| `self_model` | — | `id` |
| `eval_cases` | — | `id` |
| `conformal_calibration` | — | `tenant_id, memory_type` |
| `calibrations` | `tenant_id, memory_type` | — |
| `isotonic_calibrators` | `tenant_id, memory_type` | `tenant_id, memory_type` |

### Store metadata

| Table | SQLite key | PostgreSQL key |
| --- | --- | --- |
| `mnemosyne_meta` | — | `key` |
| `meta` | `key` | — |

### Skills database

| Table | SQLite key |
| --- | --- |
| `skill_generation` | `id` |
| `skill_outcome_events` | `skill_id, revision, episode_id` |
| `skill_revisions` | `skill_id, revision` |
| `skill_vectors` | `text_sha, model` |

## Check a schema safely

For a SQLite database opened read-only, this query lists application tables and virtual tables on versions with `pragma_table_list`.

```sql
SELECT name, type
FROM pragma_table_list
WHERE schema = 'main' AND type IN ('table', 'virtual')
  AND name NOT GLOB 'sqlite_*'
ORDER BY name;
```

For PostgreSQL, inspect the application schema through a role with the required catalog access.

```sql
SELECT tablename FROM pg_tables
WHERE schemaname = 'public'
ORDER BY tablename;
```

For writes, use the application API. A direct update can bypass the source, revision, audit and index maintenance performed by an engine. Before moving between stores, read [backup and upgrade guidance](https://github.com/onfire7777/Mnemosyne/blob/main/docs/shared-profiles.md#backups) and [the engine contract](https://github.com/onfire7777/Mnemosyne/blob/main/docs/ENGINE-CONTRACT.md).

[Architecture](Architecture-Overview) · [Memory pipelines](Memory-Pipelines) · [Access and provenance](Security-Privacy-and-Provenance)
