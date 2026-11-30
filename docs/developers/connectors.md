# Develop and qualify a connector

Use the [Atlas Connector SDK](https://github.com/benchristian88/atlas-connector-sdk) as the authority for the Manifest schema and Atlas Integration Protocol (AIP). This repository consumes the hash-pinned **SDK 1.1.0** wheel and keeps connector-specific fixtures and behavior tests. Python **3.12** is the hosted CI and release build reference. Atlas owns runtime installation, credentials, scheduling and reconciliation.

## 1. Design the contract

Define the source versions and operations you intend to support, the smallest read-only permission set, data that can be collected with those permissions, and how coverage is proven. Decide what happens when the source omits results, refuses a read, changes during enumeration or reaches a limit.

Use an independent connector ID and SemVer version. Define the following in the SDK-validated Manifest.

- Publisher, display metadata and source version policy. List only source versions supported by accepted qualification evidence.
- Compatibility for AIP, SDK, Atlas application version and runtime capability/baseline. Check each against the deployment you will qualify.
- Connection fields and secret handling. Declare required and conditional fields and supported TLS options.
- Capabilities and fixed entry points. Advertise scheduling and complete snapshots only when implemented and qualified.
- Object and relationship classes, relationship direction, typed facts, scope and required mappings. Use stable source-local external IDs across cosmetic renames, reordered input and supported topology changes. Recommend managed mapping keys and let Atlas resolve the actual mapping.
- Exact runtime dependencies, licences, notices and SBOM. Pin versions and content digests where the contract requires them.

Use the Proxmox package as an implementation example. The [0.2.2 Manifest](../../connectors/proxmox/releases/0.2.2/manifest.json) declares its release-specific contract, and the [package recipe](../../connectors/proxmox/package.json) explicitly lists files and overlays.

## 2. Implement and test

Create the connector in `connectors/<id>/`. The Ansible implementation uses fixed `test_connection.yml` and, for discovery, `discover.yml`, with connector-owned modules in `library/` and helpers in `module_utils/`. Add the repository's reviewed package metadata, README, NOTICE, SPDX SBOM and qualification record. The bundle recipe is an explicit allowlist and the builder includes the repository licence.

- Keep **Test Connection** bounded. Prove authentication, source version and readiness without running a full inventory.
- Emit discovery through the runtime-provided private output path as SDK-valid AIP NDJSON. Report coverage honestly and deterministic observations for stable source state. Require proof of scope before claiming complete coverage. Failed or uncertain reads can suppress absence inference even when some observations are valid.
- Use fixed read-only operations and bounded requests, time, sizes and output. Verify TLS, constrain where credentials can be sent, and keep credentials and raw source payloads out of logs, diagnostics, facts and fixtures.
- Keep source adapters focused on observations. Atlas handles accepted knowledge and reconciliation. Runtime dependencies must be supplied by Atlas and declared in the package.
- Use sanitised or synthetic fixtures in `tests/fixtures/`. Cover normal inventory, empty results with proven visibility, identity and relationship changes, rejected or partial reads, malformed data, scope limits, TLS/auth failures and secret handling. Exercise the fixed playbooks through the supported runner as well as testing normalisation and transport independently.

From the repository root, use a Python 3.12 virtual environment. Install the development dependencies and local SDK, then run focused tests when iterating. For the full runner checks, use the collection archive downloaded from the pinned source in CI. `tools/test_collection.py` verifies it before provisioning the isolated test collection. [Hosted validation workflow](../../.github/workflows/ci.yml)

```bash
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install --no-index --no-deps --require-hashes --find-links vendor/sdk -r vendor/sdk/requirements.txt
python -m pip install -r requirements-dev.txt
python tools/prepare_publication_verifier.py
python tools/test_collection.py --archive /path/to/community-proxmox-2.0.0.tar.gz --output /tmp/atlas-connector-test-collections
ATLAS_TEST_COLLECTIONS_PATH=/tmp/atlas-connector-test-collections ATLAS_TEST_RUN_ANSIBLE=1 python -m pytest -q
```

Build into a fresh output directory with `python tools/build_bundle.py --connector <id> --output <directory>`. Use `--candidate` or an explicit registered `--version` as appropriate for the recipe. A local build validates packaging and provides bytes for comparison. A reviewed release build establishes the exact package identity. [Bundle builder](../../tools/build_bundle.py) · [Maintainer digest procedure](../maintainers/publication.md#reproduce-the-exact-package-digest)

## 3. Qualify and submit for review

Run the exact candidate in a compatible Atlas environment against the declared source version. Record connector source, package digest, Atlas build and runtime, source version, topology, configured scope and mappings, and sanitised outcome. Exercise Test Connection, repeated discovery, expected observations and relationships, reconciliation stability, and negative cases such as incorrect TLS trust or incomplete effective visibility. Verify scheduling and meaningful complete/partial distinctions if you advertise them. Label fixture, live operator and release-artifact evidence so reviewers can tell what each result establishes.

Choose a new SemVer for changes to released bytes or behavior. Communicate changes to identity, mappings, fields, observation semantics, capabilities or compatibility, including operator actions needed when upgrading. Carry qualification forward only where reviewers have established that the implementation and declared scope are unchanged. A behavior change or expanded source-version claim requires new evidence. Preserve the exact package recipes, Manifest, notices, SBOM and evidence needed to interpret or reproduce previous releases. For later source observations on an existing package, update the operator documentation with a versioned evidence record.

Open a PR with the source and fixture changes, declared compatibility, packaging and licensing metadata, qualification evidence, and any operator documentation. Required hosted Python 3.12 PR CI and human review are the merge gate. Release source selection, signed artifact verification and publication have separate approvals. [Maintainer operations](../maintainers/publication.md)
