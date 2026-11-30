# Atlas Connectors

Atlas Connectors publishes read-only discovery packages for Atlas Impact. A connector reads inventory and topology from an external system and returns observations. Atlas Impact installs and runs the connector, manages credentials and scheduling, and lets operators reconcile observations with their accepted inventory. The Atlas Connector SDK defines the Manifest and Atlas Integration Protocol (AIP) contracts shared by connectors and the runtime. [Atlas Impact](https://github.com/benchristian88/atlas) · [Atlas Connector SDK](https://github.com/benchristian88/atlas-connector-sdk)

## Supported connectors

| Connector | Official release | Capabilities |
| --- | --- | --- |
| [Proxmox VE](docs/operators/proxmox.md) | [0.2.2](https://github.com/benchristian88/atlas-connectors/releases/tag/proxmox-v0.2.2) | Test Connection, manual and scheduled inventory discovery, and complete snapshots when the required scope is proven. Discovers clusters, nodes, QEMU VMs, LXC containers, and bounded Network and Interface topology. |

Proxmox VE 9.2.11 is the source version declared qualified in the immutable 0.2.2 Manifest. See the [source compatibility and evidence](docs/operators/proxmox.md#source-compatibility-and-evidence) for the current status of testing other versions.

## Use connectors in Atlas

In a compatible Atlas deployment, open the connector administration area, find Proxmox in the Official Connector Catalogue, and review the package version and compatibility before installing it. Use guided onboarding or configure a standalone Integration for the target customer and site. Supply a dedicated read-only API token, verify TLS, resolve required mappings, and run Test Connection before starting discovery. Review coverage and reconciliation after the first run, then enable a schedule if needed. [Proxmox operator guide](docs/operators/proxmox.md)

The connector repository pins **SDK 1.1.0** and targets **Atlas integration runtime baseline 1.3.0** for current operations. The runtime baseline is a separate version from the Atlas Impact application. **Atlas Impact 0.9.0 is the planned public beta.** Check the version and features of your Atlas deployment before following the installation steps. [Compatibility and availability](docs/operators/proxmox.md#atlas-compatibility-and-availability)

## Official Catalogue and trust

The current official baseline is **Catalogue sequence 2**. Its signed selection identifies an immutable Catalogue snapshot, which lists eligible releases and explicit withdrawals. Each listed package has its own identity and provenance. Atlas checks Catalogue selection, package integrity and provenance, compatibility, and eligibility before offering installation. The Atlas operator approves the installation and decides where to configure or upgrade an Integration. [Current selection](https://github.com/benchristian88/atlas-connectors/blob/catalogue-current/current.json) · [Immutable sequence 2](https://github.com/benchristian88/atlas-connectors/releases/tag/catalogue-000002) · [How verification works](docs/maintainers/publication.md#what-each-trust-check-proves)

## Contribute and maintain

- [Develop a connector](docs/developers/connectors.md) covers Manifest and AIP design, implementation, fixtures, qualification, and versioning.
- [Maintain releases and the Catalogue](docs/maintainers/publication.md) covers reproducible packaging, separately approved publication, independent verification, and withdrawals.
- [Documentation index](docs/README.md) links to operator guides, developer and maintainer procedures, technical references, and historical records.

## Licence

Atlas-authored connector code in this repository is licensed under [Apache 2.0](LICENSE). Third-party dependencies retain their own licences. Each package records applicable notices and a software bill of materials (SBOM). Atlas Impact is maintained and licensed in its own repository.
