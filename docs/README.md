# Atlas Connectors documentation

## Connector users

- [Proxmox operator guide](operators/proxmox.md) covers compatibility, token permissions, setup, discovery, troubleshooting, upgrades and offline operation.

## Connector developers

- [Develop and qualify a connector](developers/connectors.md) covers the Manifest, AIP, implementation, testing, packaging and versioning.
- [Atlas Connector SDK](https://github.com/benchristian88/atlas-connector-sdk) owns the canonical schemas and validation contracts.

## Catalogue and publication maintainers

- [Maintainer operations](maintainers/publication.md) covers reproducible package identity, approved publication, independent verification, Catalogue changes and recovery.
- [Current Catalogue selection](https://github.com/benchristian88/atlas-connectors/blob/catalogue-current/current.json) and [published sequence 2](https://github.com/benchristian88/atlas-connectors/releases/tag/catalogue-000002) identify the official baseline.

## Technical architecture and reference

- [Current package publication workflow](../.github/workflows/connector-publish.yml), [package build workflow](../.github/workflows/release.yml), [Catalogue build workflow](../.github/workflows/catalogue.yml) and [Catalogue publication workflow](../.github/workflows/catalogue-publish.yml) define executable operations.
- [Reviewed package publication contract](../catalogue/publication/connector-packages.md#request-format-and-separate-publication-ceremony) and [Catalogue evidence contract](../catalogue/publication/durable-evidence.md#exact-immutable-release-inventory) describe the request format and evidence. Their dated rollout notes record earlier stages.
- [Architecture decisions](decisions/) preserve the scope and rationale of individual decisions.
- [Proxmox discovery contract](../connectors/proxmox/docs/discovery.md), [capability matrix](../connectors/proxmox/docs/capability-matrix.md) and [0.2.2 Manifest](../connectors/proxmox/releases/0.2.2/manifest.json) describe the connector implementation and release declarations.

## Historical engineering records

- [History index](history/README.md) links to relocated engineering reports and historical material kept at stable paths.
