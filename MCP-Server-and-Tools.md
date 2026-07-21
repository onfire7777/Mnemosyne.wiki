# MCP Server & Tools (`mneme-mcp`)

`mneme-mcp` exposes Mnemosyne to AI agents over the **Model Context Protocol (MCP)**. It serves **59 tools** backed by the *same* `MemoryEngine` the CLI uses — identical backend, queue, providers, residency, encryption, and authorization enforcement. The console script `mneme-mcp` (declared in `pyproject.toml` `[project.scripts]` → `mnemosyne.mcp_server:main`) is a thin **transport + auth runtime**: the 59 tool *definitions* (names, descriptions, argument lists) live in `src/mnemosyne/mcp_tools.py` (the `TOOL_SPEC` list), which `mcp_server.py` imports and wraps into strict MCP `inputSchema` objects via `_to_mcp_tool_spec()` — adding the `type: "object"` envelope and `additionalProperties: false` that the schemas later emphasize.

> Install the MCP extra: `python -m pip install -e '.[mcp]'`. The optional `mcp` dependency (`mcp>=1.28,<2`) is only needed for the **official-SDK** transports; the deterministic stdio shim and the hosted-HTTP JSON-RPC transport work without it.

## Defaults at a glance

| Setting | Default | Flag / env |
|---|---|---|
| Protocol version | `2024-11-05` | `PROTOCOL_VERSION` (returned by `initialize` and `/healthz`) |
| Local store path | `default_store()` | `--store` |
| HTTP host | `127.0.0.1` | `--http-host` / `MNEMOSYNE_MCP_HTTP_HOST` |
| HTTP port | `8765` | `--http-port` / `MNEMOSYNE_MCP_HTTP_PORT` |
| JSON-RPC path | `/mcp` | `--http-rpc-path` / `--sdk-streamable-http-path` |
| Liveness path | `/healthz` | `--http-health-path` / `--sdk-streamable-health-path` |
| Session-exchange path | `/session/exchange` | `--http-session-exchange-path` |
| Max request body | `1 MiB` (1 048 576 B) | `--http-max-body-bytes` |
| Session max TTL | `3600` s | `--session-max-ttl-seconds` |

## Transports

Exactly **four** transports are *served* by `mneme-mcp`. The serving transport is chosen in `main()`: `--self-test` runs and exits first; otherwise `--http`, `--sdk`, and `--sdk-streamable-http` are **mutually exclusive** (combining any two raises `parser.error("--http, --sdk, and --sdk-streamable-http cannot be combined for serving")`). With none of them set, the server falls through to the default deterministic stdio shim.

| Served transport | Flag | Endpoint(s) | Notes |
|---|---|---|---|
| **stdio JSON-RPC shim** (default) | *(none)* | stdin / stdout | Mnemosyne's deterministic JSON-RPC 2.0 shim (`MnemosyneMcpServer.serve()`) |
| **Official SDK stdio** | `--sdk` | stdin / stdout | Runs the same tools through the official Python MCP SDK |
| **Official SDK StreamableHTTP** | `--sdk-streamable-http` | `/mcp` + `/healthz` | Reuses `--http-host` / `--http-port`; **stateless** unless `--sdk-streamable-stateful`; paths relocatable via `--sdk-streamable-http-path` / `--sdk-streamable-health-path` |
| **Hosted HTTP JSON-RPC** | `--http` | `/mcp` + `/healthz` + `POST /session/exchange` | Same schema / auth / queue / backend as stdio; TLS-capable; paths relocatable via `--http-rpc-path` / `--http-health-path` / `--http-session-exchange-path` |

> **Legacy SSE is *not* a served transport.** `mneme-mcp` has no `text/event-stream` server mode — `main()` only dispatches the four transports above. SSE is an **external/legacy** endpoint that Mnemosyne merely *validates* against a separately-deployed URL via the `mcp-sse-soak` CLI (see [Hosted-deployment validation](#hosted-deployment-validation)). Do not expect `mneme-mcp` to emit SSE.

```bash
# 1. default deterministic stdio + local preflight
mneme-mcp --store .mnemosyne/mcp-store.json --self-test

# 2. official SDK stdio
mneme-mcp --store .mnemosyne/mcp-store.json --sdk

# 3. official SDK StreamableHTTP (defaults: 127.0.0.1:8765, /mcp + /healthz)
mneme-mcp --store .mnemosyne/mcp-store.json --sdk-streamable-http \
  --http-host 127.0.0.1 --http-port 8765

# 4. hosted HTTP JSON-RPC over Postgres, stateless
#    NOTE: --http is REQUIRED to serve HTTP. Without it, the command below
#    would fall through to the default stdio shim (over Postgres), not HTTP.
mneme-mcp --http --http-host 127.0.0.1 --http-port 8765 \
  --backend postgres --postgres-dsn "$MNEMOSYNE_POSTGRES_DSN" \
  --queue-backend postgres --stateless
```

`--self-test` is a deployment preflight: it exercises `initialize`, `tools/list` (asserting every tool's `inputSchema.type == "object"` **and** `additionalProperties is False`), auth-token rejection, signed-session enforcement, invalid-argument rejection, and a read-only tool call (`residency_policy`), then prints a JSON report and exits non-zero on failure. It **is not** a substitute for operator-run production TLS / IdP / soak evidence.

## Authentication (layered)

```mermaid
flowchart LR
    A["agent / host"] -->|"Authorization: Bearer (HTTP)<br/>or _meta.auth_token"| T["static auth token<br/>(--auth-token / MNEMOSYNE_MCP_TOKEN)"]
    A -->|"X-Mnemosyne-Session-Token (HTTP)<br/>or _meta.session_token"| S["signed Mnemosyne session<br/>(tenant / user / role / trust tier)"]
    OIDC["OIDC id_token"] -->|"POST /session/exchange<br/>(+ static bearer if one is configured)"| S
    T --> AUTHZ["per-tool SecurityPolicy<br/>role + source_trust_tier + RLS tenant"]
    S --> AUTHZ
```

1. **Transport auth.** A static bearer token (`--auth-token` / `MNEMOSYNE_MCP_TOKEN`), compared with `hmac.compare_digest`. Over HTTP it is read from the `Authorization: Bearer …` header; over non-HTTP transports it is read from `params._meta.auth_token`. And/or a **signed Mnemosyne session token**: over HTTP from the `X-Mnemosyne-Session-Token` header, over non-HTTP transports from `params._meta.session_token` (also accepted in `params.session_token`, `arguments.session_token`, and `arguments._meta.session_token`). `--require-session` makes a valid signed session mandatory on every `tools/call`.
2. **OIDC exchange.** When OIDC is configured, `POST /session/exchange` accepts `{"idp_token":"…"}` and returns a signed Mnemosyne session bounded by `--session-max-ttl-seconds` (default **3600 s**), plus the resolved `identity` and `expires_at`. The endpoint requires the static bearer token **only if one is configured** (`_exchange_authorized` returns `True` when no `auth_token` is set; otherwise it requires the bearer via body `auth_token`, `_meta.auth_token`, or the `Authorization` header). If OIDC is not configured the path returns `404`.
3. **Per-tool authz.** A valid signed session binds `role` and `source_trust_tier` (plus `tenant` / `user`) into the tool arguments; every `tools/call` is then checked by the engine's `SecurityPolicy` against the session's `role` (`reader` / `agent` / `consolidator` / `operator`) and `source_trust_tier`, and Postgres **RLS** binds the tenant via `mnemosyne_current_tenant()`. Cross-tenant access is impossible.

### Trust-tier ladder

`source_trust_tier` is the `security.TrustTier` IntEnum — a monotonic **0–5 ladder where 0 is most trusted**:

| Tier | Named members | Meaning |
|---|---|---|
| `0` | `DIRECT_USER` / `USER_AUTHORED` / `OPERATOR` | Most trusted (user-authored or operator-authored) |
| `1` | `VERIFIED` | Verified source |
| `2` | `AUTHENTICATED` | Authenticated source |
| `3` | `NORMAL` | **Default** |
| `4` | `LOW` | Low trust |
| `5` | `UNTRUSTED_EXTERNAL` / `UNTRUSTED` | Least trusted (untrusted external) |

Belief and branch writes require **≥ `NORMAL` (3)** source trust; policy / safety-rail writes additionally require **`operator` role at `OPERATOR` (0)** trust.

### OIDC / JWKS knobs

Surfaced as `--idp-*` flags (each with a `MNEMOSYNE_MCP_IDP_*` env equivalent), passed into the hosted-HTTP path:

| Flag | Default | Purpose |
|---|---|---|
| `--idp-issuer` | — | Expected token issuer |
| `--idp-audience` | — | Expected audience |
| `--idp-jwks` / `--idp-jwks-file` / `--idp-jwks-url` | — | Inline / file / hosted JWKS source |
| `--idp-allow-insecure-jwks-url` | off | Permit non-HTTPS JWKS URL (off = HTTPS-by-default) |
| `--idp-tenant-claim` | `tenant_id` | Claim → Mnemosyne tenant |
| `--idp-user-claim` | `sub` | Claim → user id |
| `--idp-role-claim` | `mnemosyne_role` | Claim → role |
| `--idp-trust-claim` | `mnemosyne_source_trust_tier` | Claim → trust tier |
| `--idp-session-id-claim` | `jti` | Claim → session id |
| `--idp-algorithm` | `RS256,ES256` | Accepted signing algorithms |
| `--idp-leeway-seconds` | `60` | Clock-skew leeway |
| `--idp-jwks-cache-ttl-seconds` | `300` | JWKS cache TTL |
| `--idp-jwks-max-bytes` | `1 MiB` | Bounded JWKS read |
| `--idp-disable-refresh-on-unknown-kid` | off | Disable JWKS refresh on unknown `kid` |
| `--idp-authz-policy` / `--idp-authz-policy-file` | — | OIDC-claim → Mnemosyne-role authorization policy mapping |

### Session signing material

Beyond `--session-secret` (`MNEMOSYNE_MCP_SESSION_SECRET`), session HMAC custody supports rotation and revocation. At most one of `--session-secret`, `--session-keyring`, or `--session-secret-command` may be active:

| Flag | Purpose |
|---|---|
| `--session-keyring` | JSON object or comma-separated `kid=secret` keyring |
| `--session-key-id` | Active key id used when issuing keyring-backed tokens |
| `--session-revoked-key-ids` | Comma-separated key ids to reject |
| `--session-revoked-ids` | Comma-separated session ids to reject |
| `--session-secret-command` (`MNEMOSYNE_MCP_SESSION_SECRET_COMMAND`) | Shell-free command provider returning session-secret JSON for deployment secret custody |

### TLS (hosted modes)

`--tls-cert-file` + `--tls-key-file` enable HTTPS; `--tls-client-ca-file` with `--tls-require-client-cert` enforces mutual-TLS client identity.

### `/healthz` (no secrets)

`/healthz` reports only **whether** features are configured — never their contents. Every field is a boolean or non-secret metadata value:

`ok`, `server` (`"mnemosyne-memory"`), `protocolVersion`, `transport`, `rpc_path`, `session_exchange_path`, `backend`, `stateless`, `auth_token_required`, `session_required`, `session_exchange_configured`, `session_exchange_jwks_cache_ttl_seconds`, `session_exchange_refresh_on_unknown_kid`, `session_exchange_authz_policy_configured`, `tls_enabled`, `tls_client_cert_required`.

## The 59 tools

Backed 1:1 by engine operations (same semantics as the CLI). The grouping below is **editorial/thematic** and may differ from the literal `TOOL_SPEC` array order in `mcp_tools.py`; the sub-counts sum to 59.

| Group (count) | Tools |
|---|---|
| **Capture & write** (6) | `capture` · `ingest` · `assert_fact` · `source_sync` · `relation` · `preference` |
| **Retrieve & inspect** (5) | `search` · `deep_search` · `get` · `explain` · `export` |
| **Correction & belief** (5) | `propose` · `confirm` · `correct` · `supersede` · `forget` |
| **Branching & residency** (4) | `residency_policy` · `branch` · `merge` · `discard` |
| **Working memory** (4) | `working_seed` · `working_query` · `working_promote` · `working_expire` |
| **Prospective memory** (5) | `schedule_intention` · `update_intention` · `cancel_intention` · `evaluate_intentions` · `list_intentions` |
| **User profile** (8) | `profile_add` · `profile_context` · `profile_get_relevant` · `profile_record_explicit` · `profile_propose_inference` · `profile_correct` · `profile_record_mistake` · `profile_retire_support_strategy` |
| **Prefetch** (1) | `prefetch` |
| **Graph** (4) | `graph_neighbors` · `graph_query` · `graph_timeline` · `graph_as_of` |
| **Learning — trajectories** (3) | `trajectory_log` · `trajectory_record` · `trajectory_attribute` |
| **Learning — lessons & procedures** (10) | `lesson_induce` · `lesson_propose` · `lesson_promote` · `lesson_search` · `procedure_induce` · `procedure_propose` · `procedure_validate` · `procedure_promote` · `procedure_search` · `procedure_rollback` |
| **Outcome** (1) | `outcome_evaluate` |
| **Parametric tier** (3) | `parametric_propose` · `parametric_evaluate` · `parametric_rollback` |

> Tool input schemas are **strict** (`additionalProperties: false`) — malformed arguments are rejected, not coerced. Read-only tools (`search`, `get`, `explain`, graph/profile reads) are safe to call freely; write / learning / parametric tools are gated by `role` + `source_trust_tier`. The **working-** and **prospective-memory** tools are session-authenticated (fail closed on the trust ceiling and write-taint), intention cancellation is owner-bound, and `working_promote` runs the same protected-regression `PromotionGate` as consolidation. `evaluate_intentions` is the MCP wrapper over the engine method `evaluate_due_intentions`.

## Hosted-deployment validation

Before exposing an MCP endpoint, run the soak/ops checks (none echo tokens). The serving binary is the `mneme-mcp` console script; the soak/ops subcommands below are reached through the `mneme` CLI console script (shown here as `python -m mnemosyne.cli` for clarity — `mneme <subcommand>` is equivalent):

```bash
mneme-mcp ... --self-test
python -m mnemosyne.cli mcp-http-soak            --base-url https://host        --auth-token "$T" --require-stateless
python -m mnemosyne.cli mcp-streamable-http-soak --base-url https://host        --auth-token "$T"
python -m mnemosyne.cli mcp-sse-soak             --base-url https://legacy-host --auth-token "$T"   # external/legacy SSE only
python -m mnemosyne.cli mcp-ops-check --bundle ./mcp-ops.json --require-legacy-sse --require-client-cert
```

- `mcp-http-soak` — bounded health, optional stateless requirement (`--require-stateless`), and repeated `initialize` / `tools/list` schema / read-only `tools/call` loops against the hosted HTTP JSON-RPC endpoint.
- `mcp-streamable-http-soak` — the same tool-contract checks against the official SDK StreamableHTTP transport.
- `mcp-sse-soak` — validates a *separately-deployed legacy* SSE endpoint: bounded `text/event-stream` handshakes, an `endpoint` event with data, secret-redacted previews; fails closed on non-SSE endpoints.
- `mcp-ops-check` — validates a production MCP evidence bundle (`http_json_rpc` + `streamable_http`, optional/required `legacy_sse`, `tls`), requiring HTTPS non-local URLs, schema / stateless / bearer / signed-session proof, and verified redaction of raw tokens, requests, and responses.

These soaks may also be orchestrated by the higher-level **`deployment-soak`** -> **`release-audit`** gates. The current `release-audit` profile requires `PRODUCTION_RELEASE_REQUIRED_COMMANDS` (**29 commands**, including `postgres-role-check`).

## Related pages

- [[Security Privacy and Provenance]] — identity model, write roles, the trust-tier ladder, §31 rails
- [[Configuration]] — all `MNEMOSYNE_MCP_*` variables and flag defaults
- [[Deployment and Infrastructure]] — TLS/IdP rollout, the `deployment-soak` and `release-audit` gates
- [[CLI Reference]] — the `mneme` console-script subcommands (including the soak/ops checks)
- [[Engine Internals]] — the shared `MemoryEngine` backing every tool
- [[Getting Started]] · [[Home]]
