# Roadmap and Status

Where Mnemosyne stands against its v2 build blueprint, what is provably done, and the exact evidence that flipped the Tier-B rows to `Done`. As of the current `main`: **strict Tier-B production evidence is attested**, **6/6 headline SLOs are proven**, and **all 7 §31 invariant rails are enforced in `src/`**. The retained `capture-bc10` bundle passed `deployment-soak`, `release-audit`, and offline `production-evidence-verify` against the out-of-band fingerprint record.

## Current milestone: v2.0 — Public Benchmark and Memory Leadership

The Tier-B production-evidence attestation documented on the rest of this page closed the **v1.0** blueprint and remains the controlling v1.0 evidence. Active work is now the **v2.0** milestone, *Public Benchmark and Memory Leadership* (`.planning/ROADMAP.md`, `.planning/STATE.md`). Phase 12 remains open on operator measurement. Phase 13 source contracts and bounded scheduled-development CI are merged through PR #86, Phase 14–15 execution plans are frozen but gated, and Phase 16 source preparation is complete. PR #87 reconciled this lifecycle truth at `main@2ba4ed80`. No v2.0 official, public, or headline benchmark number is claimed here.

### v2.0 phases (10–16)

| Phase | Title | Scope | Status |
|---|---|---|---|
| **10** | Public Harness and Neutral Governance Foundation | Build M1.1 and L0 **without publishing a number** | Completed 2026-07-10 |
| **11** | Deterministic Public Retrieval Tracks | LongMemEval retrieval plus HippoRAG multi-hop deterministic measurement | Completed 2026-07-11 |
| **12** | Grounded Multi-Hop Answer Synthesis | Close Plan A S1 under public and private regression gates | In progress |
| **13** | External Benchmark Adapters and Scheduled CI | MemoryAgentBench, BEAM, and regression-only cadence | Source plan complete; official/cadence evidence open |
| **14** | Reproducibility Standard and Independent Reproduction | M2/M3 publication eligibility | Plan frozen; result-v2/evidence blocked |
| **15** | Memory Capability and Evidence Closure | Plan A S2–S5 capability, security, calibration, performance, scale, and research closure | Four plans frozen; dependency/evidence gated |
| **16** | Open Leaderboard Build and Launch | L1–L4 after PBPP and Part I gates | Source packages complete; launch gated |

### Merged since the v1.0 attestation (W2 / W3)

The **W3 prospective-memory and working-memory planes** are fully merged across the **Local, Postgres, and Sqlite** engines through **PR #39** as `main@0784340` (Phase 1 hardening had landed earlier via PR #37 `7a1db210`):

- **Prospective memory** exposes `schedule_intention` / `update_intention` / `cancel_intention` / `evaluate_due_intentions` / `list_intentions`. Scheduling (and working-seed writes) are **session-authenticated** and fail closed on the trust ceiling and write-taint, with **owner-bound cancellation**; every firing is audited and provenance-linked. Five trigger types are supported: `exact_time`, `time_window`, `event`, `condition`, `dependency_completion`.
- **Working memory** exposes `put_working` / `get_working` / `list_working` / `expire_working` / `working_promote`. Items are **not auto-promoted** to semantic memory; durable promotion runs only through an explicit `PromotionGate` decision.

The same merge also landed:

- the **W2 D5 signed deletion manifest** (`src/mnemosyne/deletion.py` + `deletion_manifest.py`, fail-closed `mnemosyne.deletion_manifest.v1` verify contract);
- the explicit cross-engine `assertion_id_map` branch-merge identity map; and
- the **W3 I0R signed-session public-action evaluator** (`eval/public/action_cli.py`) that drives the development-split `pm-bench-development`, `triggerbench-development`, and `working-memory-action-development` suites. These are `publishable:false` / `pbpp_headline_eligible:false` — internal/development sanity only, so **no public or headline benchmark claim changed**.

`CAP-012` and `CAP-013` are Complete and test-pinned by `tests/test_planning_traceability.py`. Column-level and contract detail: [[Data Model]], [[Engine Internals]], [[Memory Pipelines]], [[Security Privacy and Provenance]], [[Calibration and Evaluation]].

### Benchmark delivery merged through PR #87

PRs #79–#84 delivered the closed whole-memory ABI, deterministic M01/M03/M10
module slices, M12/M13 confirmations, M15 canonical replay, and the composed
M01–M03–M10 development vertical slice. PR #85 froze the Phase 13–15 execution
contracts. PR #86 added the fixed weekly/manual public-regression workflow, and
its input-free manual run `30561430522` passed; exact post-merge CI
`30561266140` also passed on `main@661343ce`.

Those are development-source and operability receipts. `BENCH-006` remains
Partial until official/upstream execution, rights, complete
provider/model/judge disclosure, and operator evidence exist. `BENCH-007`
remains Partial until a real scheduled event is retained; manual dispatch does
not prove cron execution. OFFICIAL-UPSTREAM and ENHANCED-SUCCESSOR protocols,
scores, ranks, and headlines remain separate.

### Phase 16 source preparation merged

PRs #65–#72 merged the closed result contract, contract hardening, append-only
signed run ledger, deterministic static renderer, signed publication path,
metric taxonomy, and fail-closed launch-readiness admission. These packages
prepare L1–L4 but do not complete Phase 16: real entrant bundles, measured
dimensions, PBPP/Part-I/Register-A evidence, identical treatment,
`operator-entry` labeling, and human publication approval remain open. The
controlling package list and requirement status live in `.planning/ROADMAP.md`
and `.planning/REQUIREMENTS.md`.

### Operator-gated — not claimed complete

The following remain **operator-gated** and are **not** claimed done; their evidence is measured / operator-owned work, never silently converted into a public claim:

- **W1** is unchanged: `CAP-003`, `BENCH-005`, and Plan 12-04 remain **partial** behind production-Postgres parity on `postgres-recursive-ppr`, runtime readiness, and grounded-reader development QA.
- **Phase 13** source and manual operability are delivered, but
  `BENCH-006` official/upstream evidence and the first real `BENCH-007`
  scheduled-cadence receipt remain open.
- **W4 / W5** external-adapter and compact-answering benchmark **GATEs** remain operator-gated and unchanged; the neutral-adapter suite and the compact-answering plane are **not** done. The W5 compact-answering sidecar skeleton `services/answering-ort` — a Rust ONNX (`ort`) service, custody/identity-gated (custody identity loaded from `ANSWERING_ORT_CUSTODY_*` env) — **landed on `main` 2026-07-23 via PR #42 (`074c101`) and PR #43 (`bd48b3e`)**, but it is a bounded, local-only skeleton that **fails closed with `runtime_unavailable`**: no model is loaded and no answering capability is claimed.
- **Phase 16 launch** remains gated even though its current source packages are
  merged. No real entrant result, measured leaderboard dimension, or public
  launch is claimed.
- Per the roadmap's **Carried Evidence Boundaries**: real provider default selection and runtime-flip evidence remain measured work; production cache and vector-backfill evidence remain operator-owned; negative/abstention caching and broader wheel adoption remain explicit work.

---

## v1.0 Tier-B production evidence

The remainder of this page documents the **completed v1.0 Tier-B attestation** (closed 2026-07-07 by `capture-bc10`), which is the foundation the v2.0 milestone builds on.

## Authoritative sources

Read these in this order; the first two are *controlling*, the last two are *historical and explicitly superseded*.

| Source | Role | Status |
|---|---|---|
| `docs/ROADMAP-TO-100.md` | **Controlling roadmap** — tiered path, B-list, completion math | Current |
| `.planning/STRICT-BLUEPRINT-PARITY-AUDIT.md` | **Controlling parity audit** — the 10 named Tier-B rows, now `Done` after `capture-bc10` | Current |
| `docs/STATE-OF-COMPLETION.md` | Cross-wave SLO scoreboard | **Historical (Waves 1-3)**; its own header forwards to `ROADMAP-TO-100.md` |
| `eval/reports/KEYSTONE_PROOF.md` | 2026-06-21 embedding-seam keystone run | **Historical / superseded** — it records a *failing* ECE of 0.20; its own header forwards to `eval/calibration/report.json` for the proven SLOs |

> **Do not cite `KEYSTONE_PROOF.md` as evidence the SLOs pass.** It is the superseded run that *exposed* the embedding seam and calibration gap (ECE 0.20, fails ≤ 0.05). The seam it flagged closed 2026-06-24; the authoritative current proof is the Wave-5 definitive run plus `eval/calibration/report.json`, summarized in `docs/ROADMAP-TO-100.md`.

Per-SLO evidence artifacts are cited in [Headline SLO scoreboard](#headline-slo-scoreboard-all-pass). For the contribution workflow that keeps these green, see [[Development Guide]].

## Completion model: Tier A and Tier B

The old blended-status model hid the real shape of the work: a near-complete code scaffold with a narrow band of production-grade evidence still to capture. That Tier-B band is now closed by `capture-bc10`.

- **Tier A source correctness** — closed on `main`: blueprint capabilities are built and green-tested on the deterministic local engine and compose/Postgres paths.
- **Tier B production evidence** — closed by `capture-bc10`: real operator-captured production evidence exists and passed custody verification.

The old ~70% plateau broke on **2026-06-24** when the mandatory Tier-A source wirings (**A1-A10, A13, A14**) landed additively and default-off on `main`.
The Tier-B blocker closed on **2026-07-07** when `capture-bc10` produced a green 29-command `deployment-soak`, `release-audit ok:true` with 0 findings, and `production-evidence-verify ok:true` with 0 findings against fingerprint `sha256:6dc117d6bb95e7a683915d432b2d2b21997133e9bfbd53624427a7317eeb2271`.

```mermaid
flowchart LR
    subgraph TIERA["Tier A — source correctness (DONE)"]
        A1["Engine + projections wired<br/>(A1-A10, A13, A14)"]
        A2["6/6 headline SLOs proven"]
        A3["7/7 §31 rails enforced in src"]
        A4["Local + compose-Postgres validated"]
        A5["Real-provider compose wired<br/>(Keycloak / Vault / c2patool)"]
    end
    subgraph TIERB["Tier B — real-infra evidence (DONE)"]
        B1["capture-bc10<br/>deployment-soak green"]
        B2["release-audit<br/>ok:true, 0 findings"]
        B3["production-evidence-verify<br/>ok:true, fingerprint matched"]
        B4["10 strict-audit rows<br/>Done"]
    end
    TIERA --> B1 --> B2 --> B3 --> B4 --> V["v1.0 sign-off"]
```

> **The key distinction: Tier B is evidence, not engineering.** The behavior is implemented and unit/integration-tested; the `*-ops-check` / `provider-check` / `release-audit` gates demand real retained evidence and reject placeholder/hollow bundles. `capture-bc10` is the retained signed/redacted production proof.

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

> **A11 hosted-endpoint evidence is no longer a separate Tier-B blocker.** Hosted transport proof is covered by the retained production evidence path; future transport work belongs to Tier-C or explicit follow-up acceptance.

### Tier B — real-infrastructure evidence (attested)

This was the universal blocker on all 10 strict-audit rows. The code paths, adapter boundaries, evidence gates, capture wrapper, custody manifest, redaction scan, and offline verifier all remain the acceptance mechanism. The missing production bundle now exists: `capture-bc10` passed the final gate and is the authoritative Tier-B evidence surface.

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

Each row is a parity area whose code is implemented and locally tested; it flipped to `Done` only after an operator captured redacted evidence with the matching closing check against **real** infrastructure. The B-numbering mirrors `docs/ROADMAP-TO-100.md`; the **roadmap row-signal** column reproduces the command the roadmap names (some rows name only the looser signal `provider-check` or `privacy/provenance evidence`). The **strict-audit closing check** column gives the specific `*-ops-check` / `provider-check` command from `.planning/STRICT-BLUEPRINT-PARITY-AUDIT.md` that the production manifest requires.

| Roadmap row | Area | Infrastructure to stand up | Roadmap row-signal | Strict-audit closing check(s) | Strict-audit row |
|---|---|---|---|---|---|
| **B1** | Production Postgres retrieval | ParadeDB BM25 + Apache AGE + pgvector + reranker adapters | `retrieval-ops-check` | `retrieval-ops-check` | Production Postgres retrieval |
| **B2** | Tenant isolation & auth | Production IdP/JWKS (Keycloak), Vault session-secret custody, KMS key provider, TLS cert lifecycle | `auth-ops-check`, `tls-lifecycle-ops-check` | `auth-ops-check`, `tls-lifecycle-ops-check` | Tenant isolation and auth |
| **B3** | CLI/MCP runtime | Official StreamableHTTP / SSE transport + stateless soak on a deployed endpoint | hosted-MCP soak evidence | `mcp-ops-check` | CLI/MCP runtime coverage |
| **B4** | Embedding / reranker providers | Real embedding + cross-encoder + image/audio embedding endpoints behind the HTTP adapter boundary | `provider-check` | `provider-check` (forbid-local) | folds into Production Postgres retrieval / providers |
| **B5** | Entity resolution | Deployed entity-resolver behind the command boundary | `provider-check` | `provider-check` | folds into the resolver path |
| **B6** | Consolidation model providers | Real extractor + summarizer model deployments with prompt-boundary enforcement | `provider-check` | `consolidation-ops-check` | Consolidation role pipeline |
| **B7** | Provenance (FR-19) | Real C2PA trust-root validation (c2patool passes locally; needs deployed roots) | privacy/provenance evidence | `provenance-ops-check` | Signed provenance |
| **B8** | Parametric (FR-21) | CPU-parametric self-hosted path accepted by ADR-002 + protected-suite + production rollback | trainer evidence | `parametric-trainer-check` | Parametric tier |
| **B9** | Privacy ops | Production residency policy + legal-erasure / operator-delete (KMS-backed) | `privacy-ops-check` | `privacy-ops-check` | Privacy and erasure |
| **B10** | Worker / observability | Real worker supervision/deployment + observability; headline SLOs demonstrated on **real production** (not the completion harness) | `worker-run`, `ops-report`, `ops-dashboard-check` | `worker-ops-check`, `worker-run`, `ops-report`, `ops-dashboard-check` | Observability dashboards |

> **The 10 Tier-B captures cover the same gap set as the 10 strict-audit rows, but the mapping is not row-for-row 1:1.** B4 and B5 fold into the retrieval/providers and resolver areas rather than naming distinct audit rows, and two audit rows — **Multimodal retrieval** (closing check `multimodal-ops-check`) and **Live parity suite** — are not separately B-numbered. The audit names all ten: *Production Postgres retrieval · Tenant isolation and auth · CLI/MCP runtime coverage · Consolidation role pipeline · Signed provenance · Multimodal retrieval · Privacy and erasure · Observability dashboards · Parametric tier · Live parity suite.* **Cross-reference by area, not by number.**

## The frozen 29-command production profile

Strict production evidence requires the **exact frozen 29-command profile** defined in `PRODUCTION_RELEASE_REQUIRED_COMMANDS`. The renderer and capture wrapper reject missing, duplicate, or unknown commands, and `release-audit --require-production-validated` fails closed on duplicate or unexpected command evidence. The full manifest and runbook live in `infra/PRODUCTION-EVIDENCE.md`.

> Current retained evidence uses a 29-command production profile. Keep older command-count references as historical only. See [[Deployment and Infrastructure]].

The 29 commands, in source order:

```text
belief-revision-check            auth-ops-check                  calibration-tune
forgetting-policy-check          hosted-llm-check                policy-ops-check
privacy-ops-check                provenance-ops-check            provenance-trust-check
provider-check                   retrieval-ops-check             postgres-role-check
idp-jwks-live-check              idp-authz-policy-rollout-check  tls-cert-check
tls-lifecycle-ops-check          tls-rotation-plan-check         mcp-http-soak
mcp-ops-check                    mcp-streamable-http-soak        consolidation-ops-check
multimodal-ops-check             gate-suite-check                projection-recompute-once
worker-run                       ops-dashboard-check             parametric-trainer-check
worker-ops-check                 ops-report
```

## The final evidence gate

The full flow renders an external manifest, captures the bundle through the hardened wrapper, audits it, then rechecks custody offline. The packaged, documented entry point is the console script **`mneme`** (`pyproject.toml [project.scripts]: mneme = mnemosyne.cli:main`); select the repo interpreter (`.venv/bin/python` when present, otherwise `python3`) per `infra/PRODUCTION-EVIDENCE.md`. (There is no `src/mnemosyne/__main__.py`; `python -m mnemosyne.cli` also resolves but is non-canonical.)

```bash
PYTHON="$( [ -x .venv/bin/python ] && echo .venv/bin/python || echo python3 )"

# 1. Preflight: copy the blank, no-secret render template OUTSIDE the repo, fill
#    the 19 MNEMOSYNE_PROD_* inputs, source it, then render the external manifest
#    (validates the frozen 29-command profile).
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
  --fingerprint-record /secure/path/to/bundle-fingerprint.json
```

Step 2 (`deployment-soak --evidence-dir` under the wrapper) plus step 3 (`release-audit`) is the operator capture that flipped the 10 rows to `Done` in `capture-bc10`; `production-evidence-verify` confirms the captured bundle stayed intact. Both `--require-production-validated` and `--require-provider-forbid-local` are real flags on the `release-audit` parser. See [[CLI Reference]] and [[Deployment and Infrastructure]] for the full surface.

## Completion math

| Milestone | Blended % | What changed |
|---|---|---|
| **Now** (Tier A + Tier B attested) | **Tier-B Done** | Mandatory source wirings closed; 6/6 SLOs proven; retained `capture-bc10` production evidence passed deployment-soak, release-audit, and offline production-evidence verification |
| After **Tier C** + sign-off | **100%** | Post-evidence multimodal / LoRA polish + v1.0 attestation; re-run `.planning/STRICT-BLUEPRINT-PARITY-AUDIT.md` and supersede with a release attestation |

## How to read project status quickly

Lead with the controlling docs; the historical scoreboard and keystone report are lineage only.

```bash
sed -n '1,120p' docs/ROADMAP-TO-100.md                       # controlling: tiered path to 100%
sed -n '50,72p' .planning/STRICT-BLUEPRINT-PARITY-AUDIT.md   # controlling: the 10 Tier-B rows
sed -n '1,16p'  infra/PRODUCTION-EVIDENCE.md                 # the frozen 29-command profile + runbook
# Historical (superseded) — read for lineage only:
sed -n '1,5p'   docs/STATE-OF-COMPLETION.md                  # Waves 1-3 scoreboard header
sed -n '1,13p'  eval/reports/KEYSTONE_PROOF.md               # 2026-06-21 keystone (ECE 0.20 FAIL; seam since closed)
```

## Working rules (don't lose progress)

- **Live-edit hazard:** `main` is edited by an autonomous Codex/GSD session. Never `git add -A`; stage specific files only; push fast-forward only; verify `main` is not mid-edit before committing.
- **Don't build more gates/tests by default.** The machine-checkable evidence layer (`PRODUCTION_RELEASE_REQUIRED_COMMANDS`, `RELEASE_AUDIT_REQUIRED_OUTPUT_KEYS`) already rejects placeholder/hollow release evidence; further gate work needs a concrete audit finding. Future progress should preserve the retained Tier-B evidence path and move to explicit Tier-C/sign-off work.
- The completion branch's additive scope is essentially complete and **never edits `src/`** — treat it as the proof / forcing-function layer.

## Related pages

- [[Calibration and Evaluation]] — per-SLO reproduction and the eval harness
- [[Deployment and Infrastructure]] — `infra/` scripts, the 29-command profile, and the capture flow
- [[CLI Reference]] — the `*-ops-check` / `provider-check` / `release-audit` / `production-evidence-verify` commands
- [[Background Jobs and Lifecycle]] — the worker, consolidation cadence, and §31 rails
- [[Development Guide]] — the contribution workflow that keeps the SLOs green
