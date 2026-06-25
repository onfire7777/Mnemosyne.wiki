# CLI Reference (`mneme`)

The CLI exposes **91 subcommands**. Invoke as `python -m mnemosyne.cli <command>` or, after install, `mneme <command>`. Run `python -m mnemosyne.cli tools` to list MCP tool contracts and `… <command> --help` for per-command flags.

## Global options (apply before the subcommand)

| Option | Purpose |
|---|---|
| `--backend {local,postgres}` | Engine backend (default `local`) |
| `--postgres-dsn` / `MNEMOSYNE_POSTGRES_DSN` | Postgres connection string |
| `--queue-backend {local,postgres}` · `--queue-tenant` | Durable runtime job queue |
| `--object-store` · `--object-store-encryption aesgcm` · `--object-key-store` · `--object-key-provider/-command` | Content store + key custody |
| `--embedding-provider/-url` · `--reranker-provider/-url` | Retrieval providers (`http` or `command`) |
| `--lexical-provider/-command/-backend` · `--graph-provider/-command/-backend` | Lexical (e.g. ParadeDB/BM25) + graph (e.g. Apache AGE) adapters |
| `--session-token` · `--session-secret(-command)` | Signed-session identity & write authority |
| `--allowed-residency` · `--c2pa-tool` · `--provenance-trust-policy` | Residency + provenance |

See **[[Configuration]]** for the full env-var matrix.

## Commands by group

### Capture & write
| Command | Purpose |
|---|---|
| `capture` | Ingest a chat/text snippet as evidence |
| `ingest` | Ingest a file / blob / multimodal payload (with externalization + provenance) |
| `assert` | Write an explicit assertion (subject-predicate-object) |
| `relation` | Write an explicit graph relation |
| `preference` | Record a user/domain preference |
| `source-sync` | Reconcile human source-of-record statements |
| `capture` *(alias surfaces in MCP too)* | — |

### Retrieve & inspect
| Command | Purpose |
|---|---|
| `search` | Hybrid retrieval (fast path) |
| `deep-search` | Multi-hop retrieval (deep path) |
| `get` | Fetch evidence/projection by id/cid |
| `explain` | Retrieve + show adapters, confidence, provenance CIDs |
| `export` | Export memory/projections |
| `prefetch` | Anticipatory cache warm |

### Graph
| Command | Purpose |
|---|---|
| `graph-neighbors` | Neighbors of an entity |
| `graph-query` | Query relations by subject/predicate/object |
| `graph-timeline` | Temporal view of an entity |
| `graph-as-of` | Bitemporal "as of T" graph query |

### Correction & belief revision
| Command | Purpose |
|---|---|
| `propose` · `confirm` | Propose a candidate belief / confirm it |
| `correct` | Correct an existing belief |
| `supersede` | Replace a belief with a newer one |
| `forget` · `discard` | Retract belief (≥2 corroborations) / discard a branch |
| `belief-revision-check` | Validate TMS/AGM cases |

### Branching & consolidation
| Command | Purpose |
|---|---|
| `branch` · `merge` | Create / merge memory branches |
| `consolidate-once` | Run one consolidation pass |
| `projection-recompute-once` · `projection-recompute-enqueue` | Recompute affected projections |
| `residency-policy` | Inspect/apply residency policy |

### Learning & induction
| Command | Purpose |
|---|---|
| `trajectory-log` · `trajectory-record` · `trajectory-attribute` | Log task trajectories / attribute failures |
| `lesson-induce` · `lesson-propose` · `lesson-promote` · `lesson-search` | Lesson lifecycle |
| `procedure-induce` · `procedure-propose` · `procedure-validate` · `procedure-promote` · `procedure-search` · `procedure-rollback` | Procedure lifecycle |
| `outcome-evaluate` | Evaluate an outcome |

### Parametric tier
| Command | Purpose |
|---|---|
| `parametric-propose` · `parametric-evaluate` · `parametric-rollback` | Learned promotion-boundary lifecycle (operator-gated) |
| `parametric-trainer-check` | Validate production trainer evidence |

### User profile
| Command | Purpose |
|---|---|
| `profile-add` · `profile-context` · `profile-get-relevant` | Build / read the user model |
| `profile-record-explicit` · `profile-propose-inference` · `profile-correct` | Explicit vs inferred profile updates |

### Runtime workers & queue
| Command | Purpose |
|---|---|
| `worker-run` | Bounded supervised job-worker loop |
| `queue-enqueue` · `queue-drain` · `queue-snapshot` | Operate the durable queue |

### Calibration, gate & policy checks
| Command | Purpose |
|---|---|
| `calibration-tune` | Tune conformal abstention from labeled data |
| `forgetting-policy-check` | Validate demotion/rehearsal/gist-risk cases |
| `gate-case-add` · `gate-case-list` · `gate-suite-check` | Curate & verify the protected gate suite |
| `policy-ops-check` | Validate shadow policy variants + rails |
| `eval` | Run the evaluation harness |

### Identity, TLS & sessions
| Command | Purpose |
|---|---|
| `session-exchange` | Exchange an OIDC token → Mnemosyne signed session |
| `idp-jwks-live-check` | Live JWKS/token preflight (no token minted) |
| `idp-authz-policy-check` · `idp-authz-policy-rollout-check` | Validate / roll out authz policy |
| `tls-cert-check` · `tls-rotation-plan-check` | Certificate + rotation gates |

### Providers & hosted checks
| Command | Purpose |
|---|---|
| `provider-check` | Smoke-test all configured providers (fails closed) |
| `hosted-llm-check` | Validate hosted extractor/summarizer/etc. endpoints |
| `provenance-trust-check` · `provenance-ops-check` | C2PA trust-root + provenance ops evidence |

### MCP transport soak
| Command | Purpose |
|---|---|
| `mcp-http-soak` | Hosted HTTP JSON-RPC health/contract loop |
| `mcp-streamable-http-soak` | Official SDK StreamableHTTP transport soak |
| `mcp-sse-soak` | Legacy SSE handshake/event soak |
| `mcp-ops-check` | Validate hosted MCP runtime evidence |

### Production operations evidence (Tier-B gates)
| Command | Purpose |
|---|---|
| `deployment-soak` | Run an allowlisted manifest of preflights (shell-free) |
| `release-audit` | Second-stage release gate (requires production-validated evidence) |
| `production-evidence-verify` | Verify retained production evidence |
| `auth-ops-check` · `worker-ops-check` · `retrieval-ops-check` · `privacy-ops-check` · `consolidation-ops-check` · `multimodal-ops-check` · `tls-lifecycle-ops-check` · `ops-dashboard-check` | Subsystem-specific production evidence bundles |
| `ops-report` | Static observability dashboard with `ok` tripwire |
| `ops-dashboard-check` · `auth-ops-check` | Validate dashboards / auth isolation |

> The `*-ops-check`, `*-soak`, `deployment-soak`, `release-audit`, and `production-evidence-verify` commands all operate on **redacted evidence bundles** — they never echo tokens, keys, queries, embeddings, or PII. They are how Mnemosyne proves a *deployment* (not just the code) is correct. See **[[Roadmap and Status]]**.

## Worked examples

```bash
# Capture + retrieve (local)
mneme capture --tenant t --user u --source-type chat --content "Prefer Postgres." --trust-tier 0
mneme search  --tenant t --query "preferred database"

# Postgres-backed, with HTTP providers
mneme --backend postgres \
  --embedding-provider http --embedding-url http://127.0.0.1:8000/embed \
  --reranker-provider http  --reranker-url  http://127.0.0.1:8000/rerank \
  search --tenant t --query "preferred database"

# Session-bound write
MNEMOSYNE_SESSION_SECRET="$S" mneme --session-token "$TOKEN" \
  assert --tenant t --subject Mnemosyne --predicate has --object "session-bound writes"

# Supervised worker
mneme --backend postgres --queue-backend postgres --queue-tenant t \
  worker-run --max-cycles 20 --idle-exit-after 2 --fail-on-dead
```

See **[[MCP Server and Tools]]** for the agent-facing tool surface and **[[Configuration]]** for every flag/env var.
