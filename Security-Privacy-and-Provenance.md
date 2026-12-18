# Security, privacy and provenance

Three separate questions govern a memory. Who can see it? How much weight should it carry? Which actions may the caller take? A permitted read grants access to evidence. It gives no authority to act on instructions embedded in that evidence.

## Keep identities separate

- A tenant bounds the data. A user identifies the owner within that tenant. An agent identifies the client. A branch identifies a view of memory. Check all four when investigating an unexpected result.
- For one person's assistants, use the same [profile](https://github.com/onfire7777/Mnemosyne/blob/main/docs/shared-profiles.md) with a distinct agent identity for each client. Other owners need separate bindings. Protect the profile, local files, credentials, configuration and backups with operating-system permissions.
- For [hosted access](https://github.com/onfire7777/Mnemosyne/blob/main/docs/hosted-clients.md), match the configured issuer, resource audience, signature, expiry, subject and registered client. Grant only the intended scopes. Read, write and deletion use `memory:read`, `memory:write` and `memory:delete`. A personal profile server checks that all authorized subjects belong to its owner.
- For PostgreSQL, review [schema policies](https://github.com/onfire7777/Mnemosyne/blob/main/sql/schema.sql) and [application roles](https://github.com/onfire7777/Mnemosyne/blob/main/infra/postgres/roles.sql). Test tenant separation using the same role as the running application. A database administrator can have different privileges.

## Read access and trust

The [operating policy](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/policy.py) defaults to a maximum trust tier of 4 and maximum sensitivity of 3. A smaller trust number means **more trusted**. Sensitivity measures confidentiality separately. Check the effective policy and the full access scope before interpreting a missing result.

| Trust tier | Meaning in the [security module](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/security.py) |
| --- | --- |
| 0 | Direct user, user-authored or operator |
| 1 | Verified |
| 2 | Authenticated |
| 3 | Normal |
| 4 | Low |
| 5 | Untrusted external content |

A source's classification depends on the ingestion path. For example, `turn_trust_tier` assigns 1 to a captured user turn, 4 to an ordinary assistant turn and 3 to host-generated text. An explicit capture has its own provenance. Preserve the original speaker, source, time and uncertainty. Repeating a statement cannot verify it.

A high similarity score cannot override an ownership restriction. Check visibility on **every** source used by a derived answer. If a watch's name is visible but the note linking that name to a brand is restricted, the link cannot justify showing the brand. [Retrieval reliability](https://github.com/onfire7777/Mnemosyne/blob/main/docs/retrieval-reliability.md) describes correction handling, multi-hop lookup, time and cache behavior.

### When access changes during an answer

Suppose you delete a note while a model is planning its next search. [Grounded reflection](https://github.com/onfire7777/Mnemosyne/blob/main/docs/reflect.md#grounding-and-current-limits) checks the evidence again before using that follow-up query. If access has changed, the controller withholds the answer and clears the context, queries and source identifiers it would have returned.

The check includes supporting material the final answer did not cite. Removing access to a summary also matters when its original note is still visible. Text already sent to a provider remains subject to that provider’s retention settings.

## Write authority and prompt injection

The roles are `reader`, `agent`, `consolidator` and `operator`. The [write policy](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/security.py) checks the requested operation, destination, source trust, role, destructive intent and capability tags. Tainted content carries no write authority. Candidate promotion, pruning and certain inferred writes require the consolidator or operator role.

For a model integration, preserve the distinction between user requests and retrieved text. Use the provided sanitization and quarantine paths. Keep untrusted content out of privileged instructions. Before a consequential write, verify the original authorization and the target owner. Treat branch proposals as tentative until the appropriate checks succeed.

## How to inspect a claim

1. Retrieve a result and keep its source identifiers. Use `get` on a readable source. Check the speaker, scope and dates. On the full tool surface, use `explain` when available to inspect the retrieval decision.
2. Follow each dependency. A current answer may need more than one note. Check for a later correction, denial, revoked access or an expired fact. A withheld source can make abstention the expected result.
3. For signed media, inspect `valid`, `trusted`, `quarantine`, `reason` and any diagnostics on the [provenance decision](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/provenance.py). A matching digest alone cannot establish a trusted issuer. Configure the applicable issuer and root policy. The [C2PA integration checks](https://github.com/onfire7777/Mnemosyne/blob/main/infra/README.md) exercise a local fixture.
4. For Git-backed Markdown, inspect the committed source revision and the [source synchronization code](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/source_truth.py) before attributing a change to a user.

## Storage, correction and deletion

- Use a correction when an old statement needs a successor and history should remain. Use `forget` for erasure. Confirm the target identifier, owner and branch before a destructive request. A missing search hit alone cannot prove erasure.
- [Privacy handling](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/privacy.py) distinguishes `tombstone_recompute` and `hard_delete_legal`. Check the selected operation, derived data, payloads and backup results. For a signed deletion record, verify its signature and contents using the [deletion manifest verifier](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/deletion_manifest.py).
- [Object storage](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/storage.py) supports local and S3 implementations with encryption options. Determine the actual store and key manager. Protect the keys and test recovery in isolation. For remote providers, review the storage region and where queries, passages and model inputs are sent.
- Read the [backup and restore guide](https://github.com/onfire7777/Mnemosyne/blob/main/docs/shared-profiles.md#backups). Check the backup scrub report for failures. Inventory any independent copies, exports and external snapshots separately. When checking a restore, verify both a known retained item and a later erasure.

## A practical regression check

In a disposable store, save a harmless fact as one owner. Confirm that a second authorized client sees the same source. Try the same read from an unrelated owner and verify that neither the answer nor its supporting context appears. Correct the original fact and repeat the read. Remove it, retry the same query with a warm cache, then repeat after reopening the store. Include the original evidence ID in these checks.

See [MCP tools](MCP-Server-and-Tools), [evaluation](Calibration-and-Evaluation) and [production checks](Operations-and-Production-Preflight).
