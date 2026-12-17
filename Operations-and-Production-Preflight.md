# Operations and production preflight

Use this page to decide which checks to run and how to read the results. The [capture runbook](https://github.com/onfire7777/Mnemosyne/blob/main/infra/PRODUCTION-EVIDENCE.md) has the complete command sequence, environment requirements and failure handling. Follow the copy from the revision you are deploying.

## Which check answers your question?

| Question | Check | Evidence to retain |
| --- | --- | --- |
| Is a personal profile ready? | `mneme profile doctor`, then a harmless cross-client read | Store, owner, model status and last backup time |
| Did a worker finish? | Inspect the matching backend, queue and tenant in [Background jobs](Background-Jobs-and-Lifecycle) | Job identifier, attempts, result or reason for failure |
| Do the configured providers respond? | `mneme provider-check` with the intended provider manifest | Per-provider status and latency, with secrets removed |
| Does the local integration work? | [Local service validation](Deployment-and-Infrastructure#local-provider-checks) | The report for those local services |
| Are the production inputs ready? | Environment check and preflight on the staged inputs | Preflight, redaction report and input bindings |
| Did production checks pass and survive handoff? | Capture and independently verify a fresh bundle | Release audit, scan, manifest, summary, external fingerprint and verifier report |

## Before a production capture

1. Identify the deployment, operator and source revision. Use a host with the tools required by the [production workflow](https://github.com/onfire7777/Mnemosyne/blob/main/infra/README.md). The locked workflow runs with a restricted executable search path. Check what is available inside it.
2. Choose a new private directory outside the repository. Replace every sample path below with an absolute path you control. Keep the runtime environment file and retained fingerprint separate from the bundle.
3. Prepare a packet, then review its gap report. A first invocation with missing inputs can return a nonzero status. Inspect the message before proceeding.

```sh
infra/scripts/prepare-production-evidence-custody.py /secure/path/to/custody
```

The packet contains templates, field inventories, row-specific instructions and reports. Fill in the render settings and provider manifest, collect the required input artifacts and prepare the separate runtime environment. Use the [operator inventory](https://github.com/onfire7777/Mnemosyne/blob/main/infra/templates/production-operator-env.inventory.md). Keep secrets out of Git, reports and command arguments.

```sh
infra/scripts/prepare-production-evidence-custody.py \
  --runtime-env-file /secure/path/to/runtime.env \
  --refresh /secure/path/to/custody
```

## From preflight to capture

- Check `ready_for_capture` and resolve outstanding gaps. Review `reports/next-commands.sh` against the [expanded sequence](https://github.com/onfire7777/Mnemosyne/blob/main/infra/PRODUCTION-EVIDENCE.md#capture). Choose one route.
- Check the environment, render the soak manifest, then run `capture-production-evidence.sh` with `--preflight-only`. Inspect the scope, command coverage, artifact references, placeholders and redaction results. A successful preflight establishes that the selected inputs passed those checks.
- Use a new output path and `--fingerprint-record-output` for the full capture. Retain the fingerprint through an independent channel at capture time. If the capture fails, inspect the failure, fix the cause and repeat with fresh outputs. Do not edit the resulting reports to make them pass.

## Verify the handoff

The receiving operator needs both the completed bundle and an independently retained fingerprint record. For example, with the CLI for that release installed, run the following on the receiving system.

```sh
mneme production-evidence-verify /secure/path/to/bundle \
  --fingerprint-record /secure/path/to/retained-fingerprint.json \
  --report-output /secure/path/to/verification.json
```

Check all three results.

- `release-audit.json` reports success and no findings.
- `redaction-scan.json` reports success with no findings or skipped files.
- The independent verifier reports success against the retained fingerprint. An internal consistency check alone cannot establish that the bundle is the one originally handed off.

Keep `bundle-manifest.json`, `summary.json`, the fingerprint record and the verification result according to your retention policy. Record the deployment and dates the results cover. Recheck after relevant changes to providers, credentials, code or infrastructure.

## What the production evidence covers

The ten Tier B areas cover PostgreSQL retrieval, tenant isolation and authentication, CLI and MCP operation, consolidation, signed provenance, multimodal retrieval, privacy and erasure, observability, parametric training and live adapter parity. Follow the generated row instructions for the evidence required in each area. A passing retrieval benchmark cannot answer the deployment questions.

See also [Security and privacy](Security-Privacy-and-Provenance), [Command reference](CLI-Reference) and [Project status](Roadmap-and-Status).
