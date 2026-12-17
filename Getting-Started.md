# Getting started

Start with a fictional note in an empty directory. You can check the complete path from capture to recall without signing in to a model service. Once that works, connect your clients to a personal profile.

## Install from the source repository

Use Git, Python 3.12 or newer, and [uv](https://docs.astral.sh/uv/). The name `mnemosyne-memory` on PyPI [belongs to another project](https://github.com/onfire7777/Mnemosyne/blob/main/docs/coordination/2026-10-04-distribution-name-collision.md).

```sh
git clone https://github.com/onfire7777/Mnemosyne.git
cd Mnemosyne
uv sync --locked --extra mcp
```

Activate the environment in each new terminal. In Bash or Zsh run `source .venv/bin/activate`. In PowerShell run `.\.venv\Scripts\Activate.ps1`. After activation, `mneme --help` and `mneme-mcp --help` should both work.

For Rust acceleration, install Cargo and use `uv sync --locked --extra mcp --extra native`. To add the PostgreSQL driver, include `--extra postgres` in that same command. Keep the full set of extras you want on future syncs. An exact sync can remove packages omitted from the new selection. See the [optional dependencies](https://github.com/onfire7777/Mnemosyne/blob/main/pyproject.toml).

## Save and find one note

Run the commands in the same directory. The store path, backend, tenant and owner must agree. Use an unused `sandbox` directory so the example stays separate from your own memory.

```sh
mneme --backend sqlite --store ./sandbox capture --tenant demo --user reader --source-type chat --content "The Aurora workshop lasts 90 minutes." --trust-tier 0
mneme --backend sqlite --store ./sandbox search --tenant demo --user reader --query "How long is the Aurora workshop?"
```

The first command returns a content ID in `cid`. Find that ID and the original sentence in the second response. In a fresh store you should also see `"abstained": false`. This verifies that another process could retrieve the evidence. A client normally uses the evidence to compose the answer.

## Check the source and server

```sh
mneme --backend sqlite --store ./sandbox explain --tenant demo --user reader --query "How long is the Aurora workshop?"
mneme-mcp --backend sqlite --store ./sandbox --self-test
```

Inspect `hits`, `explain` and `uncertainty_note`. An answer can lack support even if several records share its keywords. The server self-test checks configuration. The profile doctor below goes further by starting an MCP client and running a search.

## Connect your assistants

A profile binds one SQLite store to a tenant and owner. It is separate from the workshop sandbox. If you already use a profile, check it with `mneme profile doctor` before creating anything. For a new setup run the following commands.

```sh
mneme profile init
mneme profile clients
mneme profile connect codex --hooks --preview
mneme profile connect claude-code --hooks --preview
mneme profile connect claude-desktop --preview
mneme profile connect gemini-cli --preview
mneme profile connect antigravity --preview
```

Review the paths in each preview. Repeat only the commands for your clients, removing `--preview` to write their registrations. The CLI supports `--hooks` for Codex and Claude Code. Hooks prepare context before prompts and capture completed turns. A plain MCP registration exposes tools the client can call on demand. Other hosts may have their own lifecycle integrations.

Restart the affected clients. Run `mneme profile doctor` and check the server status, registrations, kernel information and retrieval settings.

**Verify actual sharing.** In one client, capture a new fictional fact. In the other, search for it and compare the source ID. In a disposable test profile, verify a different owner cannot read the private record. The client label identifies the agent. The tenant and owner determine whose memory it is.

For Gemini Apps, Grok Bot or another client on a separate computer, see the [hosted profile guide](https://github.com/onfire7777/Mnemosyne/blob/main/docs/shared-profiles.md). A cloud process cannot open a path on your laptop. A copied database is a snapshot, and changes on one computer need an explicit synchronization process to reach the other. Keep the database and credentials out of source control.

## Choose how to search

| Need | Next step |
| --- | --- |
| A local baseline | Use the default lexical search and hashing vectors. Test with distinctive words from your note. |
| Better matches for paraphrases | See [semantic recall](https://github.com/onfire7777/Mnemosyne/blob/main/docs/shared-profiles.md#semantic-recall) before running `mneme profile embeddings enable`. Check model availability and indexing progress. |
| An external embedding model or reranker | Review [configuration](Configuration) and [disclosure policy](Security-Privacy-and-Provenance), then inspect `mneme provider-check --help`. |
| A PostgreSQL deployment | Install the `postgres` extra. Follow [deployment](Deployment-and-Infrastructure) for database setup, application roles and backup. Changing `--backend` selects a different store. |
| Skills, procedures and books | Follow the [import guide](https://github.com/onfire7777/Mnemosyne#skills-and-books). Keep the source and its permissions with the imported material. |

## Inspect a disposable store

```sh
mneme --backend sqlite --store ./sandbox ops-report --tenant demo --dashboard-package-dir ./reports
```

Open `reports/ops-dashboard.html` locally. The directory also contains `ops-report.json` and `manifest.json`. Review report content before sharing it. The dashboard covers the selected store, which in this example contains only the practice note.

## When a check fails

| Symptom | First check |
| --- | --- |
| The server starts but search returns nothing | Compare the absolute store path, backend, tenant, owner, branch and permissions. Try the exact source words. |
| The CLI works but a client cannot find the server | Check the executable in the preview and reopen the client. The registration must use an environment with the MCP dependencies installed. |
| A newer SQLite schema is reported | Stop the older writer. Verify that the CLI and its launched server use the same installed revision. Upgrade the environment and rerun the doctor. Editing the schema number can make incompatible code write to your store. |
| Two clients return different histories | Compare the profiles and the source IDs. A client may be using a cloud snapshot, a different owner or a separate directory. |
| An answer is outdated | Inspect the original statement, any later correction and the dates in the explanation. Verify the newer source is visible to the same owner. |

Before an upgrade, run `mneme profile backup` for a profile and retain the backup outside the working directory. Use the backend-specific [recovery guide](Operations-and-Production-Preflight) for other stores. Verify a restore in an isolated location before relying on it.

[CLI reference](CLI-Reference) · [MCP tools](MCP-Server-and-Tools) · [Shared profiles](https://github.com/onfire7777/Mnemosyne/blob/main/docs/shared-profiles.md) · [Home](Home)
