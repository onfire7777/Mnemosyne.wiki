# How Mnemosyne carries a memory between clients

Suppose you tell one assistant “My workshop is in Oakland.” You later tell another “I moved my workshop to Berkeley last month.” A third client asks where it is now. The useful answer is Berkeley, with a reference to the correction. A question about the previous location still needs the older evidence. If the clients use different stores or owners, the second statement may be invisible to the third.

That example crosses four boundaries. The profile selects a store and a subject. Capture records who said what and when. Retrieval selects the evidence this reader can use. A client or answer provider turns the selected evidence into a reply.

## System context

```mermaid
flowchart TD
    A["CLI or Python application"] --> T["MemoryTools or engine API"]
    B["MCP client"] --> M["MCP server and session checks"]
    C["Host hooks"] --> L["Learning runtime"]
    M --> T
    T --> L
    T --> E["Local, SQLite or PostgreSQL engine"]
    L --> E
    E --> S["Evidence and derived records"]
    E --> P["Shared retrieval pipeline"]
    P --> D["Lexical, vector and graph adapters"]
    P --> R["Ranked evidence, provenance and uncertainty"]
    T --> K["Optional skills and books store"]
    T --> F["Optional reflection provider"]
    F --> V["Citation checks and supported answer"]
```

A client can connect to the same profile as another client. That gives it access according to its identity and permissions. Its own transcript, settings, active context window and ability to run hooks still belong to that client.

## Where to enter

| Caller | First stop | Use it for |
| --- | --- | --- |
| Personal assistant | [Shared profiles](https://github.com/onfire7777/Mnemosyne/blob/main/docs/shared-profiles.md) | Give clients an absolute store path, stable owner and separate agent labels. |
| Script or operator | [CLI reference](CLI-Reference) | Capture, inspect, migrate, evaluate or maintain a store. |
| MCP client | [Server and tools](MCP-Server-and-Tools) | Negotiate the tools a particular connection can call. |
| Python integration | [MemoryTools](https://github.com/onfire7777/Mnemosyne/blob/main/src/mnemosyne/mcp_tools.py) | Apply the same high-level operations used by the server. |
| Storage implementer | [Engine contract](https://github.com/onfire7777/Mnemosyne/blob/main/docs/ENGINE-CONTRACT.md) | Implement a storage operation and check its behavior across engines. |
| Agent host | [Host integration](https://github.com/onfire7777/Mnemosyne/blob/main/docs/learning-host-integration.md) | Connect the start and end of a turn to learning receipts and observed outcomes. |

The [project manifest](https://github.com/onfire7777/Mnemosyne/blob/main/pyproject.toml) defines the `mnemosyne-memory` distribution, the `mneme` and `mneme-mcp` commands, optional dependencies and the Hermes provider entry point. Python 3.12 or later is required. The optional `native` extra builds the Rust extension from this repository.

## What persists

| Layer | Examples | How to reason about it |
| --- | --- | --- |
| Evidence | A direct user statement, imported message, document segment or tool result | Check its source, authority, time, ownership and current visibility. |
| Derived memory | A preference, relation, assertion or indexed passage | Follow the supporting source identifiers. A projection can become stale when a source changes. |
| Short-lived state | A working item or a pending intention | Use the appropriate session or owner scope. Reading a due intention does not fire it. |
| Experience | A delivery receipt, episode, outcome or learned procedure | Distinguish what the agent received, what it used and what actually worked. |
| Saved answer | A mental model and its refresh state | Check freshness and supporting citations before reuse. Saved prose is advisory. |
| Skills and books | A revision, passage or outcome | Keep the skills database with the profile when backing up or moving clients. |

See the [data model](Data-Model) for physical tables and [memory pipelines](Memory-Pipelines) for the write, correction and recall sequences.

## Why results can differ

1. **Identity.** The same tool name can run under a different tenant, owner, branch, session or role. Establish those values before comparing outputs.
2. **Time.** When a fact was mentioned, when it was true and when it entered storage can be different. A current-state question and a historical one can legitimately rank different records first.
3. **Input.** An imported transcript, quoted example and explicit user correction have different provenance. An application must pass the correct source fields.
4. **Search and answer generation.** Embedding, reranking and answer providers are independently configurable. Inspect the returned sources before changing a model.
5. **Retention.** Expired state, erased evidence and a stale derived answer need different remedies. Follow [retention and provenance](Security-Privacy-and-Provenance).

## Change one layer at a time

When comparing an optimization, hold the source set, branch, clock, provider configuration, filters and requested result count constant. Compare returned IDs, order, source spans, scores, citations, abstentions and access decisions. Then measure the time and peak memory of the operation you changed. The [evaluation guide](Calibration-and-Evaluation) separates these checks from benchmark claims.

[Engine internals](Engine-Internals) · [Background jobs](Background-Jobs-and-Lifecycle) · [Development](Development-Guide) · [Repository architecture diagrams](https://github.com/onfire7777/Mnemosyne/blob/main/docs/ARCHITECTURE-OVERVIEW.md)
