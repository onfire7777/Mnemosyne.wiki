# CLI reference

Use `mneme` for a single command and `mneme-mcp` to start a server. Both are installed with the Python package. From a source checkout you can also run `python -m mnemosyne.cli`.

```sh
mneme --help
mneme profile --help
mneme profile connect --help
mneme --backend sqlite --store ./sandbox search --tenant demo --user reader --query "What did I change?"
```

## Reading the reference

Write global options **before** the command. Put command arguments **after** the command. The `--store` in `mneme profile init --store PATH` belongs to the profile command and chooses its SQLite directory. A bare command without a profile or environment override uses the Local backend and a relative JSON file.

For ordinary commands, `--store` points to a Local JSON file or a SQLite directory. Select the runtime job queue separately with `--queue-backend`. The `--queue-tenant` value is the fallback for durable jobs. Use [the configuration examples](Configuration) to match the worker to the producer.

The [parser](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/cli.py) exposes **203 top-level names**, including aliases, and 40 nested command paths in the reviewed build. The tables list accepted spellings. They do not count every spelling as a distinct feature. An argument in angle brackets is positional. Use `mneme COMMAND --help` for the value format, repeatable options, defaults and mutually exclusive choices. Authorization, provider requirements and checks that depend on other arguments also apply at execution time.

- For an isolated first write and read, see [Getting started](Getting-Started).
- To connect a client, run `mneme profile clients` and preview the configuration before applying it. See [Shared profiles](https://github.com/onfire7777/Mnemosyne/blob/main/docs/shared-profiles.md).
- Use `mneme tools` for machine-readable MCP schemas. See [MCP server and tools](MCP-Server-and-Tools) for the difference between a tool listing and permission to use a tool.
- Before changing, deleting or restoring memory, confirm the backend, tenant, owner, branch and backup location. See [Operations](Operations-and-Production-Preflight). Do not paste session credentials into public examples, logs or shell history.

Jump to [Profiles and accounts](#profiles-and-accounts) · [Capture and working memory](#capture-and-working-memory) · [Maintained answers](#maintained-answers) · [Documents and observations](#documents-and-observations) · [Retrieval and changes](#retrieval-and-changes) · [Database maintenance and diagnostics](#database-maintenance-and-diagnostics) · [Branches, people and graphs](#branches-people-and-graphs) · [Experience and procedures](#experience-and-procedures) · [Skills, books and intentions](#skills-books-and-intentions) · [Testing and queue workers](#testing-and-queue-workers) · [Operations and deployments](#operations-and-deployments) · [Learning and feedback](#learning-and-feedback) · [Global options](#global-options)

## Profiles and accounts

| Command | Required by the parser | Other arguments |
| --- | --- | --- |
| `profile` | Choose a subcommand | — |
| `profile init` | — | `--tenant` · `--user` · `--store` · `--timezone` · `--profile` |
| `profile show` | — | `--profile` |
| `profile clients` | — | `--profile` |
| `profile connect` | `<client>` | `--url` · `--preview` · `--config` · `--name` · `--agent` · `--hooks` · `--profile` |
| `profile disconnect` | `<client>` | `--profile` |
| `profile hook` | `<client>` · `--agent` | `--report-use` · `--report-capabilities` · `--profile` |
| `profile serve` | `--agent` | `--profile` |
| `profile call` | `<tool>` | `--agent` · `--profile` |
| `profile doctor` | — | `--profile` |
| `profile maintain` | — | `--profile` |
| `profile host` | `--oauth-config` | `--port` · `--profile` |
| `profile host-config` | `--resource` · `--issuer` · `--jwks-url` · `--subject` · `--client` | `--out` · `--profile` |
| `profile embeddings` | `<action>` | `--model` · `--yes` · `--profile` |
| `profile backup` | — | `--to` · `--profile` |
| `profile restore` | `<backup>` | `--skip-erasure-replay` · `--profile` |
| `profile memory` | `<action>` · `--root` | `--max-sensitivity` · `--apply` · `--allow-dirty` · `--profile` |
| `profile import` | `<path>` | `--apply` · `--since` · `--profile` |
| `recall-report` | `--state-dir` | `--days` |
| `session-exchange` | `--idp-issuer` · `--idp-audience` | `--idp-token` · `--idp-jwks` · `--idp-jwks-file` · `--idp-jwks-url` · `--idp-allow-insecure-jwks-url` · `--idp-authz-policy` · `--idp-authz-policy-file` · `--idp-tenant-claim` · `--idp-user-claim` · `--idp-role-claim` · `--idp-trust-claim` · `--idp-session-id-claim` · `--idp-algorithm` · `--idp-leeway-seconds` · `--idp-timeout` · `--idp-jwks-max-bytes` · `--idp-jwks-cache-ttl-seconds` · `--idp-disable-refresh-on-unknown-kid` · `--idp-expected-kid-sha256` · `--idp-allowed-internal-hosts` · `--session-max-ttl-seconds` |
| `idp-jwks-live-check` | `--idp-issuer` · `--idp-audience` | `--idp-token` · `--idp-jwks` · `--idp-jwks-file` · `--idp-jwks-url` · `--idp-allow-insecure-jwks-url` · `--idp-authz-policy` · `--idp-authz-policy-file` · `--idp-tenant-claim` · `--idp-user-claim` · `--idp-role-claim` · `--idp-trust-claim` · `--idp-session-id-claim` · `--idp-algorithm` · `--idp-leeway-seconds` · `--idp-timeout` · `--idp-jwks-max-bytes` · `--idp-jwks-cache-ttl-seconds` · `--idp-disable-refresh-on-unknown-kid` · `--idp-expected-kid-sha256` · `--idp-allowed-internal-hosts` |
| `postgres-role-check` | — | `--app-dsn` · `--consolidator-dsn` · `--expected-app-group` · `--expected-consolidator-group` · `--readonly-group` · `--audit-table` · `--app-fk-cascade-delete-tables` · `--zero-delete-tables` · `--connect-timeout` · `--allow-localhost` · `--expected-fingerprint` |
| `idp-authz-policy-check` | — | `--idp-authz-policy` · `--idp-authz-policy-file` |
| `idp-authz-policy-rollout-check` | — | `--current-idp-authz-policy` · `--current-idp-authz-policy-file` · `--candidate-idp-authz-policy` · `--candidate-idp-authz-policy-file` · `--expected-current-fingerprint` · `--expected-candidate-fingerprint` · `--simulation-file` · `--allow-simulation-changes` |

## Capture and working memory

| Command | Required by the parser | Other arguments |
| --- | --- | --- |
| `capture` | `--tenant` · `--user` · `--source-type` · `--content` | `--actor` · `--source-identity` · `--session-id` · `--turn-index` · `--branch` · `--trust-tier` · `--metadata` · `--mirror-turn` · `--mentioned-at` · `--fresh-user-statement` |
| `working-seed` | `--tenant` · `--session-id` · `--user` · `--agent-id` · `--task-id` · `--branch` · `--kind` · `--content` · `--evidence-cid` · `--ttl-seconds` · `--created-at` · `--source-trust-tier` | `--item-id` · `--role` |
| `working-replace` | `--tenant` · `--session-id` · `--user` · `--agent-id` · `--task-id` · `--branch` · `--kind` · `--content` · `--evidence-cid` · `--ttl-seconds` · `--created-at` · `--source-trust-tier` | `--supersedes-item-id` · `--role` · `--item-id` · `--salience` · `--metadata` |
| `working-consolidate` | `--tenant` · `--session-id` · `--user` · `--agent-id` · `--task-id` · `--branch` | `--item-id` · `--as-of` · `--role` · `--source-trust-tier` |
| `working-query` | `--tenant` · `--session-id` · `--user` · `--agent-id` · `--task-id` · `--branch` · `--as-of` | `--limit` · `--kind` |
| `working-promote` | `--tenant` · `--session-id` · `--user` · `--agent-id` · `--task-id` · `--branch` · `--item-id` · `--as-of` · `--regression-case` · `--role` · `--source-trust-tier` | — |
| `working-expire` | `--tenant` · `--session-id` · `--user` · `--agent-id` · `--task-id` · `--branch` · `--expired-at` · `--role` · `--source-trust-tier` | `--consolidate` |
| `capture-batch` | `--input-jsonl` | `--max-records` · `--consolidate` · `--consolidation-rejections` · `--consolidation-gate-batch` |
| `index-passages` | `--tenant` | `--branch` · `--workers` · `--user` |
| `eval-query-batch` | `--input-jsonl` | `--max-records` · `--retrieval-token-budget` · `--retrieval-top-k` · `--retrieval-mode` · `--compact` |
| `answer` | `--question` · `--context-json` | — |
| `eval-answer-batch` | `--input-jsonl` | `--max-records` · `--include-derivation` |
| `ingest` | `--tenant` · `--user` · `--source-type` | `--actor` · `--source-identity` · `--content` · `--file` · `--modality` · `--media-type` · `--metadata` · `--signed-provenance` · `--signed-provenance-file` · `--branch` · `--trust-tier` · `--capability-tag` · `--sensitivity` · `--mentioned-at` · `--no-enqueue-consolidation` · `--run-consolidation-once` |
| `assert` | `--tenant` · `--subject` · `--predicate` · `--object` | `--user` · `--evidence-cid` · `--branch` · `--confidence` · `--trust-tier` · `--role` · `--source-trust-tier` · `--valid-from` |
| `assert-fact` | `--tenant` · `--subject` · `--predicate` · `--object` | `--user` · `--evidence-cid` · `--branch` · `--confidence` · `--trust-tier` · `--role` · `--source-trust-tier` · `--valid-from` |
| `source-sync` | `--tenant` · `--user` · `--root` | `--branch` · `--apply` · `--allow-dirty` · `--role` · `--source-trust-tier` |
| `source-export` | `--tenant` · `--root` | `--branch` · `--role` · `--user` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` |
| `relation` | `--tenant` · `--source` · `--predicate` · `--target` | `--evidence-cid` · `--branch` · `--confidence` · `--role` · `--source-trust-tier` |
| `preference` | `--tenant` · `--user` · `--category` · `--statement` | `--explicit` · `--confidence` · `--evidence-cid` · `--role` · `--source-trust-tier` · `--access-policy` |
| `reflect` | `--tenant` · `--question` | `--branch` · `--role` · `--user` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` · `--as-of` · `--disposition` · `--mission` · `--hierarchy-first / --no-hierarchy-first` |
| `entity-unmerge` | `--tenant` · `--merged-entity-id` | `--split-canonical-key` · `--branch` · `--role` · `--source-trust-tier` |

## Maintained answers

| Command | Required by the parser | Other arguments |
| --- | --- | --- |
| `mental-model` | Choose a subcommand | — |
| `mental-model create` | `--tenant` · `--user` · `--name` · `--question` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` · `--as-of` |
| `mental-model get` | `--tenant` · `--user` · `--model-id` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` · `--as-of` · `--refresh-if-stale` |
| `mental-model list` | `--tenant` · `--user` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` · `--as-of` |
| `mental-model refresh` | `--tenant` · `--user` · `--model-id` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` · `--as-of` · `--force` |
| `mental-model update` | `--tenant` · `--user` · `--model-id` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` · `--as-of` · `--name` · `--question` · `--expected-version` |
| `mental-model schedule` | `--tenant` · `--user` · `--model-id` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` · `--as-of` · `--expected-version` · `--interval-seconds` · `--disable` |
| `mental-model delete` | `--tenant` · `--user` · `--model-id` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` · `--as-of` · `--expected-version` |
| `mental-model history` | `--tenant` · `--user` · `--model-id` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` · `--as-of` |
| `mental-model-create` | `--tenant` · `--user` · `--name` · `--question` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` · `--as-of` |
| `mental-model-get` | `--tenant` · `--user` · `--model-id` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` · `--as-of` · `--refresh-if-stale` |
| `mental-model-list` | `--tenant` · `--user` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` · `--as-of` |
| `mental-model-refresh` | `--tenant` · `--user` · `--model-id` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` · `--as-of` · `--force` |
| `mental-model-update` | `--tenant` · `--user` · `--model-id` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` · `--as-of` · `--name` · `--question` · `--expected-version` |
| `mental-model-schedule` | `--tenant` · `--user` · `--model-id` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` · `--as-of` · `--expected-version` · `--interval-seconds` · `--disable` |
| `mental-model-delete` | `--tenant` · `--user` · `--model-id` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` · `--as-of` · `--expected-version` |
| `mental-model-history` | `--tenant` · `--user` · `--model-id` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` · `--as-of` |
| `mental-model-worker` | `--tenant` · `--user` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` · `--as-of` · `--limit` · `--lease-seconds` · `--poll-interval` · `--check-changes` · `--max-cycles` · `--once` |

## Documents and observations

| Command | Required by the parser | Other arguments |
| --- | --- | --- |
| `document` | Choose a subcommand | — |
| `document create` | `--tenant` · `--user` · `--document-id` · `--content` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--operation-id` · `--chunk-chars` · `--sensitivity` · `--access-policy` |
| `document replace` | `--tenant` · `--user` · `--document-id` · `--content` · `--expected-revision` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--operation-id` |
| `document append` | `--tenant` · `--user` · `--document-id` · `--suffix` · `--expected-revision` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--operation-id` |
| `document get` | `--tenant` · `--user` · `--document-id` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` |
| `document reconcile-branch` | `--tenant` · `--user` · `--source-branch` | `--document-id` · `--target-branch` · `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` |
| `document-create` | `--tenant` · `--user` · `--document-id` · `--content` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--operation-id` · `--chunk-chars` · `--sensitivity` · `--access-policy` |
| `document-replace` | `--tenant` · `--user` · `--document-id` · `--content` · `--expected-revision` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--operation-id` |
| `document-append` | `--tenant` · `--user` · `--document-id` · `--suffix` · `--expected-revision` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--operation-id` |
| `document-get` | `--tenant` · `--user` · `--document-id` | `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` |
| `document-reconcile-branch` | `--tenant` · `--user` · `--source-branch` | `--document-id` · `--target-branch` · `--branch` · `--role` · `--source-trust-tier` · `--max-trust-tier` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` |
| `memory` | `<memory_command>` · `--tenant` · `--user` | `--path` · `--view-range` · `--file-text` · `--old-str` · `--new-str` · `--insert-text` · `--old-path` · `--new-path` · `--insert-line` · `--branch` · `--role` · `--source-trust-tier` |
| `observation` | Choose a subcommand | — |
| `observation upsert` | `--tenant` · `--user` · `--subject` · `--topic` · `--content` | `--branch` · `--proof-quotes` · `--source-evidence-cid` · `--observation-id` |
| `observation get` | `--tenant` · `--user` · `--observation-id` | `--branch` |
| `observation list` | `--tenant` · `--user` | `--branch` · `--subject` · `--topic` · `--status` · `--limit` |
| `observation reconcile` | `--tenant` · `--user` · `--subject` · `--topic` | `--branch` · `--content` · `--proof-quotes` · `--source-evidence-cid` |
| `observation-upsert` | `--tenant` · `--user` · `--subject` · `--topic` · `--content` | `--branch` · `--proof-quotes` · `--source-evidence-cid` · `--observation-id` |
| `observation-get` | `--tenant` · `--user` · `--observation-id` | `--branch` |
| `observation-list` | `--tenant` · `--user` | `--branch` · `--subject` · `--topic` · `--status` · `--limit` |
| `observation-reconcile` | `--tenant` · `--user` · `--subject` · `--topic` | `--branch` · `--content` · `--proof-quotes` · `--source-evidence-cid` |
| `knowledge-page` | Choose a subcommand | — |
| `knowledge-page create` | `--tenant` · `--user` · `--path` · `--title` · `--content-markdown` | `--branch` · `--source-observation-id` · `--source-evidence-cid` · `--tag` · `--page-id` |
| `knowledge-page update` | `--tenant` · `--user` | `--branch` · `--page-id` · `--path` · `--title` · `--content-markdown` · `--source-observation-id` · `--source-evidence-cid` · `--tag` · `--expected-version` |
| `knowledge-page get` | `--tenant` · `--user` | `--branch` · `--page-id` · `--path` |
| `knowledge-page list` | `--tenant` · `--user` | `--branch` · `--path-prefix` · `--folder` · `--tag` · `--status` · `--limit` |
| `knowledge-page refresh` | `--tenant` · `--user` | `--branch` · `--page-id` · `--path` |
| `knowledge-page render-markdown` | `--tenant` · `--user` | `--branch` · `--page-id` · `--path` · `--no-frontmatter` · `--no-citations-ledger` |
| `knowledge-page-create` | `--tenant` · `--user` · `--path` · `--title` · `--content-markdown` | `--branch` · `--source-observation-id` · `--source-evidence-cid` · `--tag` · `--page-id` |
| `knowledge-page-update` | `--tenant` · `--user` | `--branch` · `--page-id` · `--path` · `--title` · `--content-markdown` · `--source-observation-id` · `--source-evidence-cid` · `--tag` · `--expected-version` |
| `knowledge-page-get` | `--tenant` · `--user` | `--branch` · `--page-id` · `--path` |
| `knowledge-page-list` | `--tenant` · `--user` | `--branch` · `--path-prefix` · `--folder` · `--tag` · `--status` · `--limit` |
| `knowledge-page-refresh` | `--tenant` · `--user` | `--branch` · `--page-id` · `--path` |
| `knowledge-page-render-markdown` | `--tenant` · `--user` | `--branch` · `--page-id` · `--path` · `--no-frontmatter` · `--no-citations-ledger` |

## Retrieval and changes

| Command | Required by the parser | Other arguments |
| --- | --- | --- |
| `search` | `--tenant` · `--query` | `--branch` · `--min-trust-tier` · `--max-trust-tier` · `--session-id` · `--token-budget` · `--lean` · `--query-mode` · `--evaluated-at` · `--query-timezone` · `--multi-hop` · `--role` · `--user` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` |
| `deep-search` | `--tenant` · `--query` | `--branch` · `--session-id` · `--token-budget` · `--lean` · `--multi-hop` · `--query-timezone` · `--role` · `--user` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` |
| `explain` | `--tenant` · `--query` | `--branch` · `--role` · `--user` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` |
| `get` | `--tenant` · `--id` | `--branch` · `--role` · `--user` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` |
| `propose` | `--tenant` · `--user` · `--subject` · `--predicate` · `--object` | `--evidence-cid` · `--confidence` · `--trust-tier` · `--branch` · `--role` · `--source-trust-tier` |
| `confirm` | `--id` | `--tenant` · `--branch` · `--into` · `--role` · `--source-trust-tier` |
| `supersede` | `--tenant` · `--user` · `--id` | `--new` · `--branch` · `--confidence` · `--role` · `--source-trust-tier` · `--valid-from` · `--content` · `--actor` |
| `correct` | `--tenant` · `--user` · `--subject` · `--predicate` · `--object` · `--correction` | `--branch` · `--confidence` · `--role` · `--source-trust-tier` |
| `forget` | `--tenant` · `--cid` | `--user` · `--branch` · `--requested-by` · `--role` · `--source-trust-tier` · `--erasure-mode` · `--all-branches / --no-all-branches` |
| `forget-matching` | `--tenant` · `--query` | `--confirm-token` · `--user` · `--branch` · `--requested-by` · `--role` · `--source-trust-tier` · `--erasure-mode` |
| `backup` | — | `--to` |
| `restore` | `<backup>` | `--skip-erasure-replay` |
| `store` | `<store_command>` · `--from` · `--to` | `--apply` |
| `export` | `--tenant` | `--role` · `--user` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` |
| `list-memories` | `--tenant` | `--limit` · `--cursor` · `--branch` · `--role` · `--user` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` |

## Database maintenance and diagnostics

| Command | Required by the parser | Other arguments |
| --- | --- | --- |
| `calibration-tune` | `--tenant` | `--memory-type` · `--dataset` · `--dataset-json` · `--target-coverage` · `--min-examples` · `--min-correct` · `--min-incorrect` · `--min-empirical-coverage` · `--max-false-accept-rate` · `--max-prediction-set-size` · `--dry-run` |
| `forgetting-policy-check` | — | `--cases` · `--cases-json` · `--now` · `--utility-threshold` · `--min-cases` · `--require-case` · `--expected-fingerprint` |
| `policy-ops-check` | — | `--bundle` · `--bundle-json` · `--min-variants` · `--min-outcomes` · `--min-tripwires` · `--require-variant` · `--min-outcomes-per-required-variant` · `--min-cadence-window-hours` · `--max-updates-per-day` · `--min-diversity` · `--max-proxy-gap` · `--expected-fingerprint` |
| `privacy-backfill-report` | `--tenant` | `--branch` · `--pii-sensitivity` · `--include-clean` · `--fail-on-findings` |
| `privacy-backfill-apply` | `--tenant` | `--branch` · `--pii-sensitivity` · `--actor` · `--confirm-apply` |
| `memory-repair` | `--tenant` | `--branch` · `--actor` · `--confirm-apply` |
| `owner-scope-captures` | `--tenant` | `--branch` · `--actor` · `--apply` |
| `vector-backfill-apply` | `--tenant` | `--branch` · `--limit` · `--actor` · `--confirm-apply` |
| `residue-cleanup` | — | `--apply` · `--skip-compaction` · `--every-bucket-store-registered` |
| `assistant-retier` | `--tenant` | `--branch` · `--actor` · `--apply` |
| `privacy-ops-check` | — | `--bundle` · `--bundle-json` · `--min-cases` · `--require-case` · `--expected-fingerprint` |
| `parametric-trainer-check` | — | `--bundle` · `--bundle-json` · `--min-cases` · `--min-protected` · `--min-gate-margin` · `--max-deployment-latency-ms` · `--max-mutation-rate` · `--min-reward` · `--max-sink-score` · `--expected-fingerprint` |
| `retrieval-ops-check` | — | `--bundle` · `--bundle-json` · `--require-provider-check` · `--require-adapter-probe` · `--min-cases` · `--min-lexical-cases` · `--min-vector-cases` · `--min-graph-cases` · `--min-reranked-cases` · `--max-adapter-latency-ms` · `--min-calibration-examples` · `--min-calibration-correct` · `--min-calibration-incorrect` · `--min-empirical-coverage` · `--max-false-accept-rate` · `--expected-fingerprint` |
| `auth-ops-check` | — | `--bundle` · `--bundle-json` · `--min-jwks-keys` · `--min-token-ttl-seconds` · `--min-source-trust-tier` · `--max-authz-simulation-changes` · `--min-authz-allowed-cases` · `--min-authz-denied-cases` · `--min-session-secret-keys` · `--min-cert-days` · `--min-cert-overlap-days` · `--min-tenants` · `--min-tenant-cases` · `--min-tenant-allowed-cases` · `--min-tenant-denied-cases` · `--expected-fingerprint` |
| `mcp-ops-check` | — | `--bundle` · `--bundle-json` · `--min-loops` · `--max-avg-latency-ms` · `--max-p95-latency-ms` · `--min-cert-days` · `--require-client-cert` · `--require-legacy-sse` · `--min-sse-events` · `--allow-localhost` · `--expected-fingerprint` |
| `mcp-serve` | — | `--transport` · `--host` · `--port` · `--path` · `--health-path` · `--stateful-sessions` · `--auth-token` · `--require-session` · `--self-test` · `--print-command` · `--mcp-arg` |
| `worker-ops-check` | — | `--bundle` · `--bundle-json` · `--min-processes` · `--max-restart-seconds` · `--max-heartbeat-age-seconds` · `--max-backlog` · `--max-dead-jobs` · `--max-oldest-pending-age-seconds` · `--require-job-kind` · `--allow-non-production` · `--expected-fingerprint` |
| `consolidation-ops-check` | — | `--bundle` · `--bundle-json` · `--min-worker-cycles` · `--min-processed-jobs` · `--max-dead-jobs` · `--require-worker-kind` · `--require-provider-check` · `--require-hosted-role` · `--min-projection-cases` · `--min-affected-assertions` · `--min-affected-entities` · `--min-affected-relations` · `--min-gate-cases` · `--min-protected` · `--require-tier` · `--min-embedding-dimensions` · `--min-embedding-cids` · `--require-consolidation-pass` · `--min-evaluated-candidates` · `--min-promoted-candidates` · `--min-calibration-examples` · `--min-calibration-correct` · `--min-calibration-incorrect` · `--min-calibration-coverage` · `--max-calibration-false-accept-rate` · `--min-lifecycle-evaluated` · `--require-ops-counter` · `--max-contradiction-backlog` · `--max-deployment-latency-ms` · `--expected-fingerprint` |
| `belief-revision-check` | — | `--cases` · `--cases-json` · `--min-cases` · `--require-case` · `--expected-fingerprint` |
| `provenance-trust-check` | — | `--suite` · `--suite-json` · `--c2pa-tool` · `--timeout` · `--min-cases` · `--require-case` · `--expected-fingerprint` |
| `provenance-ops-check` | — | `--bundle` · `--bundle-json` · `--min-cases` · `--min-trusted-cases` · `--min-quarantine-cases` · `--min-trusted-roots` · `--min-trusted-issuers` · `--max-verifier-timeout-seconds` · `--max-deployment-latency-ms` · `--expected-fingerprint` |
| `multimodal-ops-check` | — | `--bundle` · `--bundle-json` · `--min-media-cases` · `--min-embedding-dimensions` · `--min-vector-cases` · `--min-derived-text-cases` · `--max-dead-jobs` · `--max-deployment-latency-ms` · `--require-provider-check` · `--require-modality` · `--expected-fingerprint` |

## Branches, people and graphs

| Command | Required by the parser | Other arguments |
| --- | --- | --- |
| `branch` | `--name` | `--from-branch / --from` · `--kind` · `--tenant` · `--role` · `--source-trust-tier` |
| `merge` | `--from-branch` | `--into` · `--tenant` · `--role` · `--source-trust-tier` |
| `discard` | `--branch` | `--tenant` · `--role` · `--source-trust-tier` |
| `profile-add` | `--tenant` · `--user` · `--kind` · `--statement` | `--scope` · `--exceptions` · `--confidence` · `--evidence-cid` · `--role` · `--source-trust-tier` |
| `profile-context` | `--tenant` · `--user` | `--scope` |
| `profile-get-relevant` | `--tenant` · `--user` | `--context` |
| `profile-record-explicit` | `--tenant` · `--user` · `--statement` | `--scope` · `--confidence` · `--evidence-cid` |
| `profile-propose-inference` | `--tenant` · `--user` · `--statement` | `--context` · `--confidence` · `--evidence-cid` |
| `profile-correct` | `--tenant` · `--user` · `--id` · `--statement` | `--context` · `--confidence` · `--role` · `--source-trust-tier` |
| `profile-retire` | `--tenant` · `--user` · `--id` | `--role` · `--source-trust-tier` |
| `profile-record-mistake` | `--tenant` · `--user` · `--pattern` · `--description` | `--scope` · `--suggestion` · `--occurred-at` · `--role` · `--source-trust-tier` |
| `profile-retire-support-strategy` | `--tenant` · `--user` · `--strategy-id` | `--role` · `--source-trust-tier` |
| `graph-neighbors` | `--tenant` · `--seed` | `--branch` · `-k` · `--role` · `--user` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` |
| `graph-query` | `--tenant` · `--seed` | `--branch` · `--hops` · `-k` · `--role` · `--user` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` |
| `graph-timeline` | `--tenant` · `--entity` | `--branch` · `--role` · `--user` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` |
| `graph-as-of` | `--tenant` · `--subject` · `--predicate` · `--time` | `--branch` · `--role` · `--user` · `--max-sensitivity` · `--capability-tag` · `--purpose` · `--lawful-basis` · `--residency` · `--region` · `--break-glass` |
| `prefetch` | `--tenant` · `--candidates` | `--branch` · `--role` · `--user` · `--capability-tag` · `--purpose` |

## Experience and procedures

| Command | Required by the parser | Other arguments |
| --- | --- | --- |
| `trajectory-log` | `--tenant` · `--user` · `--session` · `--task` · `--steps` · `--outcome` · `--reward` · `--memory-version` | — |
| `trajectory-record` | `--tenant` · `--user` · `--session` · `--task` · `--steps` · `--outcome` · `--reward` · `--memory-version` | — |
| `trajectory-attribute` | `--trajectory-id` | `--tenant` |
| `lesson-induce` | `--trajectory-id` | `--tenant` |
| `lesson-propose` | `--trajectory-id` | `--tenant` |
| `procedure-induce` | `--lesson-id` | `--tenant` |
| `procedure-propose` | `--lesson-id` | `--tenant` |
| `lesson-promote` | `--lesson-id` · `--cases` | `--tenant` · `--role` · `--source-trust-tier` |
| `procedure-validate` | `--procedure-id` | `--tenant` · `--role` · `--source-trust-tier` |
| `procedure-promote` | `--procedure-id` | `--tenant` · `--role` · `--source-trust-tier` |
| `lesson-search` | `--signature` | `--tenant` · `--status` · `--user` · `--role` · `--limit` |
| `procedure-search` | `--query` | `--tenant` · `--status` · `--user` · `--role` · `--limit` |

## Skills, books and intentions

| Command | Required by the parser | Other arguments |
| --- | --- | --- |
| `framework-import` | `--path` | `--model` · `--name` · `--tenant-id` · `--user-id` · `--wait` |
| `skill-make-burnskill` | `--skill-id` | `--model` · `--tenant-id` · `--user-id` · `--wait` |
| `skill-ask` | `--skill-id` · `--question` | `--revision` |
| `framework-status` | `--skill-id` | `--revision` |
| `skill-search` | `--query` | `--available` · `--include-drafts` · `--limit` |
| `skill-get` | `--skill-id` | `--revision` · `--section` · `--node-id` · `--attachment` · `--offset` · `--limit` |
| `skill-set-state` | `--skill-id` · `--state` | `--revision` · `--approve-effects` · `--role` · `--source-trust-tier` |
| `skill-forget` | `--skill-id` | — |
| `skill-export` | `--skill-id` · `--path` | `--revision` |
| `skill-validate` | `--path` | — |
| `skill-outcome` | `--tenant` · `--user` · `--skill-id` · `--revision` · `--success` · `--evidence` | `--task` · `--role` · `--source-trust-tier` |
| `procedure-rollback` | `--procedure-id` | `--tenant` · `--role` · `--source-trust-tier` |
| `intention-schedule` | `--tenant` · `--user` · `--agent` · `--trigger-expression` · `--action` · `--due-at` | `--trigger-type` · `--evidence-cid` · `--priority` · `--dependency` · `--recurrence-policy` · `--reschedule-history` · `--idempotency-key` |
| `schedule-intention` | `--tenant` · `--user` · `--agent` · `--trigger-expression` · `--action` · `--due-at` | `--trigger-type` · `--evidence-cid` · `--priority` · `--dependency` · `--recurrence-policy` · `--reschedule-history` · `--idempotency-key` |
| `intention-cancel` | `--tenant` · `--intention-id` | `--expected-revision` · `--idempotency-key` · `--cancelled-by` |
| `cancel-intention` | `--tenant` · `--intention-id` | `--expected-revision` · `--idempotency-key` · `--cancelled-by` |
| `intention-update` | `--tenant` · `--intention-id` · `--user` · `--agent` | `--due-at` · `--action` · `--recurrence-policy` · `--expected-revision` · `--idempotency-key` |
| `update-intention` | `--tenant` · `--intention-id` · `--user` · `--agent` | `--due-at` · `--action` · `--recurrence-policy` · `--expected-revision` · `--idempotency-key` |
| `intention-evaluate` | `--tenant` · `--evaluated-at` · `--trigger-context` · `--operating-point` | — |
| `evaluate-intentions` | `--tenant` · `--evaluated-at` · `--trigger-context` · `--operating-point` | — |
| `intention-list` | `--tenant` | `--include-revision` |
| `list-intentions` | `--tenant` | `--include-revision` |
| `outcome-evaluate` | — | `--trajectory-id` · `--before-successes` · `--after-successes` · `--total-cases` |
| `parametric-propose` | `--tenant` | `--role` · `--source-trust-tier` |
| `parametric-evaluate` | `--artifact-uri` | `--role` · `--source-trust-tier` · `--protected-case-count` · `--gate-failed` · `--protected-regression` |
| `parametric-rollback` | `--artifact-uri` · `--reason` | `--role` · `--source-trust-tier` · `--protected-case-count` |

## Testing and queue workers

| Command | Required by the parser | Other arguments |
| --- | --- | --- |
| `tools` | — | — |
| `eval` | — | `<suite>` · `--repo-root` · `--out-dir` · `--baseline-name` · `--pinned-commit` · `--controller-telemetry` · `--write-baseline` · `--print-json` |
| `queue-snapshot` | — | — |
| `gate-case-add` | `--signature` · `--query` · `--expected-substring` | `--id` · `--tier` · `--origin` · `--mode` · `--protected` |
| `gate-case-list` | — | — |
| `gate-suite-check` | — | `--min-cases` · `--min-protected` · `--require-tier` · `--expected-fingerprint` · `--include-cases` |
| `queue-enqueue` | `--kind` | `--payload` · `--max-attempts` |
| `projection-recompute-enqueue` | `--tenant` · `--cid` | `--user` · `--branch` · `--max-attempts` · `--no-enqueue-consolidation` |
| `projection-recompute-once` | `--tenant` · `--cid` | `--user` · `--branch` · `--max-attempts` · `--no-enqueue-consolidation` |
| `queue-drain` | — | `--kind` · `--limit` |
| `worker-run` | — | `--kind` · `--limit` · `--max-cycles` · `--idle-exit-after` · `--poll-interval` · `--fail-on-dead` |

## Operations and deployments

| Command | Required by the parser | Other arguments |
| --- | --- | --- |
| `ops-report` | `--tenant` | `--proxy-score` · `--true-score` · `--min-diversity` · `--max-proxy-gap` · `--max-open-contradictions` · `--require-clean-vector-hygiene` · `--dashboard-html` · `--dashboard-package-dir` · `--audit-hmac-command` · `--audit-hmac-timeout` · `--audit-local-hmac-secret-file` · `--audit-retention-dir` · `--audit-pgaudit-dsn` · `--audit-worm-command` · `--audit-worm-timeout` |
| `ops-metrics-push` | `--tenant` | `--metrics-url` · `--interval` · `--timeout` · `--dashboard-html-out` · `--min-diversity` · `--max-proxy-gap` · `--max-open-contradictions` |
| `ops-dashboard-check` | — | `--dashboard-package-dir` · `--dashboard-url` · `--manifest-url` · `--snapshot-url` · `--ops-bundle` · `--ops-bundle-json` · `--expected-tenant` · `--allow-insecure-localhost` · `--timeout` · `--max-bytes` · `--max-refresh-age-seconds` · `--max-refresh-interval-seconds` · `--allow-non-production` · `--expected-fingerprint` |
| `provider-check` | — | `--provider-manifest` · `--provider-latency-samples` · `--max-provider-p95-latency-ms` · `--provider-oidc-allowed-internal-hosts` |
| `specialist-manifest` | — | `--role` |
| `hosted-llm-check` | `--hosted-llm-manifest` | `--timeout` · `--allow-insecure-localhost` · `--expected-fingerprint` |
| `deployment-soak` | `--soak-manifest` | `--check-timeout` · `--evidence-dir` |
| `release-audit` | — | `--soak-report` · `--evidence-manifest` · `--require-command` · `--require-provider-check` · `--require-provider-forbid-local` · `--allow-provider-local` · `--require-production-validated` · `--expected-fingerprint` · `--collector-public-key-file` · `--evidence-signature-file` · `--require-signed-evidence` |
| `evidence-keygen` | `--private-key-file` · `--public-key-file` | — |
| `evidence-sign` | `--evidence-manifest` · `--private-key-file` | `--signature-file` |
| `evidence-verify` | `--evidence-manifest` · `--public-key-file` | `--signature-file` |
| `audit-chain-export` | `--tenant` · `--output` | `--hmac-command` · `--hmac-timeout` · `--local-hmac-secret-file` |
| `audit-chain-verify` | `--tenant` · `--chain-file` | `--hmac-command` · `--hmac-timeout` · `--local-hmac-secret-file` |
| `production-evidence-verify` | `<bundle_dir>` | `--expected-bundle-fingerprint` · `--fingerprint-record` · `--internal-consistency-only` · `--report-output` |
| `tls-cert-check` | — | `--url` · `--host` · `--port` · `--server-name` · `--ca-file` · `--timeout` · `--min-days-valid` · `--min-tls-version` |
| `tls-rotation-plan-check` | `--current-cert-file` · `--candidate-cert-file` | `--hostname` · `--min-current-days-valid` · `--min-candidate-days-valid` · `--min-overlap-days` · `--require-issuer-continuity` |
| `tls-lifecycle-ops-check` | — | `--bundle` · `--bundle-json` · `--min-hostnames` · `--min-current-days-valid` · `--min-candidate-days-valid` · `--min-overlap-days` · `--allow-non-production` · `--allow-localhost` · `--expected-fingerprint` |
| `mcp-sse-soak` | — | `--base-url` · `--sse-url` · `--auth-token` · `--mcp-session-token` · `--iterations` · `--timeout` · `--min-events` · `--max-bytes` · `--expected-event` · `--require-endpoint-data` · `--no-require-endpoint-data` |
| `mcp-http-soak` | — | `--base-url` · `--health-url` · `--rpc-url` · `--auth-token` · `--mcp-session-token` · `--iterations` · `--timeout` · `--read-only-tool` · `--tool-arguments` · `--expected-transport` · `--require-stateless` · `--client-cert` · `--client-key` |
| `mcp-streamable-http-soak` | — | `--base-url` · `--health-url` · `--streamable-url` · `--auth-token` · `--mcp-session-token` · `--iterations` · `--timeout` · `--read-only-tool` · `--tool-arguments` · `--expected-transport` · `--client-cert` · `--client-key` |
| `residency-policy` | — | — |
| `consolidate-once` | — | — |
| `capability` | — | `--json` |
| `compact-local` | — | `--db` · `--embedding-cache` · `--embedding-cache-dtype` · `--dry-run` · `--backup / --no-backup` · `--archive-dir` · `--keep-recent-audit-days` · `--max-audit-record-bytes` · `--compact-fts / --no-compact-fts` · `--compact-tool-metadata / --no-compact-tool-metadata` · `--compact-learning / --no-compact-learning` · `--compact-knowledge-page-embeddings / --no-compact-knowledge-page-embeddings` · `--compact-source-changes / --no-compact-source-changes` · `--expire-working / --no-expire-working` · `--vacuum / --no-vacuum` |

## Learning and feedback

| Command | Required by the parser | Other arguments |
| --- | --- | --- |
| `learning-retention` | `--tenant-id` | `--days` · `--apply` · `--role` · `--source-trust-tier` |
| `prepare-context` | `--tenant-id` · `--user-id` · `--session-id` · `--query` | `--available-tools` · `--task-type` · `--risk-level` · `--workspace` · `--delivery-envelope` · `--role` · `--source-trust-tier` · `--exclude-recent-session-turns` · `--query-timezone` · `--in-context` · `--record / --no-record` |
| `observe-turn` | `--tenant-id` · `--user-id` · `--session-id` · `--user-text` · `--assistant-text` | `--tool-events` · `--receipt-ids` · `--used-skills` · `--used-lessons` · `--role` · `--source-trust-tier` · `--observation-id` · `--mentioned-at` |
| `report-use` | `--tenant-id` · `--user-id` · `--receipt-id` · `--used` | `--role` · `--source-trust-tier` |
| `record-signal` | `--tenant-id` · `--user-id` · `--session-id` · `--kind` · `--value` | `--episode-id` · `--receipt-id` · `--evidence` · `--final / --no-final` · `--target-ids` · `--role` · `--source-trust-tier` |
| `end-session` | `--tenant-id` · `--user-id` · `--session-id` | `--role` · `--source-trust-tier` |
| `learning-status` | `--tenant-id` | `--role` · `--source-trust-tier` |
| `learning-explain` | `--tenant-id` · `--target` | `--user-id` · `--session-id` · `--role` · `--source-trust-tier` |
| `learning-rollback` | `--tenant-id` · `--audit-id` | `--role` · `--source-trust-tier` |
| `learning-pause` | `--tenant-id` | `--role` · `--source-trust-tier` |
| `learning-resume` | `--tenant-id` | `--role` · `--source-trust-tier` |
| `learning-pin` | `--tenant-id` · `--target` | `--pinned / --no-pinned` · `--role` · `--source-trust-tier` · `--approve-effects / --no-approve-effects` |
| `learning-lock` | `--tenant-id` · `--target` | `--locked / --no-locked` · `--role` · `--source-trust-tier` |
| `learning-mode` | `--tenant-id` · `--component` · `--mode` | `--role` · `--source-trust-tier` |
| `learning-defects` | `--tenant-id` | `--status` · `--role` · `--source-trust-tier` |
| `learning-defect-export` | `--tenant-id` · `--defect-id` | `--role` · `--source-trust-tier` |
| `learning-verify-defect` | `--tenant-id` · `--defect-id` · `--fixing-commit` | `--role` · `--source-trust-tier` |
| `learning-export-training` | `--tenant-id` | `--role` · `--source-trust-tier` |
| `learning-reflect` | `--tenant-id` | `--role` · `--source-trust-tier` |

## Global options

These values come from the stock parser with an empty Mnemosyne environment. A dash means the parser supplies no value. The runtime may still resolve settings from a profile, the environment or a provider. A default for a PostgreSQL provider does not switch the storage engine to PostgreSQL.

| Option | Accepted values | Parser default |
| --- | --- | --- |
| `--backend` | `local` · `postgres` · `sqlite` | `local` |
| `--store` | Value | `.mnemosyne/store.json` |
| `--evaluation-read-only` | Switch | `false` |
| `--postgres-dsn` | Value | — |
| `--postgres-require-safe-role` | Switch | `false` |
| `--queue-backend` | `local` · `postgres` · `sqlite` | `local` |
| `--queue-tenant` | Value | `system` |
| `--object-store` | Value | — |
| `--object-store-backend` | `local` · `s3` | `local` |
| `--object-store-encryption` | `none` · `aesgcm` | `none` |
| `--object-key-store` | Value | — |
| `--object-key-provider` | `json` · `command` | `json` |
| `--object-key-command` | Value | — |
| `--object-key-timeout` | Number | `30` |
| `--allowed-residency` | Value | — |
| `--runtime-residency` | Value | — |
| `--allowed-residency-transfer` | Value | `[]` |
| `--require-runtime-residency` | Switch | `false` |
| `--embedding-provider` | `local` · `http` · `auto` | `local` |
| `--embedding-url` | Value | — |
| `--embedding-model` | Value | — |
| `--embedding-model-revision` | Value | — |
| `--embedding-api-key` | Value | — |
| `--embedding-dims` | Integer | — |
| `--embedding-cache-size` | Integer | `8192` |
| `--embedding-cache-path` | Value | — |
| `--embedding-cache-ttl-seconds` | Number | `86400` |
| `--embedding-cache-scope` | Value | `default` |
| `--reranker-provider` | `local` · `http` · `auto` | `local` |
| `--reranker-url` | Value | — |
| `--reranker-model` | Value | — |
| `--reranker-api-key` | Value | — |
| `--passage-index` | Value | — |
| `--passage-chat-url` | Value | — |
| `--passage-chat-model` | Value | — |
| `--passage-chat-api-key-env` | Value | — |
| `--passage-chat-reasoning-effort` | Value | — |
| `--passage-embedding-url` | Value | — |
| `--passage-embedding-model` | Value | — |
| `--passage-embedding-api-key-env` | Value | — |
| `--passage-embedding-dims` | Integer | `1024` |
| `--passage-rerank-top` | Integer | `0` |
| `--passage-rerank-model` | Value | — |
| `--passage-rerank-reasoning-effort` | Value | — |
| `--passage-second-hop` | Switch | `false` |
| `--passage-recognition-filter` | Switch | `false` |
| `--retrieval-timeout` | Number | `30` |
| `--lexical-provider` | `postgres` · `command` | `postgres` |
| `--lexical-command` | Value | — |
| `--lexical-backend` | Value | `postgres-fts` |
| `--graph-provider` | `postgres` · `command` | `postgres` |
| `--graph-command` | Value | — |
| `--graph-backend` | Value | `postgres-recursive-ppr` |
| `--c2pa-tool` | Value | — |
| `--trusted-provenance-issuer` | Value | `[]` |
| `--trusted-provenance-root` | Value | `[]` |
| `--provenance-trust-policy` | Value | — |
| `--provenance-timeout` | Number | `30` |
| `--media-extractor-command` | Value | — |
| `--media-extractor-timeout` | Number | `30` |
| `--max-ingest-bytes` | Integer | `33554432` |
| `--entity-resolver-provider` | `deterministic` · `command` · `http` | `deterministic` |
| `--entity-resolver-command` | Value | — |
| `--entity-resolver-url` | Value | — |
| `--entity-resolver-api-key-env` | Value | — |
| `--entity-resolver-timeout` | Number | `30` |
| `--proposal-provider-class` | `local` · `frontier` | `local` |
| `--proposal-provider-retention` | `zero_retention` · `retentive` | `zero_retention` |
| `--proposal-provider-region` | Value | — |
| `--proposal-evidence-window-chars` | Integer | `0` |
| `--candidate-extractor-provider` | `deterministic` · `command` · `http` | `deterministic` |
| `--candidate-extractor-command` | Value | — |
| `--candidate-extractor-url` | Value | — |
| `--candidate-extractor-api-key-env` | Value | — |
| `--candidate-extractor-timeout` | Number | `30` |
| `--summarizer-provider` | `deterministic` · `command` · `http` | `deterministic` |
| `--summarizer-command` | Value | — |
| `--summarizer-url` | Value | — |
| `--summarizer-api-key-env` | Value | — |
| `--summarizer-timeout` | Number | `30` |
| `--lesson-distiller-provider` | `deterministic` · `command` · `http` | `deterministic` |
| `--lesson-distiller-command` | Value | — |
| `--lesson-distiller-url` | Value | — |
| `--lesson-distiller-api-key-env` | Value | — |
| `--lesson-distiller-timeout` | Number | `30` |
| `--skill-inducer-provider` | `deterministic` · `command` · `http` | `deterministic` |
| `--skill-inducer-command` | Value | — |
| `--skill-inducer-url` | Value | — |
| `--skill-inducer-api-key-env` | Value | — |
| `--skill-inducer-timeout` | Number | `30` |
| `--media-embedding-provider` | `none` · `command` | `none` |
| `--media-embedding-command` | Value | — |
| `--media-embedding-dims` | Integer | `1024` |
| `--media-embedding-timeout` | Number | `30` |
| `--parametric-artifact-store` | Value | — |
| `--parametric-provider` | `local` · `command` | `local` |
| `--parametric-command` | Value | — |
| `--parametric-adapter-kind` | Value | `command-parametric-adapter` |
| `--parametric-timeout` | Number | `300` |
| `--session-token` | Value | — |
| `--session-secret` | Value | — |
| `--session-keyring` | Value | — |
| `--session-secret-command` | Value | — |
| `--session-secret-command-timeout` | Number | `10` |
| `--session-key-id` | Value | — |
| `--session-revoked-key-ids` | Value | — |
| `--session-revoked-ids` | Value | — |
