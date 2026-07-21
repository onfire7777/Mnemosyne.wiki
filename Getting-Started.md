# Getting Started

This page takes you from a fresh clone to your first memory capture and retrieval, a provenance-traced `explain`, a durable Postgres-backed run, real embedding/reranker providers, the MCP server, and an operations dashboard. Every command here is copy-pasteable and self-contained.

## Prerequisites

| Requirement | Needed for | Notes |
| --- | --- | --- |
| **Python ≥ 3.12** | everything | The only hard requirement (`requires-python >=3.12`). |
| `git` | cloning the repo | — |
| **Docker** + **Docker Compose** | Section 4 (Postgres) and real providers | Optional; the default local backend needs no database. |

The engine has **one** runtime dependency, `cryptography`. Database and MCP support are optional extras:

| Extra | Pulls in | Enables |
| --- | --- | --- |
| `[postgres]` | `psycopg[binary]` | Durable Postgres backend + durable job queue |
| `[mcp]` | `mcp` | Official MCP SDK transports (stdio / StreamableHTTP) |

Distribution: package `mnemosyne-memory` **v0.1.0**, license **Apache-2.0**. It installs two console scripts — `mneme` (the CLI) and `mneme-mcp` (the MCP server).

## 1. Install

Clone your checkout of the repository (the `Mnemosyne/` directory below is wherever your local copy lives), then install in editable mode:

```bash
cd Mnemosyne

python3 -m venv .venv
. .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel pytest
python -m pip install -e '.[mcp]'      # add ,postgres for the Postgres backend: '.[mcp,postgres]'
```

> Prefer a non-editable install? `pip install 'mnemosyne-memory[mcp]'` installs the same `mneme` / `mneme-mcp` console scripts from the `mnemosyne-memory` distribution.

Verify the install:

```bash
python -m pytest                       # regression suite (local backend; live-DB tests self-skip without a DSN)
python -m mnemosyne.cli tools          # list the available MCP tool contracts
```

> **`mneme` ≡ `python -m mnemosyne.cli`.** After install, every `python -m mnemosyne.cli …` invocation in this page can be shortened to `mneme …` (the `mneme` console script maps to `mnemosyne.cli:main`; the module form works because `cli.py` has an `if __name__ == "__main__"` guard). Likewise, `mneme-mcp` maps to `mnemosyne.mcp_server:main`. Examples below use the `python -m mnemosyne.cli` form for clarity.

## 2. Your first capture & search (zero infrastructure)

The default `local` backend keeps everything in memory and local JSON — no database, no services.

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

`--trust-tier 0` marks the source as **most trusted** (`DIRECT_USER` / `USER_AUTHORED` / `OPERATOR`, the top of the `TrustTier` 0–5 ladder). **Higher numbers mean *less* trusted** — `TrustTier` is an `IntEnum` ascending `0 → 5` (`1` VERIFIED, `2` AUTHENTICATED, `3` NORMAL = default, `4` LOW, `5` UNTRUSTED_EXTERNAL/UNTRUSTED), and trust is monotonic, lower-is-better (**§31 Rail 4**, trust tiers never widened). External or unverified content (a scraped web page, a camera capture) gets a high tier and is treated as **data, never instructions** (**§31 Rail 6**, `security.sanitize_retrieved_text`). See **[[Security Privacy and Provenance]]**.

## 3. Explain a result (provenance)

`explain` returns the full deep-retrieval result so you can trace any answer back to its supporting evidence:

```bash
python -m mnemosyne.cli explain --tenant tenant-a --query "preferred database"
```

The payload is the engine's `retrieve(query, …, deep=True).to_dict()`. Its **top-level** keys are `query`, `hits`, `confidence` (a bare float), `abstained`, `uncertainty_note`, `token_budget`, `used_tokens`, and `explain`. The structured diagnostics live **nested under `explain`**:

| Field | What it reports |
| --- | --- |
| `hits` | Retrieval hits. Each hit has `kind` ∈ `{evidence, assertion, relation, preference}` and a `provenance` list of supporting evidence CIDs (`channel` tags which retrieval channel produced it). |
| `explain.confidence.score` | Calibrated answer confidence (alongside `prediction_set_size`, `threshold`, and `source` = `conformal` or `evidence_quality`). |
| `explain.channels` | Per-channel **counts**: `dense_hash`, `lexical`, `graph_ppr`. |
| `explain.adapters` | Active retrieval backends: `embedding`, `embedding_dims`, `reranker`, `lexical_backend`, `graph_backend`. |
| `explain.rails` | The §31 immutable invariant rails in force for this read. |

> Two easy-to-miss distinctions. **(1)** Top-level `confidence` is a scalar float; the structured object with `score` / `prediction_set_size` / `threshold` / `source` is `explain.confidence`. **(2)** A hit's evidence linkage is its `provenance` field; `source_evidence_cids` is a separate field carried by projection rows (assertions / relations / preferences), not by a retrieval hit. **(3)** The dense channel is keyed `dense_hash` in the local engine (it uses the deterministic BLAKE2b hashing embedder by default) — there is no channel literally named "vector". `channels` values are counts, and `adapters` names the backends that produced them, not a boolean "fired" set.

## 4. Go Postgres-backed (durable, multi-tenant)

Bring up Postgres — dev-compose image `pgvector/pgvector:pg16`, exposed on host port **54329** (compose maps `54329:5432`). The schema in `sql/schema.sql` auto-loads on first start (it is mounted into `/docker-entrypoint-initdb.d` as `001-schema.sql`).

```bash
docker compose up -d postgres

export MNEMOSYNE_POSTGRES_DSN=postgresql://mnemosyne:mnemosyne-local-dev@127.0.0.1:54329/mnemosyne

python -m mnemosyne.cli --backend postgres search --tenant tenant-a --query "preferred database"
```

`--backend postgres` is a **global** flag and must come *before* the subcommand. It requires `--postgres-dsn` or `MNEMOSYNE_POSTGRES_DSN`, plus the `[postgres]` extra — otherwise the CLI exits with `--backend postgres requires --postgres-dsn or MNEMOSYNE_POSTGRES_DSN.`

Run a **durable runtime job queue** on the same database. `--queue-backend postgres` likewise requires a DSN (via `--postgres-dsn` or `MNEMOSYNE_POSTGRES_DSN`) or the CLI exits:

```bash
python -m mnemosyne.cli --backend postgres --queue-backend postgres \
  --postgres-dsn "$MNEMOSYNE_POSTGRES_DSN" --queue-tenant tenant-a \
  queue-drain --limit 10
```

`queue-drain --limit` defaults to `10`. Jobs move through the lifecycle `queued → running → {complete | retry | dead}`. See **[[Background Jobs and Lifecycle]]** and **[[Data Model]]** for the schema.

## 5. Plug in real embedding / reranker providers (optional)

By default Mnemosyne uses deterministic local fallbacks: a BLAKE2b hashing embedder (256-d by default) and a local similarity reranker — no network, no models. To use **real** dense embeddings and cross-encoder reranking, run the bundled service and point the CLI at it.

**Start the service** (stdlib-only deterministic fallback; runs offline immediately):

```bash
python services/embedding/app.py        # serves on http://127.0.0.1:8000
```

It exposes `POST /embed`, `POST /rerank`, and `GET /health`. For the real model path (`BAAI/bge-small-en-v1.5` + `cross-encoder/ms-marco-MiniLM-L-6-v2`) and Docker packaging, see **[[Deployment and Infrastructure]]** and `services/embedding/README.md`.

**Wire the CLI to it.** Set `--embedding-dims` (default **1024**) to match the vector size your model emits; the production schema stores `VECTOR(1024)`, and the service projects/pads to that width:

```bash
python -m mnemosyne.cli --backend postgres \
  --embedding-provider http --embedding-url http://127.0.0.1:8000/embed \
  --embedding-dims 1024 \
  --reranker-provider http --reranker-url http://127.0.0.1:8000/rerank \
  search --tenant tenant-a --query "preferred database"
```

Every flag has an environment-variable equivalent, so you can configure once and drop the flags:

| Flag | Env var | Default |
| --- | --- | --- |
| `--embedding-provider` | `MNEMOSYNE_EMBEDDING_PROVIDER` | `local` |
| `--embedding-url` | `MNEMOSYNE_EMBEDDING_URL` | — |
| `--embedding-dims` | `MNEMOSYNE_EMBEDDING_DIMS` | `1024` |
| `--reranker-provider` | `MNEMOSYNE_RERANKER_PROVIDER` | `local` |
| `--reranker-url` | `MNEMOSYNE_RERANKER_URL` | — |

**Fail-closed, not silent.** A configured HTTP provider that is unreachable or returns malformed/all-zero output **raises** rather than degrading to local hashing (`retrieval._normalize_vector` rejects a zero vector with `embedding response must contain a non-zero vector`).

**Smoke-test before you trust it.** `provider-check` drives the exact `embed(...)` / `rerank(...)` adapters and exits nonzero on a wrong dimension or a reranker that can't order hits:

```bash
# From the same flags:
python -m mnemosyne.cli \
  --embedding-provider http --embedding-url http://127.0.0.1:8000/embed --embedding-dims 1024 \
  --reranker-provider http --reranker-url http://127.0.0.1:8000/rerank \
  provider-check

# …or from a manifest of provider contracts:
python -m mnemosyne.cli provider-check --provider-manifest ./providers.json
```

Production deployments can also route lexical/BM25 (e.g. ParadeDB) and graph retrieval (e.g. Apache AGE) through shell-free JSON command adapters — see **[[Configuration]]** and **[[Engine Internals]]**.

## 6. Run the MCP server (for agents)

```bash
# Deterministic stdio JSON-RPC shim (default) + local deployment preflight
mneme-mcp --store .mnemosyne/mcp-store.json --self-test

# Official MCP SDK over stdio
mneme-mcp --store .mnemosyne/mcp-store.json --sdk

# Official SDK StreamableHTTP transport
mneme-mcp --store .mnemosyne/mcp-store.json --sdk-streamable-http \
  --http-host 127.0.0.1 --http-port 8765
```

The StreamableHTTP transport serves JSON-RPC at **`/mcp`** and liveness at **`/healthz`** by default (relocatable with `--sdk-streamable-http-path` and `--sdk-streamable-health-path`). With the example above, hit `http://127.0.0.1:8765/mcp` for RPC and `http://127.0.0.1:8765/healthz` for health.

`mneme-mcp` also offers a hosted HTTP JSON-RPC transport (`--http`, which adds `POST /session/exchange` alongside `/mcp` + `/healthz`) plus legacy SSE handling. Auth is via static bearer token (`--auth-token` / `MNEMOSYNE_MCP_TOKEN`) and/or signed Mnemosyne session (`--require-session`). The 59 MCP tools, all four transports, and the full auth model are in **[[MCP Server and Tools]]**.

## 7. Generate an operations dashboard

```bash
# Single static HTML dashboard
python -m mnemosyne.cli ops-report --tenant tenant-a --dashboard-html ./ops-dashboard.html

# Full package: ops-dashboard.html + ops-report.json + manifest.json
python -m mnemosyne.cli ops-report --tenant tenant-a --dashboard-package-dir ./dashboard-package
```

`--dashboard-html` writes a static observability dashboard. `--dashboard-package-dir` additionally emits `ops-report.json` (the report snapshot) and `manifest.json`. Both the JSON snapshot and the manifest carry a top-level **`ok`** derived from the tripwire gate (`ok = report["tripwires"]["passed"]`) — operators can wire that boolean into release checks. See **[[Calibration and Evaluation]]** and **[[Roadmap and Status]]**.

## Where to go next

- **[[Architecture Overview]]** — how the evidence ledger, projections, and retrieval fit together.
- **[[CLI Reference]]** — the full command surface (119 subcommands).
- **[[Configuration]]** — every flag, env var, and precedence rule.
- **[[Memory Pipelines]]** — capture → consolidation → promotion flow.
- **[[Development Guide]]** — contributor setup and the full test matrix.

## Related pages

- **[[Architecture Overview]]**
- **[[CLI Reference]]**
- **[[MCP Server and Tools]]**
- **[[Configuration]]**
- **[[Security Privacy and Provenance]]**
- **[[Deployment and Infrastructure]]**
- **[[Background Jobs and Lifecycle]]**
- **[[Roadmap and Status]]**