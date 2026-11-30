# Operate the Proxmox VE connector

Use the [signed Proxmox 0.2.2 release](https://github.com/benchristian88/atlas-connectors/releases/tag/proxmox-v0.2.2) with a compatible Atlas deployment. Set up one Integration for each Proxmox deployment and assign it to the customer and site where its observations belong.

## Atlas compatibility and availability

The operational baseline for this guide is Atlas integration runtime **1.3.0**. The 0.2.2 Manifest declares AIP **1.0**, SDK **>=1.1.0, <2.0.0**, Atlas application **>=0.1.0, <1.0.0**, and the `integration-runtime-v1` capability with a baseline of **>=1.2.0, <2.0.0**. These ranges are compatibility checks. Confirm your Atlas build exposes the features you need and supplies the Manifest's pinned `community.proxmox` **2.0.0** collection. Atlas provisions the runtime and dependencies. Atlas Impact **0.9.0** is the planned public beta. Check Atlas release information separately for application availability. [0.2.2 Manifest](../../connectors/proxmox/releases/0.2.2/manifest.json) · [Atlas Impact releases](https://github.com/benchristian88/atlas/releases)

## Source compatibility and evidence

| Proxmox VE | Status | Evidence |
| --- | --- | --- |
| **9.2.11** | The only explicitly qualified source version in the immutable 0.2.2 Manifest. | The unchanged implementation passed Test Connection and two complete runs on 9.2.11, with 100 observations and no warnings or errors in each run. A deliberately incorrect TLS certificate fingerprint failed closed. The [packaged qualification record](../../connectors/proxmox/releases/0.2.2/docs/qualification.md) records qualification inheritance at preparation time. The published artifact's signature separately authenticates the package bytes and build. |
| **9.3.1** | Operator testing in progress, reported 30 November 2026. | The operator has reported the version under test. A completed result is pending. This is an operational status update outside the package. Under the 0.2.2 Manifest it remains an untested source version allowed with a warning. |
| Other versions | Outside the Manifest's qualified list. | Check the compatibility result in Atlas. A successful connection or a local successful run applies to that environment. |

Earlier live qualification covered repeat discovery and fingerprint rejection. The packaged qualification record identifies authentication-secret negative testing and native Debian/systemd deployment as gaps in that evidence.

Record later operator results with the exact connector version and digest, Atlas build/runtime, source version, deployment shape, Test Connection result, discovery coverage and any limits. A future change to the qualification declaration would require a separately reviewed connector version. Keep subsequent operator findings here and preserve the signed 0.2.2 package and Manifest.

## What discovery covers

- Actual clusters and their nodes, as well as standalone nodes. A standalone node has no synthetic cluster.
- QEMU virtual machines and LXC containers, including a bounded set of identity, template, power and online facts. Nodes `member_of` a cluster and guests `runs_on` a node.
- Node-owned bridge Interfaces and guest Interfaces, with validated bridge names, MACs and available static addressing, explicit VLAN tags and bounded trunk lists. Canonical Networks require explicit subnet evidence. Tagged and trunk Interfaces do not inherit the bridge subnet.
- Manual and scheduled read-only discovery. Complete snapshots require proven visibility and consistent reads across the required `inventory` scope.

The connector models bridges as Interfaces and leaves backing storage and storage dependencies outside its scope. It has no `connected_to` or `uses_storage` relationship mapping, DHCP or guest-agent address enrichment, or source write operations. Identities are scoped to the Integration's DataSource. Guest migration preserves the guest identity, while VMID reuse and node renames are source identity limits. Use a new Integration if a different deployment replaces the old one at the same endpoint. [Discovery contract](../../connectors/proxmox/docs/discovery.md)

## Create a read-only API token

Create a dedicated non-root Proxmox user and API token with **Privilege Separation** enabled. The token's effective privileges are the intersection of its ACLs and the backing user's ACLs. Check the entries below for both. Set an expiry appropriate for your installation, use the full token identity `user@realm!token-name`, and store the token ID and secret in the Atlas connection fields. Proxmox displays the secret at creation, so keep it in your approved credential store until it is saved in Atlas.

| Privilege | Effective path and coverage |
| --- | --- |
| `Sys.Audit` | `/` for deployment visibility and `/nodes` with propagation for node inventory and network reads. Verify relevant node ACL subpaths. |
| `Sys.Audit` | `/access` so the connector can prove it sees the unfiltered ACL list. |
| `VM.Audit` | `/vms` with propagation, including relevant guest ACL subpaths. |
| `SDN.Audit` | `/sdn/zones/localnetwork` with propagation, including relevant bridge ACL subpaths. |

Use only the required audit privileges. The connector requires node network access even when you mainly want VM inventory. An empty list, a role assigned only to the backing user, or a non-propagating root ACL cannot prove full visibility. Review narrower exclusions and `NoAccess` ACLs before running discovery. Storage, guest-agent, allocation and control privileges are outside the connector scope. [Permission and visibility proof](../../connectors/proxmox/docs/permissions.md)

## Install, configure and test

1. In Atlas connector administration, refresh the Official Connector Catalogue and review the active Proxmox release, publisher, trust and compatibility results. Confirm installation of **0.2.2**.
2. For **guided onboarding**, select Proxmox and choose the target customer and site in the guided flow. For **standalone configuration**, open Integrations for that customer and site and create a Proxmox Integration using the installed version.
3. Enter the Proxmox HTTPS origin, for example `https://pve.example.net:8006`, and the token ID and secret. Choose **Verify** for certificate chain and hostname verification against the runtime's trust store. For **Fingerprint** mode, obtain the leaf certificate's SHA-256 fingerprint through a trusted channel, then enter it in Atlas. The connector checks the trusted fingerprint before sending credentials. Verify a replacement fingerprint independently after certificate rotation.
4. Resolve the [required mappings](#required-mappings) and run **Test Connection**. Review authentication, the reported Proxmox version and inventory readiness. The probe checks bounded availability and permissions. Full enumeration and proof of snapshot completeness occur during discovery.
5. Confirm the guided configuration or save the standalone Integration. Start the first discovery using the guided flow or the Integration's manual run action, then review coverage and reconciliation in the same customer and site.

### Required mappings

Resolve every required mapping against the actual managed types in Atlas. The keys below are recommendations. In particular, your cluster Asset Type might use a different key.

| Source class | Atlas managed type or handling |
| --- | --- |
| `proxmox.cluster` | Asset Type such as `cluster` |
| `proxmox.node` | Asset Type such as `hypervisor_node` |
| `proxmox.qemu` | Asset Type such as `virtual_machine` |
| `proxmox.lxc` | Asset Type such as `lxc_container` |
| `proxmox.member_of` | Relationship Type such as `member_of`, node → cluster |
| `proxmox.runs_on` | Relationship Type such as `runs_on`, guest → node |

Networks and Interfaces are required observation classes handled by Atlas's canonical Network and Interface model. They require no Asset Type mapping. Resolve all four Asset Type and both Relationship Type mappings, even when the deployment currently has no cluster or no guests of one kind. [Manifest mappings](../../connectors/proxmox/releases/0.2.2/manifest.json)

## Run discovery and review reconciliation

Start with a manual run. Check both execution status and coverage. **Complete / Full scope** means the connector proved the declared inventory scope for that run. **Partial** can include valid observations but cannot establish absence. Check warnings even when execution reports that it completed. Review resulting reconciliation items in the same customer and site. Discovery records observations for Atlas to compare with accepted knowledge. Atlas can consider absence only after a successful complete snapshot, and the connector never deletes inventory. An operator reviews and resolves proposed changes through reconciliation. Enable scheduling once the configuration and run results meet your needs.

| Symptom | What to check |
| --- | --- |
| Timeout or TLS failure | Test reachability and DNS from the Atlas runtime. Check the endpoint, certificate chain and hostname, or the independently verified fingerprint. Fix trust at the endpoint or runtime and test again. |
| Authentication succeeds but inventory readiness is blocked | Review token expiry, effective user and token ACLs, propagation and narrower exclusions. Verify access to the node network endpoint and the ACL visibility check. |
| Completed run with Partial coverage | Check the reported reason, node availability, pending network settings and guest configuration. Placement or ACL changes during a run can invalidate the consistency check. Correct the cause and rerun manually. |
| A Network or address is missing | Check explicit current subnet and static IP evidence, whether the bridge is active, and VLAN/trunk configuration. DHCP and guest-agent IPs are outside scope. |
| Diagnostics need more detail | If available, have an Atlas administrator enable debug for the next run and review its bounded, sanitised diagnostics promptly. Capture the run ID, version, coverage and safe reason codes. Keep token IDs, secrets and raw payloads out of tickets. |

[Diagnostic reason reference](../../connectors/proxmox/docs/i4c-discovery-diagnostics.md) · [Coverage and source calls](../../connectors/proxmox/docs/discovery.md)

## Upgrades, withdrawal and offline operation

- **Upgrade** by refreshing the trusted Catalogue, reading the target release's compatibility and qualification evidence, and installing the approved version through Atlas. Explicitly review and apply the version change to the existing Integration through the controls available in that Atlas build. Preserve its DataSource identity for the same Proxmox deployment. Review mappings, Test Connection and manually inspect coverage and reconciliation before relying on the schedule.
- **Withdrawal** is an authenticated status change for a specific release. Sequence 2 retains Proxmox **0.2.0** as withdrawn and lists **0.2.2** as active. If an installed version is withdrawn, follow the withdrawal guidance, check affected Integrations, and plan a move to an eligible release. A withdrawal changes eligibility. Treat retained inventory and historical observations as separate from package lifecycle.
- **Offline operation** requires reachability from the Atlas runtime to the Proxmox endpoint on the local network. A previously installed, eligible connector can use its already-provisioned dependencies without a new Catalogue download for every run. When Atlas cannot refresh, rely on its recorded trust/eligibility state and freshness rules. Internet access is needed to check for new Catalogue releases or withdrawals unless your deployment has an approved offline import procedure. Use an Atlas-supported verification/import path for disconnected deployments where available. Carry the original package, signed evidence and authorised trust inputs intact.
