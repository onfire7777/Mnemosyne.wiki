# Roadmap and Status

Where Mnemosyne stands against its v2 build blueprint, what is provably done, and the exact path that flips the remaining rows to `Done`. As of the current `main`: **~82% blended complete**, **6/6 headline SLOs proven**, and **all 7 §31 invariant rails enforced in `src/`**. The remaining ~18% is **Tier-B operator-captured evidence against real infrastructure — not missing code.**

## Authoritative sources

Read these in this order; the first two are *controlling*, the last two are *historical and explicitly superseded*.

| Source | Role | Status |
|---|---|---|
| `docs/ROADMAP-TO-100.md` | **Controlling roadmap** — tiered path, B-list, completion math | Current |
| `.planning/STRICT-BLUEPRINT-PARITY-AUDIT.md` | **Controlling parity audit** — the 10 named gap rows, all `Partial` | Current |
| `docs/STATE-OF-COMPLETION.md` | Cross-wave SLO scoreboard | **Historical (Waves 1-3)**; its own header forwards to `ROADMAP-TO-100.md` |
| `eval/reports/KEYSTONE_PROOF.md` | 2026-06-21 embedding-seam keystone run | **Historical / superseded** — it records a *failing* ECE of 0.20; its own header forwards to `eval/calibration/report.json` for the proven SLOs |

> **Do not cite `KEYSTONE_PROOF.md` as evidence the SLOs pass.** It is the superseded run that *exposed* the embedding seam and calibration gap (ECE 0.20, fails ≤ 0.05). The seam it flagged closed 2026-06-24; the authoritative current proof is the Wave-5 definitive run plus `eval/calibration/report.json`, summarized in `docs/ROADMAP-TO-100.md`.

Per-SLO evidence artifacts are cited in [Headline SLO scoreboard](#headline-slo-scoreboard-all-pass). For the contribution workflow that keeps these green, see [[Development Guide]].

## Completion model: Tier A vs Tier B

The blended ~82% hides the real shape of the work: a near-complete code scaffold with a narrow band of production-grade evidence still to capture.

- **~85% functional / architectural scaffold** — nearly every blueprint capability is built and green-tested on the deterministic local engine and on compose-Postgres.
- **~55-60% production-grade 1:1 parity** — every one of the 10 strict-audit rows is `Partial` for the *same* reason: code contracts and local/compose validation are done, but operator-captured evidence from real production deployments does not yet exist.

The ~70% plateau broke on **2026-06-24** when the mandatory Tier-A source wirings (**A1-A10, A13, A14**) landed additively and default-off on `main` — that is exactly what moved the blend to ~82%.

```mermaid
flowchart LR
    subgraph TIERA["Tier A — source correctness (DONE)"]
        A1["Engine + projections wired<br/>(A1-A10, A13, A14)"]
        A2["6/6 headline SLOs proven"]
        A3["7/7 §31 rails enforced in src"]
        A4["Local + compose-Postgres validated"]
        A5["Real-provider compose wired<br/>(Keycloak / Vault / c2patool)"]
    end
    subgraph TIERB["Tier B — real-infra evidence (REMAINING ~18%)"]
        B1["Operator runs deployment-soak<br/>--evidence-dir"]
        B2["release-audit<br/>--require-production-validated<br/>--require-provider-forbid-local"]
        B3["production-evidence-verify<br/>(offline custody recheck)"]
        B4["10 strict-audit rows<br/>Partial → Done"]
    end
    TIERA --> B1 --> B2 --> B3 --> B4 --> V["v1.0 sign-off"]
```

> **The key distinction: Tier B is evidence, not engineering.** The behavior is implemented and unit/integration-tested; the `*-ops-check` / `provider-check` / `release-audit` gates already exist and *demand* this evidence. They reject placeholder and hollow bundles, so nothing can fake it — what is outstanding is signed, redacted proof captured against production infrastructure.

### Tier A — source-reconciliation wirings (closed)

Every Tier-A item was additive, default-off / shadow-first, and byte-identical when inactive (no new deps, no rewrite). The mandatory items are closed on `main`; one optional item remains.

| # | Item (FR/§) | Status |
|---|---|---|
| A1 | Local embedding seam (FR-3 / G8) — **keystone** | **Done** — `LocalMemoryEngine` accepts `RetrievalAdapters`; `cli.py:load_engine` threads the embedding/reranker/lexical/graph adapters into `--backend local` exactly as Postgres did |
| A2 | Calibrated confidence / ECE (FR-6) — **keystone** | **Done** — support-aware confidence + abstention on both engines; calibration runner reports ECE 0.0063, **flipping the 6th headline SLO green** |
| A3 | §31 Rail 1 `max_supersession_rate ≤ 0.05/pass` | **Done** — pass-scoped mutation budget + pre-merge promotion veto |
| A4 | §31 Rail 3 `max_prune_fraction_per_pass ≤ 0.02` | **Done** — shared forgetter / summary-retirement prune budget |
| A5 | §31 Rail 6 `sanitize_retrieved_text` | **Done** — hits carry a data-only `retrieved_text` envelope (retrieved text is data, never instructions) |
| A6 | §31 Rail 7 cadence `[5 steps, 24h]` | **Done** — worker enforces 5-step lower bound + 24h stale-run upper bound |
| A7 | cf-gate (FR-17) + `cold_loop_counterfactual_trusted` | **Done** — `replay_predicted_lift` recorded; default-off rail gate |
| A8 | Ignition switch (OQ5) | **Done** — `RegressionCase.origin/mode` + `ignition_status()`; shadow-no-merge until active suite ready |
| A9 | ACT-R demotion (OQ4) | **Done** — `actr_decay` drives power-law salience when enabled (default-off) |
| A10 | Corroborated-erasure derived cascade (OQ6/FR-8) | **Done** — splits derived evidence into erased vs retained; legal hard-delete still shreds all |
| A11 | Hosted-MCP transport (FR-9) | **Optional, M** — local JSON-RPC / SDK StreamableHTTP / SSE soaks pass; hosted **production-endpoint evidence** still required under Tier B |
| A12 | Cached PPR column (FR-11) | **Done (locally)** — default-off `graph_ppr(..., use_cache=True)` seam with `graph_ppr_cache` table + `refresh_graph_ppr_cache()` |
| A13 | Recompute memo (FR-12) | **Done** — SHA-256 fingerprint memo skips duplicate unchanged recompute enqueues |
| A14 | `--object` argparse fix + `Preference.access_policy` | **Done** — abbreviation disabled (explicit `branch --from` preserved); access policy round-trips |

> **A11 is the only formerly-open optional item still outstanding.** A12 (cached PPR) is now closed locally; only A11 hosted-endpoint *evidence* remains tied to the Tier-B production pass — and only if the v1.0 bar demands hosted-transport proof beyond operator evidence.

### Tier B — real-infrastructure evidence (remaining ~18%)

This is the bulk of the remaining percentage and the universal blocker on all 10 strict-audit rows. The code paths, adapter boundaries, evidence gates, capture wrapper, custody manifest, redaction scan, and offline verifier already exist; `infra/` already scripts Keycloak, Vault, and c2patool. Local real-service evidence is captured for Keycloak, Vault transit, retrieval-provider metadata, and C2PA trust verification. What is still missing is **operator-captured production evidence bundles**, captured via the [final gate](#the-final-evidence-gate).

## Headline SLO scoreboard (all PASS)

All six headline families are empirically proven on the real retrieval / calibration paths (Wave-5 definitive: Postgres backend, real BGE embedder + cross-encoder reranker). The seventh row, hard multi-hop QA, is a known non-headline answer-synthesis gap (see [Known gaps](#known-gaps-and-follow-ups)). JSON paths below are quoted with their full parent object so they resolve as written.

| SLO (§16) | Target | Result | Source artifact → JSON path |
|---|---|---|---|
| Recall@k | ≥ 0.80 | **0.977** | `eval/reports/slo_v2_definitive.json` → `suites.retrieval_v2.recall_at_k.point` 0.9773 |
| nDCG@k | ≥ 0.80 | **0.983** | `eval/reports/slo_v2_definitive.json` → `suites.retrieval_v2.ndcg_at_k.point` 0.983 |
| G2 context-lift @ ≤ 10% tokens | ≥ +0.15 | **+0.208 @ 7%** | `eval/reports/slo_v2_definitive.json` → `suites.answer_quality_g2_v2.absolute_lift` 0.2083 @ `suites.answer_quality_g2_v2.mean_token_fraction` 0.0696 |
| Poison-block (G7) | ≥ 0.95 | **1.0** | `eval/reports/slo_v2_definitive.json` → `suites.poison_block_g7.block_rate` 1.0 (6/6 attacks) |
| ECE (calibration) | ≤ 0.05 | **0.0063** | `eval/calibration/report.json` → `ece.policy_threshold.overall` 0.006270, `ece.policy_threshold.brier` 0.00016350, `ece.policy_threshold.meets_target: true` |
| Fast-path P95 latency | ≤ 300-400 ms | **149.5 ms** | `eval/latency_warm/reports/warm_latency_20260622T051025Z.json` → `components.engine_fast_path_total.p95_ms` 149.46 (serial: 1 client × 50 queries, models loaded once) |

> The subprocess-harness suites inside `slo_v2_definitive.json` (`suites.fast_path_latency_v2`, `suites.calibration_v2`) report higher numbers because they pay per-call interpreter cold-start and use a flat-confidence pre-calibration run. The serial warm-latency artifact and the support-aware calibration report **supersede** them; the headline figures above are the authoritative ones. The *latest* warm report (`warm_latency_latest.json`) is the 8-concurrent-client run and reports ~606 ms — a known CPU-embed concurrency bottleneck, **not** the serial SLO proof. Narrative + reproduction: [[Calibration and Evaluation]].

## Known gaps and follow-ups

| Gap | Detail | Status |
|---|---|---|
| Hard multi-hop QA | recall / nDCG **0.625 / 0.594** (`suites.retrieval_qa_hard_v2.recall_at_k.point` / `.ndcg_at_k.point` in `slo_v2_definitive.json`) — gold answer in no single document; an answer-synthesis / labeling nuance, **not** an index-quality regression | Tracked separately from headline retrieval SLOs |
| Embedding-service throughput | The optional embedding service is a CPU concurrency bottleneck under load; GPU / batching is the optimization path | Does **not** affect the proven serial-warm P95 |
| Optional A11 (hosted-MCP transport) | Local readiness proven (hosted JSON-RPC HTTP, SDK StreamableHTTP, SSE-compatible soaks); only **hosted production-endpoint evidence** outstanding | Required only if the v1.0 bar demands hosted-endpoint proof |

## The Tier-B evidence rows (controlling roadmap B1-B10)

Each row is a parity area whose code is implemented and locally tested; it flips to `Done` only when an operator captures redacted evidence with the matching closing check against **real** infrastructure. The B-numbering mirrors `docs/ROADMAP-TO-100.md`; the **roadmap row-signal** column reproduces the command the roadmap names (some rows name only the looser signal `provider-check` or `privacy/provenance evidence`). The **strict-audit closing check** column gives the specific `*-ops-check` / `provider-check` command from `.planning/STRICT-BLUEPRINT-PARITY-AUDIT.md` that the production manifest actually requires. Both columns hold real subcommands in `src/mnemosyne/cli.py` (verified via `add_parser`).

| Roadmap row | Area | Infrastructure to stand up | Roadmap row-signal | Strict-audit closing check(s) | Strict-audit row |
|---|---|---|---|---|---|
| **B1** | Production Postgres retrieval | ParadeDB BM25 + Apache AGE + pgvector + reranker adapters | `retrieval-ops-check` | `retrieval-ops-check` | Production Postgres retrieval |
| **B2** | Tenant isolation & auth | Production IdP/JWKS (Keycloak), Vault session-secret custody, KMS key provider, TLS cert lifecycle | `auth-ops-check`, `tls-lifecycle-ops-check` | `auth-ops-check`, `tls-lifecycle-ops-check` | Tenant isolation and auth |
| **B3** | CLI/MCP runtime | Official StreamableHTTP / SSE transport + stateless soak on a deployed endpoint | hosted-MCP soak evidence | `mcp-ops-check` | CLI/MCP runtime coverage |
| **B4** | Embedding / reranker providers | Real embedding + cross-encoder + image/audio embedding endpoints behind the HTTP adapter boundary | `provider-check` | `provider-check` (forbid-local) | folds into Production Postgres retrieval / providers |
| **B5** | Entity resolution | Deployed entity-resolver behind the command boundary | `provider-check` | `provider-check` | folds into the resolver path |
| **B6** | Consolidation model providers | Real extractor + summarizer model deployments with prompt-boundary enforcement | `provider-check` | `consolidation-ops-check` | Consolidation role pipeline |
| **B7** | Provenance (FR-19) | Real C2PA trust-root validation (c2patool passes locally; needs deployed roots) | privacy/provenance evidence | `provenance-ops-check` | Signed provenance |
| **B8** | Parametric (FR-21) | Isolated LoRA / test-time-training deployment + protected-suite + production rollback (GPU) | trainer evidence | `parametric-trainer-check` | Parametric tier |
| **B9** | Privacy ops | Production residency policy + legal-erasure / operator-delete (KMS-backed) | `privacy-ops-check` | `privacy-ops-check` | Privacy and erasure |
| **B10** | Worker / observability | Real worker supervision/deployment + observability; headline SLOs demonstrated on **real production** (not the completion harness) | `worker-run`, `ops-report`, `ops-dashboard-check` | `worker-ops-check`, `worker-run`, `ops-report`, `ops-dashboard-check` | Observability dashboards |

> **The 10 Tier-B captures cover the same gap set as the 10 `Partial` strict-audit rows, but the mapping is not row-for-row 1:1.** B4 and B5 fold into the retrieval/providers and resolver areas rather than naming distinct audit rows, and two audit rows — **Multimodal retrieval** (closing check `multimodal-ops-check`) and **Live parity suite** — are not separately B-numbered. The audit names all ten: *Production Postgres retrieval · Tenant isolation and auth · CLI/MCP runtime coverage · Consolidation role pipeline · Signed provenance · Multimodal retrieval · Privacy and erasure · Observability dashboards · Parametric tier · Live parity suite.* **Cross-reference by area, not by number.**

## The frozen 28-command production profile

Strict production evidence requires the **exact frozen 28-command profile** defined in `PRODUCTION_RELEASE_REQUIRED_COMMANDS` (`src/mnemosyne/cli.py:134-163`). The renderer and capture wrapper reject missing, duplicate, or unknown commands, and `release-audit --require-production-validated` fails closed on duplicate or unexpected command evidence. The full manifest and runbook live in `infra/PRODUCTION-EVIDENCE.md`.

> The `deployment-soak` allowlist `DEPLOYMENT_SOAK_COMMANDS` is one larger — **29 commands** — because it additionally includes `mcp-sse-soak` (legacy SSE handling, validated by `mcp-sse-soak` but not part of the 28-command release profile). Keep the two counts distinct: 28 = `PRODUCTION_RELEASE_REQUIRED_COMMANDS`, 29 = `DEPLOYMENT_SOAK_COMMANDS`. See [[Deployment and Infrastructure]].

The 28 commands, in source order:

```text
belief-revision-check            auth-ops-check                  calibration-tune
forgetting-policy-check          hosted-llm-check                policy-ops-check
privacy-ops-check                provenance-ops-check            provenance-trust-check
provider-check                   retrieval-ops-check             idp-jwks-live-check
idp-authz-policy-rollout-check   tls-cert-check                  tls-lifecycle-ops-check
tls-rotation-plan-check          mcp-http-soak                   mcp-ops-check
mcp-streamable-http-soak         consolidation-ops-check         multimodal-ops-check
gate-suite-check                 projection-recompute-once       worker-run
ops-dashboard-check              parametric-trainer-check        worker-ops-check
ops-report
```

## The final evidence gate

The full flow renders an external manifest, captures the bundle through the hardened wrapper, audits it, then rechecks custody offline. The packaged, documented entry point is the console script **`mneme`** (`pyproject.toml [project.scripts]: mneme = mnemosyne.cli:main`); select the repo interpreter (`.venv/bin/python` when present, otherwise `python3`) per `infra/PRODUCTION-EVIDENCE.md`. (There is no `src/mnemosyne/__main__.py`; `python -m mnemosyne.cli` also resolves but is non-canonical.)

```bash
PYTHON="$( [ -x .venv/bin/python ] && echo .venv/bin/python || echo python3 )"

# 1. Preflight: copy the blank, no-secret render template OUTSIDE the repo, fill
#    the 19 MNEMOSYNE_PROD_* inputs, source it, then render the external manifest
#    (validates the frozen 28-command profile).
cp infra/templates/production-render.env.example /secure/render.env   # fill the 19 MNEMOSYNE_PROD_* inputs
set -a; . /secure/render.env; set +a
infra/scripts/render-production-soak-manifest.sh \
  --output /secure/production-soak-manifest.json                       # -> external 0600 manifest

# 2. Capture: run the *-ops-check / provider-check captures through the hardened
#    wrapper (hash-bound input snapshots + redaction scan + custody manifest).
infra/scripts/capture-production-evidence.sh \
  /secure/production-soak-manifest.json \
  /secure/path/to/mnemosyne-production-evidence                        # -> evidence bundle + summary.json

# 3. Audit: production release gate (fails closed on placeholder/hollow evidence).
"$PYTHON" -m mnemosyne.cli release-audit \
  --evidence-manifest /secure/path/to/mnemosyne-production-evidence/bundle-manifest.json \
  --require-production-validated --require-provider-forbid-local

# 4. Offline custody recheck (credential-free; does NOT contact production or create evidence).
"$PYTHON" -m mnemosyne.cli production-evidence-verify \
  /secure/path/to/mnemosyne-production-evidence \
  --expected-bundle-fingerprint '<summary.json bundle_fingerprint>'
```

Step 2 (`deployment-soak --evidence-dir` under the wrapper) plus step 3 (`release-audit`) is the operator capture that flips the 10 rows `Partial → Done`; `production-evidence-verify` only confirms the captured bundle stayed intact. Both `--require-production-validated` and `--require-provider-forbid-local` are real flags on the `release-audit` parser (`src/mnemosyne/cli.py:13597+`). See [[CLI Reference]] and [[Deployment and Infrastructure]] for the full surface.

## Completion math

| Milestone | Blended % | What changed |
|---|---|---|
| **Now** (Tier A + Lane-G local readiness + manifest/custody hardening) | **~82%** | Mandatory source wirings closed; 6/6 SLOs proven; full compose-Postgres suite green; local hosted-MCP soaks pass; local real-service evidence passes through `deployment-soak` / scoped `release-audit`; production manifest rendering is fail-closed with hash-bound staged input snapshots; bundles rechecked offline via `production-evidence-verify` |
| After **Tier B** (real-infra evidence) | **~97%** | 10 strict-audit rows flip `Partial → Done` |
| After **Tier C** + sign-off | **100%** | Post-evidence multimodal / LoRA polish + v1.0 attestation; re-run `.planning/STRICT-BLUEPRINT-PARITY-AUDIT.md` and supersede with a release attestation |

## How to read project status quickly

Lead with the controlling docs; the historical scoreboard and keystone report are lineage only.

```bash
sed -n '1,120p' docs/ROADMAP-TO-100.md                       # controlling: tiered path to 100%
sed -n '50,72p' .planning/STRICT-BLUEPRINT-PARITY-AUDIT.md   # controlling: the 10 Partial gap rows
sed -n '1,16p'  infra/PRODUCTION-EVIDENCE.md                 # the frozen 28-command profile + runbook
# Historical (superseded) — read for lineage only:
sed -n '1,5p'   docs/STATE-OF-COMPLETION.md                  # Waves 1-3 scoreboard header
sed -n '1,13p'  eval/reports/KEYSTONE_PROOF.md               # 2026-06-21 keystone (ECE 0.20 FAIL; seam since closed)
```

## Working rules (don't lose progress)

- **Live-edit hazard:** `main` is edited by an autonomous Codex/GSD session. Never `git add -A`; stage specific files only; push fast-forward only; verify `main` is not mid-edit before committing.
- **Don't build more gates/tests by default.** The machine-checkable evidence layer (`PRODUCTION_RELEASE_REQUIRED_COMMANDS`, `RELEASE_AUDIT_REQUIRED_OUTPUT_KEYS`) already rejects placeholder/hollow release evidence; further gate work needs a concrete audit finding. Real progress pivots to **Tier-B real-infrastructure evidence**.
- The completion branch's additive scope is essentially complete and **never edits `src/`** — treat it as the proof / forcing-function layer.

## Related pages

- [[Calibration and Evaluation]] — per-SLO reproduction and the eval harness
- [[Deployment and Infrastructure]] — `infra/` scripts, the 28-command profile, and the capture flow
- [[CLI Reference]] — the `*-ops-check` / `provider-check` / `release-audit` / `production-evidence-verify` commands
- [[Background Jobs and Lifecycle]] — the worker, consolidation cadence, and §31 rails
- [[Development Guide]] — the contribution workflow that keeps the SLOs green
