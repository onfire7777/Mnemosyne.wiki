# Configuration

Choose the store, owner and queue together. A command can succeed against a different database or a different queue from the one the assistant uses. Start by checking the exact launch command for each client.

If you use a shared profile, begin with [Share one memory across AI clients](https://github.com/onfire7777/Mnemosyne/blob/main/docs/shared-profiles.md). The profile pins the store and identity for each client. The examples below are for a separate CLI or server you launch yourself.

## One SQLite workspace

Use an unused directory for the example. Run all three commands from the same working directory with the virtual environment active.

```sh
mneme --backend sqlite --store ./workshop --queue-backend sqlite --queue-tenant demo queue-snapshot
mneme --backend sqlite --store ./workshop --queue-backend sqlite --queue-tenant demo mcp-serve --print-command
mneme-mcp --backend sqlite --store ./workshop --queue-backend sqlite --queue-tenant demo --self-test
```

The first command shows the queue and its jobs. The second prints the arguments that the wrapper would use. The last runs the server checks and exits. Use a test store for the self-test. Start the same server without `--self-test` for stdio. Put the absolute store path into a client that may launch it from a different directory.

For capture or search, pass the same tenant in the tool call, along with the correct user and branch. `--queue-tenant` sets a fallback for jobs. It does not grant access to anyone’s memories.

## Where data goes

| Choice | Storage and defaults |
|---|---|
| `--backend local` | Local JSON. The CLI defaults to `.mnemosyne/store.json`. Direct `mneme-mcp` defaults to `.mnemosyne/mcp-store.json`. Supply a common `--store` to share a file. |
| `--backend sqlite` | `--store` names a directory. Mnemosyne keeps a database per tenant there. Use a new directory when moving from JSON. Changing a flag does not migrate existing data. |
| `--backend postgres` | Set `MNEMOSYNE_POSTGRES_DSN` in the process environment and install the PostgreSQL extra. The database needs the [schema](https://github.com/onfire7777/Mnemosyne/blob/main/sql/schema.sql), vector support and appropriate [roles](https://github.com/onfire7777/Mnemosyne/blob/main/infra/postgres/roles.sql). Use a dedicated runtime role. |
| Attachments | Local object storage defaults to the `objects` directory beside the configured store. Set `--object-store` or `MNEMOSYNE_OBJECT_STORE` when several stores share a parent or the payloads live elsewhere. Database files alone may omit payloads and keys. |
| Runtime jobs | The CLI defaults to `local`. MCP follows the selected memory backend unless overridden. Pin the same durable backend and tenant for producers and workers. A local JSON file cannot double as a SQLite queue directory. |

**Upgrading the CLI wrapper.** Earlier builds could turn an omitted object-store argument into a directory named `None` in the launch directory. If you used the wrapper for attachments, locate the original payloads and verify a known attachment before retiring that directory. You can pass its absolute path with `--object-store` while planning a move. This update does not move or delete existing files.

## Which setting wins

- Both entry points accept `--backend` and `--store`. Their environment defaults are `MNEME_BACKEND` and `MNEME_STORE`. The prefix here is `MNEME_`.
- For direct MCP startup, an explicit queue option overrides `MNEMOSYNE_MCP_QUEUE_BACKEND` or `MNEMOSYNE_MCP_QUEUE_TENANT`. MCP then checks the general `MNEMOSYNE_QUEUE_BACKEND` and `MNEMOSYNE_QUEUE_TENANT` values. The fallback tenant is `system`.
- `mneme mcp-serve` forwards the global store and backend and any explicit queue options. The wrapper passes repeated `--mcp-arg` values last. Check `--print-command` locally. Explicit arguments can include secrets, so keep command output out of public reports.
- The CLI takes global options before the command. Use `mneme --help` for those options, `mneme search --help` for a command, and `mneme-mcp --help` for direct server settings. Provider flags and host profile settings have separate entry points.

## Retrieval, media and learning

| Goal | What to configure |
|---|---|
| Stay offline for retrieval | Local embeddings use deterministic hashing. The local reranker uses similarity. These are the defaults for the general CLI. Check any client-specific provider configuration as well. |
| Try a semantic model | Select the embedding and reranking providers independently. `auto` opts into discovery, while `http` uses an explicit endpoint. A URL by itself does not select a provider. See [local semantic retrieval](https://github.com/onfire7777/Mnemosyne/blob/main/docs/local-retrieval-providers.md). |
| Change embedding models | Check the model identity, revision, dimension and cache scope. Re-embed the affected store using the supported migration path. Keep a verified backup and compare known queries before retiring the old model. |
| Retrieve across long documents | Review [passage graph settings](https://github.com/onfire7777/Mnemosyne/blob/main/docs/passage-graph.md) and [retrieval reliability](https://github.com/onfire7777/Mnemosyne/blob/main/docs/retrieval-reliability.md). Check evidence visibility, provenance and answer support after changing a provider. |
| Process media | Select storage, extraction and embedding providers separately. Review which payloads can leave the machine and set residency, byte limits and key custody before enabling remote processing. |
| Learn from outcomes | Provide the session identity, the receipt for context served and the actual outcome of the turn. See [learning](https://github.com/onfire7777/Mnemosyne/blob/main/docs/learning.md) and [host integration](https://github.com/onfire7777/Mnemosyne/blob/main/docs/learning-host-integration.md). |

## Deployment checks

Keep tokens, session signing material, provider credentials and database passwords out of shell history and checked-in files. Configure authentication, key custody, transport and database roles before exposing any endpoint. Verify the specific transport and role you intend to run. A successful local self-test covers a different boundary from a hosted deployment.

The [drift checks](https://github.com/onfire7777/Mnemosyne/blob/main/CONFIG-DRIFT-CHECKS.md) and [committed baseline](https://github.com/onfire7777/Mnemosyne/blob/main/config/drift-baseline.toml) describe the policy constraints and validation coverage. For exact accepted names and defaults, consult the [CLI parser](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/cli.py) and [MCP server](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/mcp_server.py) at your installed revision.

[Getting started](Getting-Started) · [CLI reference](CLI-Reference) · [MCP tools](MCP-Server-and-Tools) · [Background jobs](Background-Jobs-and-Lifecycle) · [Deployment](Deployment-and-Infrastructure)
