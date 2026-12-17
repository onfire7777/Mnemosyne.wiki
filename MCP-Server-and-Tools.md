# MCP server and tools

For a shared personal installation, start with [Getting started](Getting-Started) and [shared profiles](https://github.com/onfire7777/Mnemosyne/blob/main/docs/shared-profiles.md). The client uses a persistent owner ID and its own agent identity. A client connected to another database has a different memory, even when the model or subscription is the same.

## Which tools are available?

`mneme tools` prints the full unbound schemas as JSON. The reviewed build has **119 tools**. The connected server's `tools/list` is the authoritative view for a client. The `agent` profile advertises 15 common operations. With a required session it can also omit identity fields that the server supplies. The shorter list simplifies discovery. It does **not** grant or revoke permission. A client that knows another tool's name can still request it. The server checks the session, operation and record scope.

The table marks tools in the compact listing with ●. Required inputs refer to the full schema. Inspect the connected schema for optional inputs, value types, allowed values and session restrictions. Some operations also require specific privileges or a configured provider.

## Start and verify a server

```sh
mneme-mcp --help
mneme-mcp --backend sqlite --store ./sandbox --self-test
mneme tools
```

For a local client, point its stdio command at the installed executable with an absolute store path. A relative path depends on the client's working directory. Use the **same** tenant and owner when testing two clients. Capture a fictional note in one, find it by content and ID in the other, and verify a different owner cannot use it. A successful handshake alone tells you nothing about shared memory.

For a durable SQLite job queue, specify `--queue-backend sqlite` and an appropriate `--queue-tenant` fallback. Both the direct server and the CLI wrapper accept these options. Check [configuration](Configuration) before changing queue or attachment storage. A worker watching another queue will miss the new jobs.

| Transport | Start with | Use |
| --- | --- | --- |
| Built-in stdio | `mneme-mcp` | A local process launched by a client. |
| SDK stdio | `mneme-mcp --sdk` | Install the `mcp` extra. |
| SDK Streamable HTTP | `mneme-mcp --sdk-streamable-http` | Install the `mcp` extra and configure session handling. |
| Built-in HTTP | `mneme-mcp --http` | Use the [hosted client guide](https://github.com/onfire7777/Mnemosyne/blob/main/docs/hosted-clients.md) for authentication and deployment. |

These are transport selectors. They do not configure a secure remote service. See [Deployment](Deployment-and-Infrastructure) before exposing a listener. Keep secrets out of argument histories and shared configuration examples.

## A useful turn

1. Call `prepare_context` when the host has not already prepared the turn. Keep the returned receipt with the correct user, session and turn.
2. Use `search` for missing details, `deep_search` for linked evidence or `reflect` for a cited answer with a configured grounded reader. Inspect abstention and the actual source before relying on the result.
3. If the host requests feedback, call `report_use` for the supplied receipt with just the items that affected this answer. An empty list is valid when nothing helped.
4. Send the completed turn and the observed tool outcomes through the host's `observe_turn` integration once. A successful command, an unsuccessful test and an unresolved result are distinct events. Do not turn a generated answer into a user fact.

See [the host integration](https://github.com/onfire7777/Mnemosyne/blob/main/docs/learning-host-integration.md) for capture, feedback and recovery. For a new durable claim, identify the real speaker, retain the source, and keep the scope narrow. Corrections, supersession, retirement and erasure have different effects. See [Security, privacy and provenance](Security-Privacy-and-Provenance).

Jump to [Collect and retrieve](#collect-and-retrieve) · [Working memory and intentions](#working-memory-and-intentions) · [Changes, branches and privacy](#changes-branches-and-privacy) · [Maintained answers](#maintained-answers) · [Profiles and graphs](#profiles-and-graphs) · [Experience and procedures](#experience-and-procedures) · [Skills and books](#skills-and-books) · [Documents, observations and knowledge pages](#documents-observations-and-knowledge-pages) · [Learning and feedback](#learning-and-feedback)

## Collect and retrieve

| Tool | Purpose | Required inputs |
| --- | --- | --- |
| `capture` ● | Save a durable claim with the actual speaker, source and trust tier. | `tenant_id`, `user_id`, `actor`, `source_type`, `content` |
| `ingest` | Run the ingestion pipeline with provenance verification and optional object externalization. | `tenant_id`, `user_id`, `actor`, `source_type` |
| `assert_fact` | Upsert a typed assertion with evidence provenance. | `tenant_id`, `subject`, `predicate`, `object_value`, `source_evidence_cids` |
| `source_sync` | Compile committed Markdown/git source-of-truth assertion blocks into evidence-backed memory. | `tenant_id`, `user_id`, `root` |
| `relation` | Add a temporal relation edge for graph retrieval. | `tenant_id`, `source`, `predicate`, `target` |
| `preference` | Record an explicit or inferred preference. | `tenant_id`, `user_id`, `category`, `statement` |
| `search` ● | Find authorized evidence and inspect confidence and abstention. | `tenant_id`, `query` |
| `deep_search` ● | Follow connections across more than one piece of evidence. | `tenant_id`, `query` |
| `reflect` ● | Answer from verified citations with a configured reader or abstain. | `tenant_id`, `question` |
| `get` ● | Read one currently valid record by ID or content ID. | `tenant_id`, `id` |
| `explain` ● | Explain ranking, sources and the checks applied to a result. | `tenant_id`, `query` |
| `list_memories` ● | Review the memories visible to the caller. | `tenant_id` |
| `prefetch` | Warm eligible retrieval contexts when prediction is sufficiently reliable. | `tenant_id`, `candidates` |

## Working memory and intentions

| Tool | Purpose | Required inputs |
| --- | --- | --- |
| `working_seed` | Seed tenant/session-scoped working memory with bounded TTL and evidence provenance. | `tenant_id`, `session_id`, `user_id`, `agent_id`, `task_id`, `branch`, `kind`, `content`, `evidence_ids`, `ttl_seconds`, `created_at` |
| `working_query` | List live working-memory items in an explicit authenticated subject scope, newest first. | `tenant_id`, `session_id`, `user_id`, `agent_id`, `task_id`, `branch`, `as_of` |
| `working_promote` | Promote one working item through the regression-backed promotion gate. | `tenant_id`, `session_id`, `user_id`, `agent_id`, `task_id`, `branch`, `item_id`, `as_of`, `cases`, `role`, `source_trust_tier` |
| `working_replace` | Atomically replace or supersede an active working-memory item in the authenticated session. | `tenant_id`, `session_id`, `user_id`, `agent_id`, `task_id`, `branch`, `kind`, `content`, `evidence_ids`, `ttl_seconds`, `created_at` |
| `working_consolidate` | Distill eligible working-memory items into durable long-term Assertions or Preferences citing originating evidence. | `tenant_id`, `session_id`, `user_id`, `agent_id`, `task_id` |
| `working_expire` | Expire due working-memory items in an explicit authenticated subject scope. | `tenant_id`, `session_id`, `user_id`, `agent_id`, `task_id`, `branch`, `expired_at`, `role`, `source_trust_tier` |
| `schedule_intention` ● | Schedule a data-only prospective-memory intention backed by originating evidence. | `tenant_id`, `user_id`, `agent_id`, `trigger_type`, `trigger_expression`, `action`, `due_at`, `evidence_ids` |
| `update_intention` | Reschedule or replace the data-only action for an authenticated subject intention. | `tenant_id`, `intention_id`, `user_id`, `agent_id` |
| `cancel_intention` ● | Cancel a scheduled prospective-memory intention as its owning user or agent. | `tenant_id`, `intention_id`, `cancelled_by` |
| `evaluate_intentions` | Evaluate due prospective-memory intentions from an authenticated scheduler context. | `tenant_id`, `evaluated_at`, `trigger_context`, `operating_point` |
| `list_intentions` ● | List prospective-memory intentions owned by the authenticated subject. | `tenant_id` |

## Changes, branches and privacy

| Tool | Purpose | Required inputs |
| --- | --- | --- |
| `propose` | Write a candidate fact into an isolated proposal branch for later confirmation. | `tenant_id`, `user_id`, `subject`, `predicate`, `object_value` |
| `confirm` | Confirm a proposed branch or candidate id by merging it into main. | `id`, `role`, `source_trust_tier` |
| `correct` ● | Apply a correction while retaining the earlier record's history. | `tenant_id`, `user_id`, `subject`, `predicate`, `object_value`, `correction_text` |
| `supersede` ● | Record a newer value for an assertion. | `tenant_id`, `user_id`, `id` |
| `forget` ● | Erase a specified record when the owner requests it. | `tenant_id`, `cid` |
| `forget_matching` | Find matching material for an owner-authorized erasure. | `tenant_id`, `query` |
| `export` | Export a caller-scoped tenant disclosure view with omissions and redactions reported. | `tenant_id` |
| `residency_policy` | Inspect configured data/runtime residency enforcement and transfer allowlists. | — |
| `branch` | Create a branch from an existing branch. | `name`, `role`, `source_trust_tier` |
| `merge` | Merge a branch into another branch through the engine contract. | `from_branch`, `role`, `source_trust_tier` |
| `discard` | Discard a non-main branch and its candidate memories. | `branch`, `role`, `source_trust_tier` |
| `entity_unmerge` | Separate entities after an incorrect merge and restore their provenance. | `tenant_id`, `merged_entity_id` |

## Maintained answers

| Tool | Purpose | Required inputs |
| --- | --- | --- |
| `mental_model_create` | Save a private mental-model question without calling a provider. | `tenant_id`, `user_id`, `name`, `question` |
| `mental_model_get` | Read a saved mental model after current source and scope checks. | `tenant_id`, `user_id`, `model_id` |
| `mental_model_list` | List the owner's saved questions and their freshness in the current scope. | `tenant_id`, `user_id` |
| `mental_model_refresh` | Refresh a private saved mental model using the configured grounded reader and current authorized sources. | `tenant_id`, `user_id`, `model_id` |
| `mental_model_update` | Update a private mental-model name or question with an optional expected version. | `tenant_id`, `user_id`, `model_id` |
| `mental_model_schedule` | Enable or disable periodic freshness checks for a private mental model. | `tenant_id`, `user_id`, `model_id` |
| `mental_model_delete` | Delete a private mental model and its saved revisions, with an optional expected version. | `tenant_id`, `user_id`, `model_id` |
| `mental_model_history` | Read metadata-only revision history for a private mental model. | `tenant_id`, `user_id`, `model_id` |

## Profiles and graphs

| Tool | Purpose | Required inputs |
| --- | --- | --- |
| `profile_add` | Add a typed user-model entry. | `tenant_id`, `user_id`, `kind`, `statement` |
| `profile_context` | Return scope-matched user-model context. | `tenant_id`, `user_id` |
| `profile_get_relevant` | Find relevant entries for the current profile context. | `tenant_id`, `user_id` |
| `profile_record_explicit` ● | Record a preference the user stated explicitly. | `tenant_id`, `user_id`, `statement` |
| `profile_propose_inference` | Propose an inferred preference for review. | `tenant_id`, `user_id`, `statement` |
| `profile_correct` | Record an explicit profile correction. | `tenant_id`, `user_id`, `id`, `statement` |
| `profile_retire` | Retire an entry from the active profile. | `tenant_id`, `user_id`, `id` |
| `profile_record_mistake` | Record an episode that may support a scoped assistance strategy. | `tenant_id`, `user_id`, `pattern`, `description` |
| `profile_retire_support_strategy` | Retire a scoped support strategy so it no longer appears in profile context. | `tenant_id`, `user_id`, `strategy_id` |
| `graph_neighbors` | Run tenant- and branch-scoped graph PPR over relation seeds. | `tenant_id`, `seeds` |
| `graph_query` | Query neighbors within the allowed graph scope. | `tenant_id`, `seeds` |
| `graph_timeline` | Return assertion and relation events involving an entity. | `tenant_id`, `entity` |
| `graph_as_of` | Return bitemporal assertions for a subject/predicate at a timestamp, subject to current source access and retirement. | `tenant_id`, `subject`, `predicate`, `time` |

## Experience and procedures

| Tool | Purpose | Required inputs |
| --- | --- | --- |
| `trajectory_log` | Persist a trajectory for procedural/corrective learning. | `tenant_id`, `user_id`, `session_id`, `task`, `steps`, `outcome`, `reward`, `memory_version` |
| `trajectory_record` | Record a trajectory for review. | `tenant_id`, `user_id`, `session_id`, `task`, `steps`, `outcome`, `reward`, `memory_version` |
| `trajectory_attribute` | Attribute a logged failure trajectory. | `trajectory_id` |
| `lesson_induce` | Induce a corrective lesson from a failure attribution. | `trajectory_id` |
| `lesson_propose` | Propose a lesson from a trajectory. | `trajectory_id` |
| `procedure_induce` | Induce a procedure from a corrective lesson. | `lesson_id` |
| `procedure_propose` | Propose a procedure from a lesson. | `lesson_id` |
| `lesson_promote` | Promote a lesson through protected regression cases. | `lesson_id`, `cases`, `role`, `source_trust_tier` |
| `procedure_validate` | Evaluate an induced procedure through native provenance and protected regression gates. | `procedure_id`, `role`, `source_trust_tier` |
| `procedure_promote` | Submit an induced procedure to outcome-grounded admission gates. | `procedure_id`, `role`, `source_trust_tier` |
| `procedure_search` | Search procedures by name, body, signature, tenant, and status. | `query` |
| `procedure_rollback` | Mark a procedure as rolled back without deleting history. | `procedure_id`, `role`, `source_trust_tier` |
| `lesson_search` | Search lessons by failure signature, content, tenant, and status. | `signature` |
| `outcome_evaluate` | Evaluate a logged trajectory outcome or counterfactual before/after counts. | — |
| `parametric_propose` | Create an isolated shadow parametric artifact from active lessons/procedures. | `tenant_id`, `role`, `source_trust_tier` |
| `parametric_evaluate` | Evaluate a shadow parametric artifact against persisted protected gate evidence. | `artifact_uri`, `role`, `source_trust_tier` |
| `parametric_rollback` | Roll back a persisted isolated parametric artifact with protected-suite evidence. | `artifact_uri`, `reason`, `role`, `source_trust_tier` |

## Skills and books

| Tool | Purpose | Required inputs |
| --- | --- | --- |
| `framework_import` | Import a skill, Markdown collection, book or portable BurnSkill. | `path` |
| `skill_make_burnskill` | Rebuild a book's BurnSkill from its source. | `skill_id` |
| `skill_ask` | Answer using the skill's framework and original source. | `skill_id`, `question` |
| `framework_status` | Check conversion progress and inspect any errors. | `skill_id` |
| `skill_search` | Find skills relevant to a task. | `query` |
| `skill_get` | Open a skill and its framework. | `skill_id` |
| `skill_set_state` | Turn a skill revision on (active), back to draft, or retire it. | `skill_id`, `state` |
| `skill_forget` | Erase all revisions and the skill's associated files, source units, vectors and memory. | `skill_id` |
| `skill_export` | Export a skill to a portable file. | `skill_id`, `path` |
| `skill_validate` | Validate a BurnSkill file without importing it. | `path` |
| `skill_outcome` | Record the observed evidence for one skill run and log its trajectory. | `tenant_id`, `user_id`, `skill_id`, `revision`, `success`, `evidence` |

## Documents, observations and knowledge pages

| Tool | Purpose | Required inputs |
| --- | --- | --- |
| `document_create` | Create a private text document with a first revision. | `tenant_id`, `user_id`, `document_id`, `content` |
| `document_replace` | Replace text only if the expected revision still matches. | `tenant_id`, `user_id`, `document_id`, `content`, `expected_revision` |
| `document_append` | Append an exact suffix to the expected document revision. | `tenant_id`, `user_id`, `document_id`, `suffix`, `expected_revision` |
| `document_get` | Read the current revision of a private text document with custody and scope validation. | `tenant_id`, `user_id`, `document_id` |
| `memory` | Work with private files under `/memories` through the Claude memory interface. | `tenant_id`, `user_id`, `command` |
| `document_reconcile_branch` | Reconcile branch-level document manifests from a source branch into a target branch. | `tenant_id`, `user_id`, `source_branch` |
| `observation_upsert` | Create or update an evolving observation grounded in source evidence and proof quotes. | `tenant_id`, `user_id`, `subject`, `topic`, `content` |
| `observation_get` | Read an observation by its unique identifier with custody validation. | `tenant_id`, `user_id`, `observation_id` |
| `observation_list` | List active or filtered observations for a tenant and user scope. | `tenant_id`, `user_id` |
| `observation_reconcile` | Reconcile an observation candidate against existing active observations on subject and topic. | `tenant_id`, `user_id`, `subject`, `topic` |
| `knowledge_page_create` | Create a knowledge page and check its sources for cycles. | `tenant_id`, `user_id`, `path`, `title`, `content_markdown` |
| `knowledge_page_update` | Update a page against the expected revision with verified sources. | `tenant_id`, `user_id` |
| `knowledge_page_get` | Retrieve a knowledge page by page_id or path with live custody validation. | `tenant_id`, `user_id` |
| `knowledge_page_list` | List knowledge pages in the tenant/user scope with path prefix and tag filtering. | `tenant_id`, `user_id` |
| `knowledge_page_refresh` | Re-verify live custody of all cited sources for a knowledge page, marking stale if custody is lost. | `tenant_id`, `user_id` |
| `knowledge_page_render_markdown` | Render a knowledge page to markdown with frontmatter and citations ledger. | `tenant_id`, `user_id` |

## Learning and feedback

| Tool | Purpose | Required inputs |
| --- | --- | --- |
| `prepare_context` | Prepare authorized learning context and a durable receipt. | `tenant_id`, `user_id`, `session_id`, `query` |
| `observe_turn` | Capture a completed turn and actual trusted tool outcomes. | `tenant_id`, `user_id`, `session_id`, `user_text`, `assistant_text` |
| `report_use` ● | Say which memories from an injected memory block you actually applied in this turn. | `tenant_id`, `user_id`, `receipt_id`, `used` |
| `record_signal` | Attach an external outcome to an owned captured episode. | `tenant_id`, `user_id`, `session_id`, `kind`, `value` |
| `end_session` | Close owned unresolved session episodes. | `tenant_id`, `user_id`, `session_id` |
| `learning_status` | Inspect tenant learning state with operator authority. | `tenant_id` |
| `learning_explain` | Explain an owned episode or inspect a learning artifact as operator. | `tenant_id`, `target` |
| `learning_rollback` | Roll back an audited change with operator authority. | `tenant_id`, `audit_id` |
| `learning_pause` | Pause tenant learning as operator. | `tenant_id` |
| `learning_resume` | Resume tenant learning after all defects are verified. | `tenant_id` |
| `learning_pin` | Pin an artifact with operator authority. `approve_effects` also approves a learned artifact's effects so it may activate. | `tenant_id`, `target` |
| `learning_lock` | Lock an artifact with operator authority. | `tenant_id`, `target` |
| `learning_mode` | Change one learning component mode with operator authority. | `tenant_id`, `component`, `mode` |
| `learning_defects` | List release-blocking learning defects as operator. | `tenant_id` |
| `learning_defect_export` | Export one defect reproduction as operator. | `tenant_id`, `defect_id` |
| `learning_verify_defect` | Replay a recorded defect under operator authority and verify its fixing commit. | `tenant_id`, `defect_id`, `fixing_commit` |
| `learning_export_training` | Export eligible externally verified procedures for explicitly configured shadow training. | `tenant_id` |
| `learning_reflect` | Run outcome-grounded learning consolidation as operator. | `tenant_id` |
