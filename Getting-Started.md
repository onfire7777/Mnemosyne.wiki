# Getting Started

This page takes you from a fresh clone to your first memory capture, retrieval, and a Postgres-backed run.

## Prerequisites

- **Python ≥ 3.12** (only hard requirement)
- **Docker** + **Docker Compose** — optional, only for the Postgres backend and real providers
- `git`

The engine itself has **one** runtime dependency (`cryptography`). The `postgres` and `mcp` features are optional extras.

## 1. Install

```bash
git clone https://github.com/onfire7777/Mnemosyne.git
cd Mnemosyne

python3 -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel pytest
python -m pip install -e '.[mcp]'      # add ,postgres for the Postgres backend: '.[mcp,postgres]'
```

Verify the install:

```bash
python -m pytest                       # run the regression suite (local backend; Postgres tests self-skip)
python -m mnemosyne.cli tools          # list available MCP tool contracts
```

> The CLI is available both as `python -m mnemosyne.cli …` and, after install, as the `mneme` console script. `mneme-mcp` is the MCP server console script. This wiki uses the `python -m mnemosyne.cli` form in examples for clarity.

## 2. Your first capture & search (zero infrastructure)

The default `local` backend keeps everything in memory / local JSON — no database needed.

```bash
# Write a piece of evidence into tenant-a
python -m mnemosyne.cli capture \
  --tenant tenant-a --user user-a \
  --source-type chat \
  --content "The preferred database is Postgres." \
  --trust-tier 0

# Retrieve it
python -m mnemosyne.cli search --tenant tenant-a --query "preferred database"
```

`--trust-tier 0` marks the source as **most trusted** (e.g. the primary user). Higher numbers mean *less* trusted; external/unverified content (say, a scraped web page or a camera capture) gets a high tier and is treated as **data, never instructions**. See **[[Security Privacy and Provenance]]**.

## 3. Explain a result (provenance)

Every hit can be traced back to the evidence that supports it:

```bash
python -m mnemosyne.cli explain --tenant tenant-a --query "preferred database"
```

This shows the matching assertions, their confidence, the retrieval adapters that fired (lexical / vector / graph / reranker), and the `source_evidence_cids`.

## 4. Go Postgres-backed (durable, multi-tenant)

Bring up Postgres (image `pgvector/pgvector:pg16`, exposed on host port **54329**). The schema in `sql/schema.sql` auto-loads on first start.

```bash
docker compose up -d postgres

export MNEMOSYNE_POSTGRES_DSN=postgresql://mnemosyne:mnemosyne-local-dev@127.0.0.1:54329/mnemosyne

python -m mnemosyne.cli --backend postgres search --tenant tenant-a --query "preferred database"
```

Use a **durable runtime job queue** on the same database:

```bash
python -m mnemosyne.cli --backend postgres --queue-backend postgres \
  --postgres-dsn "$MNEMOSYNE_POSTGRES_DSN" --queue-tenant tenant-a \
  queue-drain --limit 10
```

## 5. Plug in real embedding / reranker providers (optional)

Start the bundled embedding+reranker service (see **[[Deployment and Infrastructure]]**), then point the CLI at it:

```bash
python -m mnemosyne.cli --backend postgres \
  --embedding-provider http --embedding-url http://127.0.0.1:8000/embed \
  --reranker-provider http --reranker-url http://127.0.0.1:8000/rerank \
  search --tenant tenant-a --query "preferred database"
```

If a provider is unreachable or returns malformed output, the engine **fails closed** (it does not silently degrade to local hashing on a configured HTTP provider).

## 6. Run the MCP server (for agents)

```bash
# Deterministic stdio JSON-RPC shim (default)
mneme-mcp --store .mnemosyne/mcp-store.json --self-test

# Official MCP SDK over stdio
mneme-mcp --store .mnemosyne/mcp-store.json --sdk

# Official SDK StreamableHTTP transport
mneme-mcp --store .mnemosyne/mcp-store.json --sdk-streamable-http \
  --http-host 127.0.0.1 --http-port 8765
```

See **[[MCP Server and Tools]]** for the full tool catalogue, transports, and auth.

## 7. Generate an operations dashboard

```bash
python -m mnemosyne.cli ops-report --tenant tenant-a --dashboard-html ./ops-dashboard.html
```

This emits a static observability dashboard with a top-level `ok` tripwire gate.

---

## Where to go next

- **[[Architecture Overview]]** — understand how the pieces fit.
- **[[CLI Reference]]** — the full command surface.
- **[[Configuration]]** — every flag and env var.
- **[[Development Guide]]** — set up for contributing and run the full test matrix.
