# Roadmap & Status

**As of the current `main`:** ~**82 %** blended complete, **6 / 6 headline SLOs proven**, all **7 §31 invariant rails enforced**. The remaining ~18 % is **Tier-B operational evidence against real infrastructure — not missing code.**

Authoritative sources in the repo: `docs/STATE-OF-COMPLETION.md`, `docs/ROADMAP-TO-100.md`, `docs/BLUEPRINT-COMPLETION-PLAN.md`, `eval/reports/KEYSTONE_PROOF.md`.

## Completion model: Tier A vs Tier B

```mermaid
flowchart LR
    subgraph A["Tier A — source correctness (DONE)"]
        A1["engine + projections wired"]
        A2["6/6 SLOs proven"]
        A3["7/7 §31 rails enforced"]
        A4["local + clean-Postgres validated"]
        A5["real-provider compose wired"]
    end
    subgraph B["Tier B — real-infra evidence (REMAINING ~18%)"]
        B1["operator-run deployment-soak"]
        B2["release-audit --require-production-validated"]
        B3["10 parity rows B1–B10 → Done"]
    end
    A --> B --> V["v1.0 sign-off"]
```

- **Tier A (mandatory source correctness) — closed.** All blueprint source wirings implemented; the engine, projections, retrieval, calibration, security, and learning paths are complete and tested; the SLOs are empirically proven on real retrieval/calibration paths; real-provider Docker stacks (Keycloak/Vault/C2PA) are wired and validated locally.
- **Tier B (real-infrastructure operational evidence) — remaining.** Ten parity-audit rows (B1–B10) require *operator-captured* evidence that a live deployment behaves correctly against **real** ParadeDB, IdP/Keycloak, Vault/KMS, C2PA, and embedding/reranker endpoints — produced by running `deployment-soak --evidence-dir` then `release-audit --require-production-validated --require-provider-forbid-local`. This flips the 10 `Partial` rows to `Done` and triggers v1.0 sign-off.

> The key distinction: Tier B is **evidence, not engineering**. The behavior is implemented and unit/integration-tested; what's outstanding is signed, redacted proof captured against production infrastructure.

## Headline SLO scoreboard (all PASS)

| SLO | Target | Result |
|---|---|---|
| Recall@k | ≥ 0.80 | **0.977** |
| nDCG@k | ≥ 0.80 | **0.983** |
| G2 context-lift @ ≤10 % tokens | ≥ +0.15 | **+0.208 @ 7 %** |
| Poison-block (G7) | ≥ 0.95 | **1.0** |
| ECE (calibration) | ≤ 0.05 | **0.0063** |
| Fast-path P95 latency | ≤ 300–400 ms | **149.5 ms** |

Detail + sources: **[[Calibration and Evaluation]]**.

## Known gaps & follow-ups

- **Hard multi-hop QA** answer synthesis (recall/nDCG ≈ 0.625/0.594) — a measurement/answer-synthesis nuance rather than an index-quality regression; tracked separately from the headline retrieval SLOs.
- **Embedding service throughput** — the optional embedding service is a concurrency bottleneck under load; GPU/batching is the optimization path (does not affect the proven warm P95).
- **Optional A11 (hosted-MCP transport evidence)** — only required if the v1.0 bar demands hosted-endpoint proof; local readiness is already proven.

## The Tier-B checklist (B1–B10)

Each row is closed by capturing redacted evidence with the matching check (see **[[CLI Reference]]** / **[[Deployment and Infrastructure]]**):

| Row | Area | Closing check |
|---|---|---|
| B1 | Real lexical/graph backends (ParadeDB / Apache AGE) | `retrieval-ops-check` |
| B2 | Real IdP / Keycloak tenant isolation + auth | `auth-ops-check` |
| B3 | Vault / KMS lifecycle + crypto-shred | `privacy-ops-check` |
| B4 | C2PA provenance operations | `provenance-ops-check` |
| B5 | Embedding / reranker endpoints (non-local) | `provider-check` (forbid-local) |
| B6 | Entity resolver | `provider-check` / `consolidation-ops-check` |
| B7 | Consolidation model-backed pipeline | `consolidation-ops-check` |
| B8 | Worker supervision / observability | `worker-ops-check` |
| B9 | Multimodal retrieval | `multimodal-ops-check` |
| B10 | TLS lifecycle / MCP runtime | `tls-lifecycle-ops-check`, `mcp-ops-check` |

Final gate:
```bash
python -m mnemosyne.cli deployment-soak --soak-manifest ./deployment-soak.json --evidence-dir ./soak-evidence
python -m mnemosyne.cli release-audit  --evidence-manifest ./soak-evidence/manifest.json \
  --require-production-validated --require-provider-forbid-local
```

## How to read project status quickly

```bash
sed -n '1,80p' docs/STATE-OF-COMPLETION.md   # scoreboard + rail audit
sed -n '1,80p' docs/ROADMAP-TO-100.md         # tiered path to 100%
cat eval/reports/KEYSTONE_PROOF.md            # SLO proof summary
```

See **[[Development Guide]]** for the contribution workflow that keeps these green.
