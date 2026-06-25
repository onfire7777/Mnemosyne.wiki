# MCP Server & Tools (`mneme-mcp`)

`mneme-mcp` exposes Mnemosyne to AI agents over the **Model Context Protocol**. It presents **48 tools** backed by the same `MemoryEngine` the CLI uses, with the same backend, queue, provider, residency, encryption, and auth enforcement.

## Transports

| Transport | Flag | Endpoint(s) | Notes |
|---|---|---|---|
| **stdio JSON-RPC shim** (default) | *(none)* | stdin/stdout | Mnemosyne's deterministic JSON-RPC 2.0 shim |
| **Official SDK stdio** | `--sdk` | stdin/stdout | Runs through the official Python MCP SDK |
| **Official SDK StreamableHTTP** | `--sdk-streamable-http` | `/mcp` + `/healthz` | Stateless unless `--sdk-streamable-stateful`; paths relocatable |
| **Hosted HTTP JSON-RPC** | `--http` | `/mcp` + `/healthz` (+ `POST /session/exchange`) | Same schema/auth as stdio; TLS-capable |
| **Legacy SSE** | *(server emits)* | `text/event-stream` | Validated via `mcp-sse-soak` |

```bash
# default deterministic stdio + local preflight
mneme-mcp --store .mnemosyne/mcp-store.json --self-test

# official SDK stdio
mneme-mcp --store .mnemosyne/mcp-store.json --sdk

# official SDK StreamableHTTP
mneme-mcp --store .mnemosyne/mcp-store.json --sdk-streamable-http \
  --http-host 127.0.0.1 --http-port 8765

# hosted HTTP JSON-RPC over Postgres, stateless
mneme-mcp --backend postgres --postgres-dsn "$MNEMOSYNE_POSTGRES_DSN" \
  --queue-backend postgres --stateless
```

`--self-test` exercises `initialize`, `tools/list`, strict input schemas, auth-token rejection, signed-session enforcement, and a read-only tool call — a deployment preflight before wiring stdio into a host. It is **not** a substitute for operator-run production TLS/IdP/soak evidence.

## Authentication (layered)

```mermaid
flowchart LR
    A["agent / host"] -->|"Authorization: Bearer"| T["static auth token<br/>(--auth-token)"]
    A -->|"X-Mnemosyne-Session-Token"| S["signed Mnemosyne session<br/>(tenant/user/role/trust)"]
    OIDC["OIDC id_token"] -->|"POST /session/exchange"| S
    T --> AUTHZ["tool-level SecurityPolicy<br/>role + trust tier + RLS tenant"]
    S --> AUTHZ
```

1. **Transport auth** — a static bearer token (`--auth-token` / `MNEMOSYNE_MCP_TOKEN`) and/or a **signed session token** (`X-Mnemosyne-Session-Token`, or JSON-RPC `_meta` for non-HTTP transports). `--require-session` enforces a session.
2. **OIDC exchange** — when OIDC is configured, `POST /session/exchange` accepts `{"idp_token":"…"}` and returns a signed Mnemosyne session (bounded TTL). Hosted JWKS sources support bounded reads, TTL refresh, unknown-`kid` refresh, and authz-policy mapping via `MNEMOSYNE_MCP_IDP_*`.
3. **Tool-level authz** — every tool call is checked against the session's `role` (`reader`/`agent`/`consolidator`/`operator`) and `source_trust_tier`; Postgres RLS binds the tenant. Cross-tenant access is impossible.

**TLS** for hosted modes: `--tls-cert-file` / `--tls-key-file` enable HTTPS; `--tls-client-ca-file --tls-require-client-cert` enforces mutual-TLS client identity. `/healthz` reports only *whether* TLS/client-cert/session-exchange/authz are configured — never their contents. Session secret custody is shell-free via `--session-secret-command` / `MNEMOSYNE_MCP_SESSION_SECRET_COMMAND`.

## The 48 tools

Backed 1:1 by engine operations (same semantics as the CLI). Grouped:

**Capture & write (6):** `capture` · `ingest` · `assert_fact` · `source_sync` · `relation` · `preference`

**Retrieve & inspect (5):** `search` · `deep_search` · `get` · `explain` · `export`

**Correction & belief (5):** `propose` · `confirm` · `correct` · `supersede` · `forget`

**Branching & residency (4):** `residency_policy` · `branch` · `merge` · `discard`

**User profile (6):** `profile_add` · `profile_context` · `profile_get_relevant` · `profile_record_explicit` · `profile_propose_inference` · `profile_correct`

**Prefetch (1):** `prefetch`

**Graph (4):** `graph_neighbors` · `graph_query` · `graph_timeline` · `graph_as_of`

**Learning — trajectories (3):** `trajectory_log` · `trajectory_record` · `trajectory_attribute`

**Learning — lessons & procedures (10):** `lesson_induce` · `lesson_propose` · `lesson_promote` · `lesson_search` · `procedure_induce` · `procedure_propose` · `procedure_validate` · `procedure_promote` · `procedure_search` · `procedure_rollback`

**Outcome (1):** `outcome_evaluate`

**Parametric tier (3):** `parametric_propose` · `parametric_evaluate` · `parametric_rollback`

> Tool input schemas are **strict** — malformed arguments are rejected, not coerced. Read-only tools (`search`, `get`, `explain`, graph/profile reads) are safe to call freely; write/learning/parametric tools are gated by role + trust tier.

## Hosted-deployment validation

Before exposing an MCP endpoint, run the soak/ops checks (none echo tokens):
```bash
mneme-mcp ... --self-test
python -m mnemosyne.cli mcp-http-soak            --base-url https://host --auth-token "$T" --require-stateless
python -m mnemosyne.cli mcp-streamable-http-soak --base-url https://host --auth-token "$T"
python -m mnemosyne.cli mcp-sse-soak             --base-url https://legacy-host --auth-token "$T"
python -m mnemosyne.cli mcp-ops-check --bundle ./mcp-ops.json --require-legacy-sse --require-client-cert
```

See **[[Configuration]]** for all `MNEMOSYNE_MCP_*` variables and **[[Security Privacy and Provenance]]** for the identity model.
