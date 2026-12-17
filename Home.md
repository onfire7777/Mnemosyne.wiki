# Mnemosyne

Mnemosyne gives AI agents a memory they can share and check. A user can tell one client that a workshop moved from Tuesday to Thursday, then ask another client when it meets. The useful answer is *Thursday*, with a source. For a question about the original schedule, Tuesday still matters.

Mnemosyne stores the source and tracks what each later statement changes. It can retrieve evidence, assemble context, show where an answer came from, and abstain when the available evidence is insufficient. The model that uses the context still matters.

**[Try a local example](Getting-Started) · [Connect two clients](https://github.com/onfire7777/Mnemosyne/blob/main/docs/shared-profiles.md) · [Browse the command line](CLI-Reference) · [Use MCP](MCP-Server-and-Tools)**

## Choose a setup

| Goal | Where to start |
| --- | --- |
| Try recall on one computer | [Use a disposable SQLite store](Getting-Started#save-and-find-one-note). The core needs no model account. |
| Use several assistants with the same history | [Create one personal profile](Getting-Started#connect-your-assistants). Assign a separate agent identity to each client. |
| Embed memory in a Python application | [Follow a request through the engine](Architecture-Overview) and [choose storage](Engine-Internals). |
| Connect a client running elsewhere | [Host a profile](https://github.com/onfire7777/Mnemosyne/blob/main/docs/shared-profiles.md) and read the [deployment guide](Deployment-and-Infrastructure). |
| Check a correction, forgotten note or missing answer | Follow the [memory pipelines](Memory-Pipelines), inspect the [data model](Data-Model), then [check visibility](Security-Privacy-and-Provenance). |
| Operate a service | Review [configuration](Configuration), [maintenance](Background-Jobs-and-Lifecycle) and [production checks](Operations-and-Production-Preflight). |
| Measure quality or change the code | Read [calibration and evaluation](Calibration-and-Evaluation), [development](Development-Guide) and [project status](Roadmap-and-Status). |

## How the pieces work together

1. **Capture.** A source has content, a source identifier, an author, timing and rules for access. Capture can also project direct user statements into facts and relationships.
2. **Recall.** Search can combine text matching, vectors and graph links. Ranking and evidence checks help decide which sources belong in an answer. A text match alone can still leave a question unanswered.
3. **Correct.** A later claim can replace a value without losing its history. The original source, the time the fact applied and the time Mnemosyne learned it are separate.
4. **Learn.** Eligible experience can become proposals for facts, lessons and procedures. The system evaluates proposed changes against the applicable checks. A suggestion from a model is evidence of what the model said.
5. **Control retention.** Working memory, future intentions, durable evidence and learned procedures have different lifetimes. Review the [privacy guide](Security-Privacy-and-Provenance) before exporting data or changing retention.

## What ships in the repository

The [project manifest](https://github.com/onfire7777/Mnemosyne/blob/main/pyproject.toml) declares version **1.7.0**, Python **3.12+** and the `mneme` and `mneme-mcp` entry points. The [license](https://github.com/onfire7777/Mnemosyne/blob/main/LICENSE) is Apache 2.0. Install from this repository. [Another project uses the same distribution name on PyPI](https://github.com/onfire7777/Mnemosyne/blob/main/docs/coordination/2026-10-04-distribution-name-collision.md).

| Backend | Typical use | Persistence |
| --- | --- | --- |
| Local | Unit tests, small applications and an explicit file for a CLI demo | In memory or a configured file |
| SQLite | One personal profile shared by clients on a machine | Per-tenant database files in a store directory |
| PostgreSQL | A database service with concurrent clients | Managed by PostgreSQL, with pgvector for vector support |

SQLite works with the core Python installation. Optional dependencies add the MCP SDK, PostgreSQL driver, local semantic embeddings, Rust acceleration and other features. Connecting a second model to the same owner and store lets it recall the existing history. A separate store needs an explicit migration, import or authorized sync.

## How to read results

The [README](https://github.com/onfire7777/Mnemosyne#results) links measurements to the runs that produced them. A retrieval score says whether relevant sources were found. A reader score also depends on the model answering the question. Local timing, a release check and evidence about a deployed service each answer a different question. For a current installation, start with `mneme profile doctor` and a real cross-client read.

[Glossary](Glossary) · [Documentation index](https://github.com/onfire7777/Mnemosyne/blob/main/docs/README.md) · [Source repository](https://github.com/onfire7777/Mnemosyne)
