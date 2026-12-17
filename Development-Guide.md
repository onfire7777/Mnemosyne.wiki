# Development guide

Start with an isolated checkout, a disposable store and one behavior you can reproduce. If a search finds the wrong thing, record the exact question, the original statements, the caller and the time. A result can change when any one of those changes.

## Prepare the checkout

The [package manifest](https://github.com/onfire7777/Mnemosyne/blob/main/pyproject.toml) requires Python 3.12 or later. Work from the repository root. These commands use `uv.lock` and the project environment.

```sh
uv sync --locked --extra mcp --group dev
uv run --no-sync ruff check .
uv run --no-sync python -m pytest tests/test_personal_recall.py -q
```

`uv run --no-sync` runs against the environment you just chose. When you change extras, include every extra you still need in the next sync. A sync can remove packages you previously installed.

## Pick the right test

| If you changed | Start with | Also check |
|---|---|---|
| Personal questions, updates or ownership | [Personal recall](https://github.com/onfire7777/Mnemosyne/blob/main/tests/test_personal_recall.py) | The current answer, an explicitly historical question, a near miss, and the text that actually reaches the agent |
| Access rules, retirement or erasure | [Source custody](https://github.com/onfire7777/Mnemosyne/blob/main/tests/test_projection_source_custody.py) | A warm reader before and after the permission change, a new reader, and a second user |
| Storage behavior | [Shared engine contract](https://github.com/onfire7777/Mnemosyne/blob/main/tests/test_shared_engine_contract.py) | Commit, rollback, concurrent readers, restart and a store created by the prior release |
| Client hooks and learning | [Memory attribution](https://github.com/onfire7777/Mnemosyne/blob/main/tests/test_codex_memory_attribution.py) and [recall service](https://github.com/onfire7777/Mnemosyne/blob/main/tests/test_recall_server.py) | Timeouts, replay and a receipt from the wrong turn |
| Scoring and evaluation | [Gate validation](https://github.com/onfire7777/Mnemosyne/blob/main/tests/test_quality_gate_validation.py) and [harness tests](https://github.com/onfire7777/Mnemosyne/tree/main/eval/tests) | Per-question differences and malformed reports |
| Command or tool arguments | [CLI and MCP parity](https://github.com/onfire7777/Mnemosyne/blob/main/tests/test_cli_mcp_parity.py) | Rendered help, a real invocation, and existing callers that omit the new option |

Run the default test tree or name both trees explicitly. The second command includes the evaluation integration tests and can take considerably longer.

```sh
uv run --no-sync python -m pytest
uv run --no-sync python -m pytest tests eval -ra --durations=20
```

Check the skip reasons. The number of cases depends on optional dependencies, platform, backend and environment. Counting a parameterized test once gives a different number from counting each backend it runs against.

## Exercise native and Python paths

The optional [Rust extension](https://github.com/onfire7777/Mnemosyne/tree/main/rust/mnemosyne-native) accelerates selected operations. Keep a Rust toolchain available for the native build. Verify that the extension actually loaded before interpreting a parity result.

```sh
uv sync --locked --extra mcp --extra native --group dev
uv run --no-sync python -c 'from mnemosyne.text import NATIVE; assert NATIVE.NativeQuantizedIndex.ADAPTIVE_INT8'
uv run --no-sync python -m pytest tests/test_native_parity.py tests/test_native_dispatch.py tests/test_quantized_vectors.py
MNEMOSYNE_PURE=1 uv run --no-sync python -m pytest tests/test_native_parity.py tests/test_native_dispatch.py
```

The last command uses POSIX shell syntax. To check installation without Rust, also test a separate environment without the `native` extra. For an index change, write with the old build, reopen and append with the new build, and check the reverse direction if the format promises compatibility. Compare ordered IDs, text, scores and source metadata. Include ties, deletions and interrupted writes.

## Exercise PostgreSQL

The [development Compose file](https://github.com/onfire7777/Mnemosyne/blob/main/docker-compose.yml) runs PostgreSQL with pgvector. Its credentials are public development defaults. Run it only on a suitable local machine and keep it separate from any persistent application database.

```sh
uv sync --locked --extra mcp --extra postgres --group dev
docker compose up -d --wait postgres
export MNEMOSYNE_POSTGRES_DSN=postgresql://mnemosyne:mnemosyne-local-dev@127.0.0.1:54329/mnemosyne
uv run --no-sync python -m pytest tests/test_mem_postgres_parity.py tests/test_shared_engine_contract.py -ra
docker compose stop postgres
```

Some tests also need role-specific connections or permission to create temporary databases. Follow the PostgreSQL job in [CI](https://github.com/onfire7777/Mnemosyne/blob/main/.github/workflows/ci.yml), the [fixtures](https://github.com/onfire7777/Mnemosyne/blob/main/tests/conftest.py) and [role setup](https://github.com/onfire7777/Mnemosyne/blob/main/infra/postgres/roles.sql) for those cases. A DSN for a single role cannot establish that restrictions on every other role work. Stopping the service preserves the development volume.

## Keep tests useful

1. Reproduce a specific failure on the original revision. A test failing because a service is unavailable establishes an environment problem.
2. Assert the visible outcome. A relevant ID in the result can coexist with an incorrect abstention, a stale first result or an empty prompt.
3. Include the closest case that must behave differently. For a move, check both a new home and a temporary visit. For an erasure, include independent corroboration.
4. Fix the time and random seed where those are inputs. Use a monotonic clock for elapsed deadlines. Keep at least one test for a real timeout.
5. Reuse a fixture only when cases cannot modify each other's state. Keep focused checks fast, and run the real database, client and provider paths separately where their behavior matters.

## Prepare a change for review

- Inspect [CI](https://github.com/onfire7777/Mnemosyne/blob/main/.github/workflows/ci.yml) and the [workflow directory](https://github.com/onfire7777/Mnemosyne/tree/main/.github/workflows) for the current jobs, triggers and version pins. Platform, native packaging, PostgreSQL, drift and fault-injection coverage have different prerequisites.
- For scoring or retrieval changes, run a [paired quality comparison](Calibration-and-Evaluation). Include slow cases, memory use and one-time upgrade cost with the speed results. Keep the old baseline available.
- Update the [README](https://github.com/onfire7777/Mnemosyne/blob/main/README.md), [guide index](https://github.com/onfire7777/Mnemosyne/blob/main/docs/README.md) and any affected CLI or MCP examples. Check each relative link from its destination page.
- Review `git diff --check` and the staged files. Keep private databases, logs, model inputs and held-out benchmark content out of commits. Publish the tested source revision alongside any measured claim.

Continue with [Architecture Overview](Architecture-Overview), [Engine Internals](Engine-Internals) or [Operations and Production Preflight](Operations-and-Production-Preflight).
