# Historical engineering records

Use [maintainer operations](../maintainers/publication.md) for current release work and the [Proxmox operator guide](../operators/proxmox.md) for current deployment instructions. The records here document decisions, experiments and evidence at the time they were written. Status statements and approval examples belong to those historical runs.

## Relocated reports

| Area | Records |
| --- | --- |
| Catalogue 2 | [Successor contract approval](catalogue2-successor-approval-report.md) |
| Initial package controls | [Security acceptance](phase-4b1-security-acceptance.md), [local qualification](phase-4b2-local-qualification.md), [workflow identity correction](phase-4b2-identity-qualification.md) |
| Package verifier qualification | [S2 local qualification](phase-4b2-s2-local-qualification.md), [S3 local qualification](phase-4b2-s3-local-qualification.md), [S4 repinning](phase-4b5-s4-repinning.md), [S4 activation preparation](phase-4b6-s4-activation-preparation.md) |
| Proxmox 0.2.2 | [Release preparation](phase-4b7-proxmox-0.2.2-preparation.md) |

## Records at stable paths

| Area | Historical records and references |
| --- | --- |
| Catalogue 2 engineering evidence | [Phase 1](../catalogue2-phase1-engineering-report.md), [engineering completion](../catalogue2-completion-engineering-report.md), [security remediation](../catalogue2-security-remediation-report.md), [workflow adoption](../catalogue2-workflow-adoption-report.md), [durable evidence design and dated rollout](../../catalogue/publication/durable-evidence.md) |
| Package engineering evidence | [PR2 qualification](../phase-4b2-pr2-local-qualification.md), [Sigstore qualification](../phase-4b2-sigstore-qualification.md), [activation preparation](../phase-4b3-activation-preparation.md), [draft staging recovery](../phase-4b4-draft-staging-recovery.md) |
| Verifier designs and experiments | [V1 design](../signed-publication-verifier-v1.md), [Lean V2 design](../signed-publication-verifier.md), [signer experiment](../verifier-signer-acceptance-experiment.md), [ruleset visibility experiment](../ruleset-visibility-experiment.md), [original workflow fixtures](../../tests/fixtures/historical_workflows/) |
| Catalogue sequence 1 and bootstrap | [Legacy registry](../../catalogue/README.md), [prior publication runbook](../../catalogue/publication/README.md), [configuration reference](../../catalogue/publication/publication-v1-reference.md), [consumer handoff](../../catalogue/publication/consumer-handoff.md), [starting state](../../catalogue/publication/investigation.md), [completion report](../../catalogue/publication/completion-report.md), [single-maintainer report](../../catalogue/publication/single-maintainer-report.md), [bootstrap runbook](../../catalogue/publication/bootstrap.md), [bootstrap report](../../catalogue/publication/bootstrap-report.md) |
| Proxmox package and qualification originals | [Base package README](../../connectors/proxmox/README.md), [candidate README](../../connectors/proxmox/candidate/README.md), [I4B completion report](../../connectors/proxmox/docs/i4b-completion-report.md), [I4C preparation](../../connectors/proxmox/docs/i4c-a-preparation.md), [network scope report](../../connectors/proxmox/docs/i4c-network-scope-report.md), [live qualification](../../connectors/proxmox/docs/i4c-live-qualification.md), [0.2.1 overlay](../../connectors/proxmox/releases/0.2.1/README.md), [0.2.2 packaged qualification](../../connectors/proxmox/releases/0.2.2/docs/qualification.md) |

Stable paths preserve links from fixtures, decisions, legacy runbooks or package recipes. The connector guides outside `connectors/` carry current operator instructions.
