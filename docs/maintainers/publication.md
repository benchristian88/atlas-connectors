# Publish connector releases and the Official Catalogue

Use this guide for a new, separately authorised publication. The workflows and reviewed publication contracts define the executable controls. Successful CI, a valid signature, and a previous successful release each provide evidence for a decision. The designated maintainer must explicitly approve each new operation and its exact inputs.

## What each trust check proves

| Term | What it tells you |
| --- | --- |
| **SHA-256** | A fingerprint of the exact bytes. Compute the digest from the file you received and compare it with an independently trusted expected digest to check that you have the approved bytes. |
| **Sigstore and attestations** | A Sigstore bundle carries a signed statement, a short-lived signer certificate, and transparency log evidence. Verification checks the signature and the expected GitHub repository, workflow, revision, invocation and subject digest against independently trusted rules. A valid build attestation establishes who produced those bytes and in what build context. |
| **Immutable release** | GitHub has locked the published release and its tag and assets. Verify the provider reports `immutable: true` after publication and that each asset still has the approved identity and digest. |
| **Package identity** | The connector ID and version, source commit, release tag, bundle digest and exact release/asset identity tie the Manifest and build attestation to one installable package. |
| **Catalogue identity** | The official repository and publisher, sequence, immutable release and catalogue asset ID/digest identify a snapshot. Its build and publication evidence can be checked separately from package evidence. |
| **Trusted selection** | The signed `current.json` selects one snapshot by sequence, tag, numeric release/asset IDs and digest, and links to the previous pointer digest. Verify the signature and compare the exact pointer and signature with the copies in the immutable snapshot. A mutable branch only transports the pair. |
| **Operator approval** | The repository maintainer approves release and selection actions. An Atlas operator separately approves an eligible package for installation or use in an Integration. |

## Prepare a connector version

1. Follow the [development and qualification guide](../developers/connectors.md). Review the explicit package recipe, release Manifest, SPDX SBOM, licence/NOTICE and qualification record. Use a new version for changed release bytes. Use the final package digest in release-artifact acceptance evidence and finish any required live acceptance before Catalogue inclusion.
2. Require human review and successful hosted Python 3.12 `validate` for the merged source on protected `main`. Record **P**, the exact reviewed merge commit for the package. Record **C**, the current `main` caller at each dispatch, and **S**, the independent, reviewed package tool and verifier revision. The entire `.github/workflows/` tree at P and C must match for Tag, Stage and Finalize.
3. Confirm the live controls below. Compare policy and complete signer trust with the pinned workflow and committed source. Preserve the approvals, CI identifiers and exact package inputs before dispatch.

### Check effective hosted settings before dispatch

The checked-in files describe the expected controls. Ask the repository owner to check live state explicitly for the planned run, including inherited variables and environment overrides.

- Confirm protected `main`, required hosted PR CI, repository/owner and maintainer IDs, GitHub immutable releases, the recorded rulesets and their complete bypass arrays. Confirm the `catalogue-verification` and `catalogue-publication` environments admit only the prescribed protected source, and `connector-release` has the reviewed package-tag policy.
- Confirm both GitHub Apps have the approved registration and effective installation permissions, scope, identities and isolated key custody. The Publisher uses repository-scoped Contents Write with Actions and Administration Read and Workflows No access. The Verifier has a separate role for complete control observations. Use the reviewed administration checklist to compare exact values. [Package control checklist](../../catalogue/publication/connector-packages.md#administration-prerequisites--owner-verification-required)
- For packages, check hosted `CONNECTOR_VERIFICATION_POLICY` against [committed package signer trust](../../catalogue/publication/connector-trust.json). For the Catalogue, check `VERIFICATION_POLICY` in `catalogue-verification` against [committed Catalogue signer trust](../../catalogue/publication/verifier-trust.json) and the separate [publication policy](../../catalogue/publication/policy.json) at C. The latter policy's original bytes are pinned by the reviewed Catalogue implementation.
- The package workflow uses `CONNECTOR_PUBLICATION_ENABLED` and the Catalogue workflow uses `CATALOGUE_EVIDENCE_ENABLED`. Keep each write gate absent or false during preparation. A separately authorised live publication needs the corresponding effective literal `true` and matching accepted trust. Any settings change requires separate owner authorisation. Acceptance-only dispatches skip the Publisher job, including environment entry and token mint.
- Use the designated maintainer account from `main` for original manual dispatches, attempt **1**. Use a fresh, explicitly approved dispatch if further action is needed. A rerun or successful acceptance-only preflight cannot authorise a write.

## Reproduce the exact package digest

Use clean detached checkouts in temporary directories, one at the approved package tooling revision S and one at P. Confirm both HEADs and clean worktrees. Install S's hash-pinned SDK and reviewed dependencies using Python 3.12. Treat P as package data and execute tooling from S only. Compare the complete workflow trees at P and C independently before scheduling any operation.

Use the tag name for the proposed version, such as `CONNECTOR-vVERSION`. Set `ATLAS_PACKAGE_TOOLS`, `ATLAS_PACKAGE_IMPLEMENTATION`, `ATLAS_PACKAGE_SOURCE_DIR`, `ATLAS_PACKAGE_SOURCE`, `ATLAS_PACKAGE_TAG` and `ATLAS_PACKAGE_REVIEW_OUTPUT` to the approved checkouts, SHAs, tag and a new output directory outside both checkouts. Run this source-only check with S's environment. It requires no remote tag.

```python
import hashlib
import os
from pathlib import Path
import subprocess
import sys

tools = Path(os.environ["ATLAS_PACKAGE_TOOLS"]).resolve()
source = Path(os.environ["ATLAS_PACKAGE_SOURCE_DIR"]).resolve()
output = Path(os.environ["ATLAS_PACKAGE_REVIEW_OUTPUT"]).resolve()
implementation = os.environ["ATLAS_PACKAGE_IMPLEMENTATION"]
commit = os.environ["ATLAS_PACKAGE_SOURCE"]
tag = os.environ["ATLAS_PACKAGE_TAG"]

for checkout, revision in ((tools, implementation), (source, commit)):
    head = subprocess.check_output(["git", "rev-parse", "HEAD"], cwd=checkout, text=True).strip()
    status = subprocess.check_output(
        ["git", "status", "--porcelain", "--untracked-files=all"], cwd=checkout, text=True
    )
    if head != revision or status:
        raise SystemExit(f"Unexpected revision or worktree changes in {checkout}")
output.mkdir(parents=True, exist_ok=False)

sys.path.insert(0, str(tools / "tools"))
from publish_connector import package_source
import release_connector

with package_source(source):
    first = release_connector.prepare(tag, output / "first", commit=commit)
    second = release_connector.prepare(tag, output / "second", commit=commit)

name = first["id"] + "-" + first["version"] + ".tar.gz"
archive = (output / "first" / name).read_bytes()
digest = hashlib.sha256(archive).hexdigest()
if archive != (output / "second" / name).read_bytes() or first != second:
    raise SystemExit("Repeated package builds differ")
if (first["distribution"]["bundle_digest"] != "sha256:" + digest
        or first["distribution"]["provenance"]["source_commit"] != commit):
    raise SystemExit("The detached Manifest does not identify the reviewed package")
print(digest)
```

Record the reproduced lowercase SHA-256 **D** and both build records. Compare the detached Manifest with the reviewed compatibility and qualification claims. The sorted archive members and fixed USTAR/gzip metadata make byte comparison possible. The detached Manifest carries the digest of the archive, which contains its domain Manifest. [Bundle builder](../../tools/build_bundle.py) · [Package-source reproduction reference](../../catalogue/publication/connector-packages.md#source-reproduction-for-a-future-approved-request--do-not-execute-here)

## Tag, Stage and Finalize

Each ceremony uses a separately approved dispatch of [Controlled Connector package publication](../../.github/workflows/connector-publish.yml). Select the operation separately from the `package` JSON input. Leave `acceptance_only` at its default for signing qualification. Set it to false only for the specific authorised write.

| Operation | Approve these `package` fields | Expected result |
| --- | --- | --- |
| **Tag** | `tag`, `source_commit` (P), `sha256` (D, plain hex). Confirm the tag and release identities are unused. | The scoped App creates and rereads one protected tag at P. `tag_created_build_pending` means the original push-triggered build should now run. |
| **Stage** | Tag fields plus `build_run_id`, `artifact_id`, `artifact_sha256` (original Actions ZIP, plain hex), `release_id: null`, and `assets: {}` for a new draft. Approve the exact existing draft ID and partial inventory for a supported resume. | Stage authenticates the first successful tag build and uploads its original five files to one private draft. `staged_requires_separate_approval` identifies the draft and exact approved inventory for review. |
| **Finalize** | The same tag/source/digest/build/artifact fields plus `release_id`, `asset_id` (archive ID), complete `assets`, `inventory_sha256` and the distinct successful original `staging_run_id`. Use the Stage receipt’s exact draft ID and complete inventory. | Finalize revalidates admission, draft identity and original bytes, publishes, and verifies the provider's immutable state. Expect `immutable_package_verified_catalogue_pending`. |

After Tag, locate the original successful attempt-one run of [Immutable Connector release preparation](../../.github/workflows/release.yml) and its original authenticated Actions artifact. Stage consumes the exact archive, `manifest.json`, `index.json`, `SHA256SUMS` and `package.sigstore.json`. Before Finalize, approve the staged name → `{id, sha256, bytes}` map from the original Stage and hash its canonical JSON with sorted keys, two-space indentation, UTF-8 and a final newline. Preserve the approved map separately. A live listing at Finalize time is evidence to compare with that map. [Exact request and receipt contract](../../catalogue/publication/connector-packages.md#request-format-and-separate-publication-ceremony)

## Independently verify the immutable release

Using reviewed package tooling with its pinned verifier and trust roots, retain the original five build files in `ORIGINAL_FILES` and the independently approved staged inventory in `APPROVED_ASSETS`. Use the exact values for `TAG`, `PACKAGE_SOURCE`, `PACKAGE_SHA256`, `BUILD_RUN_ID`, `RELEASE_ID` and `ARCHIVE_ASSET_ID`.

```bash
python tools/prepare_publication_verifier.py
python tools/verify_connector_release.py \
  --directory "$ORIGINAL_FILES" --tag "$TAG" --source-commit "$PACKAGE_SOURCE" \
  --expected-digest "$PACKAGE_SHA256" --run-id "$BUILD_RUN_ID" \
  --release-id "$RELEASE_ID" --asset-id "$ARCHIVE_ASSET_ID" \
  --approved-assets "$APPROVED_ASSETS"
```

This anonymous, read-only verifier checks original build authority and signature, published release by tag and numeric ID, source tag, asset identities and bytes, and actual immutability. Save the verified `registry_entry` with the receipt. For a pre-publication check of build evidence, use `--candidate-only` and omit the release, archive ID and approved-inventory flags. [Verifier implementation](../../tools/verify_connector_release.py)

## Add or withdraw a Catalogue entry

Use the [active registry](../../catalogue/candidate-v2/) selected by the checked-in build and publication workflows. The [sequence-one registry](../../catalogue/sequence.txt) preserves the bootstrap record.

- **Add** the verified `<connector-id>-<version>.json` entry with `status: active`, `release_tag`, the numeric archive `release_asset_id` and the complete detached Manifest from the independent verification. Preserve release byte identity and exact provenance. Keep still-eligible older entries for rollback.
- **Withdraw** through a reviewed status change to `withdrawn`. Retain the rest of the entry exactly so consumers can see the explicit withdrawal. Omission cannot revoke a release, and a withdrawn identity stays withdrawn. Preserve its immutable package and historical snapshots.
- Check the authenticated current sequence and increment by one for a real registry change. Keep versions and asset identities unique. Validate deterministically into fresh local output directories with `python tools/build_catalogue_candidate.py --output <directory>` and review the complete diff. A local build is preparation. Merge reviewed source only after required hosted CI. The hosted build uses the exact merged source C and its commit time.

## Publish and verify the next Catalogue sequence

1. Check existing immutable history and the authenticated current pointer, including its expected branch head. Confirm the package entries, merged source C, next sequence, reviewed signer/implementation, exact policy hash and live settings. Run the [Official Connector catalogue preparation workflow](../../.github/workflows/catalogue.yml) on that `main` source. Retain its original Catalogue build attestation.
2. After the designated maintainer approves selecting the reviewed snapshot, use the [immutable Catalogue publication workflow](../../.github/workflows/catalogue-publish.yml) from the same `main` source with `operation=publish` and `acceptance_only=false`. The isolated verifier signs this dispatch's fresh preflight before any Publisher token is issued.
3. The Publisher checks the authenticated predecessor and package history, stages the seven-asset snapshot, signs the pointer, verifies evidence and locks the release. Only after verifying immutability and unchanged asset identities does it advance `catalogue-current` with a compare-and-swap against the observed predecessor head. The selected branch pair consists of `current.json` and `current.sigstore.json`. The immutable snapshot preserves those same bytes, `catalogue-NNNNNN.json`, `catalogue.sigstore.json`, `preflight.json`, `preflight.sigstore.json` and the exact `policy.json`.
4. Verify independently by reading the new pointer pair at an exact branch commit. Check its signature and predecessor digest under independent trust, then fetch the snapshot by tag and numeric ID. Compare the seven original asset identities and digests, check `immutable: true`, verify the build and selection signatures and original run evidence, and compare both pointer files byte for byte. Use the reviewed historical authorization and selection time limits. Preserve the verified branch commit, release ID and Catalogue asset ID. [Selection and durable evidence reference](../../catalogue/publication/durable-evidence.md#authentication-and-selection-binding)

The published baseline is sequence **2**, release ID **435045367**, Catalogue asset ID **712971861**. The published package baseline is **Proxmox 0.2.2**, release ID **429608780**, archive asset ID **693849044**, SHA-256 `2d66fc69b9cf9c70d7df117fe41bff3e3e056299f1908cde965e9e3f75e59abf`. These identities describe the released artifacts. Check live state again before a new ceremony. [Sequence 2 release](https://github.com/benchristian88/atlas-connectors/releases/tag/catalogue-000002) · [Published pointer](https://github.com/benchristian88/atlas-connectors/blob/catalogue-current/current.json) · [Sequence 2 publication run](https://github.com/benchristian88/atlas-connectors/actions/runs/42009358751/attempts/1) · [Proxmox release](https://github.com/benchristian88/atlas-connectors/releases/tag/proxmox-v0.2.2)

## Recover from failures and preserve evidence

| Observed state | Response |
| --- | --- |
| Package tag response is ambiguous | Read the tag afresh and compare it with P. Preserve the original build. Stop on conflict, failed original build or missing/expired artifact and seek review of a new identity. |
| Package draft is partial or upload response is ambiguous | Read the private inventory and record safe IDs, sizes and provider digests. A fresh approved Stage request can add only missing original files when the exact draft and partial inventory match. Stop on conflicts, unknown IDs or a missing provider digest. |
| Package publish response is ambiguous | Reobserve the release and use the independent verifier. Exact already-immutable state may be verified without another write. Escalate mismatches or an unexpected mutable release. |
| Package workflow trees differ, approval is stale, or a control has changed | Stop and re-establish eligibility under review. Preserve the existing artifacts and restrictions. |
| Catalogue fails before the pointer moves | Observe and preserve the draft or immutable snapshot, exact asset bytes and current pointer state. Same-job continuation requires the original trusted checkpoint and unexpired admission. Cross-job recovery and bootstrap are unavailable in the current publish-only workflow. Escalate partial or unselected immutable snapshots for a separately reviewed recovery decision. |
| Catalogue pointer update is ambiguous | Read the branch and immutable snapshot independently. Exact verified selected state can establish success. A mismatch or unchanged selection requires owner review. Preserve the predecessor and avoid a manual pointer rewrite or another sequence to skip the conflict. |

Retain the approved inputs, source/CI and run/attempt identities, exact policy/trust and preflight bytes and signatures, original build artifact and files, approved asset inventories, receipts, independent verification results, and the final signed Catalogue selection. Use the repository owner's evidence storage and preserve byte-for-byte originals. Actions artifacts expire. Preserve sanitized logs and safe identifiers, and leave credentials and runner-local admission material in their private environments. Historical Proxmox 0.2.1 remains an abandoned incomplete identity. Its tag, build and draft are preserved as evidence. [Recovery reference](../../catalogue/publication/connector-packages.md#failure-recovery-and-retained-evidence) · [Catalogue recovery decision](../../catalogue/publication/durable-evidence.md)
