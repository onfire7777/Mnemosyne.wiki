# Deployment and infrastructure

For a single machine, start with [SQLite and a personal profile](Getting-Started). Adding a model service is optional. Choose it for a measured improvement in your queries. A remote model can receive private queries and memory passages, so check what leaves the machine before enabling it.

| You need | Start with | Verify |
| --- | --- | --- |
| A local assistant or several clients on the same machine | [One profile with a separate agent ID per client](https://github.com/onfire7777/Mnemosyne/blob/main/docs/shared-profiles.md) | Run `mneme profile doctor`. Save a harmless fact in one client, then look it up in a second client. |
| A client on another machine | [Hosted MCP and OAuth](https://github.com/onfire7777/Mnemosyne/blob/main/docs/hosted-clients.md) | Test the actual client with its own registration. Check a matching owner and a denied request. |
| A shared database service | [PostgreSQL](#local-postgresql) | Run a read and write under application credentials, then test isolation with a second tenant. |
| Local provider integration tests | [Real services on a development machine](#local-provider-checks) | Check each provider and keep its validation report. |
| An operator-managed deployment | [Production architecture](https://github.com/onfire7777/Mnemosyne/blob/main/docs/SELF-HOSTED-PRODUCTION-ARCHITECTURE.md) and [production checks](Operations-and-Production-Preflight) | Check the deployed services and reverify the evidence outside the capture process. |

## Local PostgreSQL

The [root Compose file](https://github.com/onfire7777/Mnemosyne/blob/main/docker-compose.yml) starts PostgreSQL 16 with pgvector. It publishes port `54329` on the host and uses development credentials. Keep the service on a trusted development network. The initialization script loads [the schema](https://github.com/onfire7777/Mnemosyne/blob/main/sql/schema.sql) on the first start with an empty volume. Restarting the container does not reapply that script to an existing volume.

From the checkout, include the `postgres` extra with any other extras you use. With Docker Compose available, run the following in a POSIX shell.

```sh
docker compose up -d postgres
docker compose ps postgres
docker compose exec postgres pg_isready -U mnemosyne -d mnemosyne
```

Once the server accepts connections, set `MNEMOSYNE_POSTGRES_DSN` in that shell as shown in the [README](https://github.com/onfire7777/Mnemosyne/blob/main/README.md) and try a query.

```sh
uv run --no-sync mneme --backend postgres search --tenant demo --user demo-user --query "workshop"
```

An empty result is expected on a fresh database. Changing the backend leaves the old store in place. For a move, review `mneme store migrate --help` and test with an empty destination. For recoverability, keep PostgreSQL backups and any external objects, keys and configuration needed to read the restored data. See [how the engines differ](Engine-Internals).

Before opening an older database, check the tenant policies on `observations` and `knowledge_pages`. A complete set of indexes alone cannot establish that access is restricted. Review any customized policies with the schema owner before running migrations. The [upgrade guide](https://github.com/onfire7777/Mnemosyne/blob/main/docs/ENGINE-CONTRACT.md#postgresql-upgrade-checks) explains when the engine can repair a missing policy and when an operator needs to intervene.

## Local provider checks

The [provider stack](https://github.com/onfire7777/Mnemosyne/blob/main/infra/docker-compose.providers.yml) runs Keycloak, Vault and a C2PA helper. Follow the [prerequisites and environment setup](https://github.com/onfire7777/Mnemosyne/blob/main/infra/README.md) in a disposable development environment. Use separate test credentials.

```sh
./infra/scripts/up.sh
./infra/scripts/setup-all.sh
./infra/validate/validate-all.sh
./infra/scripts/capture-local-evidence.sh
./infra/scripts/down.sh
```

Inspect each result before continuing. The checks cover issuer keys, Vault transit and a signed asset. The capture script creates a timestamped directory under `/tmp`. Keep a protected copy of reports you need. These files describe only the services and settings used for that run. Run `down.sh` when you finish, including after a failed check.

## Embeddings, reranking and retrieval

The [example model service](https://github.com/onfire7777/Mnemosyne/blob/main/services/embedding/README.md) exposes `POST /embed`, `POST /rerank` and `GET /health`. Check the active model, backend and output dimensions. Its deterministic fallback is useful for testing the connection. Evaluate search quality with the intended model and corpus. Changing the embedding model can require rebuilding vectors even when the dimensions match.

For PostgreSQL, `--lexical-provider` and `--graph-provider` default to `postgres`. Select `command` only with the matching adapter command configured. A backend label alone cannot activate a different retrieval implementation. Test provider behavior with `mneme provider-check --help` and the [configuration guide](Configuration).

## Service topology

The [production Compose file](https://github.com/onfire7777/Mnemosyne/blob/main/infra/docker-compose.prod.yml) separates the edge proxy, application and streaming services, consolidator, data stores and model services. It also defines identity, certificate, object storage, monitoring and operator services. Check the active profiles, mounted secrets, network access and actual endpoints in your deployment. Some components are optional.

Before taking traffic, confirm that the service can restore data, enforce owner boundaries, process background work and report failures. Use [the operations guide](Operations-and-Production-Preflight) to distinguish a ready configuration from a completed production run.
