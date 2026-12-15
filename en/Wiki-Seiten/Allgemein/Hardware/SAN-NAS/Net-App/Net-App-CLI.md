---
title: Net-App CLI
description: Useful commands for managing Net-App storage via the command line
published: true
date: 2026-12-15T18:55:07.773Z
tags: net-app, speicher, storage, cli
editor: markdown
dateCreated: 2026-12-12T16:34:12.486Z
---

> View this entire page with caution — I am not a NetApp expert and am just doing this via "learning by doing". Queries should not be a problem, and for any configurations where data loss may occur, I will add another warning block in the wiki.
{.is-warning}

# Queries
## Storage of VServers
- Syntax
`vol show -vserver "vserver Name"`
- Example (name of vserver = freigaben1)
`vol show -vserver freigaben1`

# Actions
## Entering and Reading Licenses
> Tested on version 9.8P21, may differ on newer versions.
{.is-info}

Read: `system license show`
Set: `system license add -license-code <Lizenzschlüssel>`

Check which node the key is intended for: `system node show -fields serialnumber`

## Expanding Storage of VServers
- Syntax
`vol size -vserver "vserver Name" -volume "Volume Name" +"storage size in MB,GB,TB"`
- Example (name of vserver = freigaben1, Volume = Datengrab, 10GB more storage)
`vol size -vserver freigaben1 -volume Datengrab +10GB`

## Shutting Down
1. Enter command
`system node halt -node * -ignore-quorum-warnings true -inhibit-takeover true`
2. On the console you will see it shutting down, displaying "Loader-A"
3. Flip the toggle switch (optional)

# Advanced Root Partition Distribution
> The following guide ultimately did not work and was destroyed after the Cluster Wizard. I am therefore leaving this guide here only to show what was tried.
{.is-danger}

> Data loss will definitely occur here; I was able to test this task a few times since I started from scratch.
{.is-warning}
## Introduction
I have two shelves in use, one with
Shelf 1 (24 3.5-inch bays)
- 12 x 8TB drives in the upper slots
- 12 x 2TB drives in the lower slots
Shelf 2 (24 2.5-inch bays)
- 24 x 1.2TB drives

**Shelf 2** is not a problem because the drives are not automatically used for the system root, but on Shelf 1 I could not subdivide and the automatic mechanism always distributed root across all drives.
In my view, the full storage capacity of the large drives could therefore not be used and workarounds had to be applied.

## Procedure
### Brief Summary
I think this entire "trick" is only possible with ADP initialization.

FSAS are the large drives
BSAS are the small drives

Root should go exclusively on the smaller drives

### Commands Executed
1. System is in Halt mode
**Display `Loader A/B`**
Enter the following command here:
`LOADER> boot_ontap`

2. While loading components, you will eventually be asked whether you want to enter the boot menu by pressing **Ctrl-C**.
Yes, you do.

3. In the boot menu
`(9) Configure Advanced Drive Partitioning`

4. Then
`(9a) Unpartition all disks and remove their ownership information.`

5. Once that is done, it may continue differently; for me it was as follows:
`(5)  Maintenance mode boot.`
enter it in order to then perform a

6. `halt`

> I performed all the commands so far roughly at the same time on both nodes
{.is-info}

7. Physically remove large disks

8. Back into the boot menu, unfortunately everything again (at least for me)
`9 > 9a > 9b`

9. After rebooting, you are in the Cluster Wizard — exit it here.

10. Then you simply have to enter SP mode as admin without a password

11. Check whether root was distributed to the BSAS drives with
`storage disk show -partition-ownership`

12. Return to loader mode with `halt`

13. Reinstall FSAS (large disks)

14. `boot_ontap`

15. Either check again whether the root partition is only on the small disks (which was the case for me) or immediately go through the Cluster Wizard.


# ONTAP 9.8P21 – Setting Up CIFS via LAG (ifgrp) and Cleanly Migrating a LIF
Goal
I want to place a CIFS LIF on an LACP bond (ifgrp, e.g. a0a).
Because the ONTAP 9.8 GUI cannot fully edit Broadcast Domains, I use GUI + CLI:

GUI: create/check ifgrp (LAG), migrate LIF  
CLI: add ports to the Broadcast Domain (mandatory, otherwise error message "An eligible port was not found")

## 1. Create/Check ifgrp (LAG) on the Node (GUI)

Open System Manager.  
Network → Ethernet Ports (or Settings → Network depending on the 9.8 build).  
View Interface Groups / LAGs.  
Create or check a new ifgrp (e.g. a0a):

Mode: LACP (active)  
Member Ports: desired physical ports (e.g. e0c, e0d or 10 GbE ports)  
Load Distribution/Hash: IP or MAC+IP (usually optimal for SMB)

Ensure the ifgrp is up.

Note: I create a separate a0a per node (node-local, LAGs do not span across nodes).

## 2. Assign a0a to the Correct Broadcast Domain (CLI)
The ONTAP 9.8 GUI cannot do this reliably – therefore CLI.

2.1 Check LIF context (find the name of the Broadcast Domain)

```
network interface show -vserver <SVMNAME> -lif <LIFNAME> -fields ipspace,broadcast-domain,home-node,home-port,address
```

I note the IpSpace and Broadcast Domain of the LIF (e.g. Default / Data).

2.2 Check if a0a is visible

```
network port show -node <NODE2> -port a0a
```

2.3 Add a0a to the Broadcast Domain  
Important: Use the exact IpSpace and Broadcast Domain of the LIF from 2.1.

```
network port broadcast-domain add-ports \
  -ipspace <IPSPACE> \
  -broadcast-domain <BDOM> \
  -ports <NODE2>:a0a
```

Example:

```
network port broadcast-domain add-ports \
  -ipspace Default \
  -broadcast-domain Data \
  -ports eidnas02:a0a
```

2.4 Verify

```
network port broadcast-domain show -ipspace <IPSPACE> -broadcast-domain <BDOM>
```

Now I see node2:a0a in the port list of this domain.

Without this step, the LIF migration returns the error "An eligible port was not found".

## 3. (Optional) Configure Failover Group Appropriately (GUI or CLI)  
I want my CIFS LIF to only be allowed to fail over to the appropriate ports (on both nodes).

GUI:  
Network → Failover Groups → open or create group → add a0a from node1 and node2 → Save.

CLI:

```
# Gruppe erstellen (falls nicht vorhanden)
network interface failover-groups create -vserver <SVMNAME> -failover-group cifs_fg

# Ports hinzufügen
network interface failover-groups add-ports \
  -vserver <SVMNAME> -failover-group cifs_fg \
  -ports <NODE1>:a0a,<NODE2>:a0a

# LIF der Failover Group zuweisen
network interface modify -vserver <SVMNAME> -lif <LIFNAME> -failover-group cifs_fg
```

## 4. Migrate LIF to a0a and Set Home Port (GUI or CLI)

4.1 Live Migration (without downtime for SMB3)

GUI:  
SVM → Network Interfaces → select LIF → Migrate →  
Select Destination Node → Destination Port: a0a → Apply

CLI:

```
network interface migrate \
  -vserver <SVMNAME> \
  -lif <LIFNAME> \
  -destination-node <NODE2> \
  -destination-port a0a
```

4.2 Adjust Home Port

GUI:  
LIF Edit → set Home `Node/Port` to `<NODE2>/a0a`.

CLI:

```
network interface modify \
  -vserver <SVMNAME> \
  -lif <LIFNAME> \
  -home-node <NODE2> \
  -home-port a0a
```

Tip:  
With

```
network interface show -failover -vserver <SVMNAME> -lif <LIFNAME>
```

I can see all eligible failover targets.

## 5. LACP/SMB Optimization (Best Practices)

- LACP Mode: active (switch side active/active)
- Hash/Distribution: IP or MAC+IP
- SMB Multichannel enabled
- Consistent MTU (1500 or 9000)
- At least 1–2 CIFS LIFs per node

## 6. Common Errors & Quick Checks

Error: *An eligible port was not found*  
Cause: a0a is not in the correct Broadcast Domain / IpSpace / Failover Group.

Checklist:

```
network interface show -vserver <SVM> -lif <LIF> -fields ipspace,broadcast-domain,home-node,home-port,address
network port show -node <NODE> -port a0a
network port broadcast-domain show -ipspace <IPSPACE> -broadcast-domain <BDOM>
network interface show -failover -vserver <SVM> -lif <LIF>
```

## 7. Rollback

```
network interface migrate -vserver <SVM> -lif <LIF> -destination-node <ALT_NODE> -destination-port <ALT_PORT>
network interface modify -vserver <SVM> -lif <LIF> -home-node <ALT_NODE> -home-port <ALT_PORT>
network port broadcast-domain remove-ports \
  -ipspace <IPSPACE> \
  -broadcast-domain <BDOM> \
  -ports <NODE2>:a0a
```

## 8. Platform Notes (FAS2554)

- ifgrp/LACP is separate per node  
- HA is handled via LIF failover  
- SMB benefits from Multichannel & Transparent Failover

Short summary:

- GUI: create ifgrp/LAG, migrate LIF, set Failover Group  
- CLI: add a0a to the Broadcast Domain  
- No more "eligible port" errors after that.

# Non-Disruptively Moving a Volume to Another Aggregate (ONTAP Volume Move)
This guide applies to all ONTAP systems with FlexVol volumes.

## 1. Check Starting Situation
Before moving a volume, the following data must be checked:
1.1 Which volume should be moved?
`volume show -volume <VOLUME_NAME> -fields aggregate,state,tiering-policy`
1.2 Check size and usage of the volume
`volume show -volume <VOLUME_NAME> -fields size,used,available`
1.3 Which aggregate is the new destination?
Check capacity:
`aggr show -aggregate <ZIEL_AGGR> -fields size,available,state`

## 2. Ensure Space in the Destination Aggregate
If the destination aggregate does not have enough space, old or unused volumes must be deleted or moved.
2.1 Show volumes in the destination aggregate
`volume show -aggregate <ZIEL_AGGR> -fields volume,size,used`
2.2 Delete unneeded volume
(Only if you are sure!)
```
volume offline -vserver <SVM> -volume <VOLUME>
volume delete -vserver <SVM> -volume <VOLUME>
```
2.3 Alternatively: move volume to another aggregate
`volume move start -vserver <SVM> -volume <VOLUME> -destination-aggregate <ANDERES_AGGR>`

## 3. Start Non-Disruptive Volume Move
If enough space is available, the volume can be moved "live".
Start Volume Move
`volume move start -vserver <SVM> -volume <VOLUME> -destination-aggregate <ZIEL_AGGR>`

ONTAP performs:
- Block copy in the background
- Subsequent "cutover" with a typical interruption < 10 seconds.

Hyper-V, VMware, LUN-based, NFS, SMB → everything stays online.

## 4. Monitor Status of the Volume Move
Check status
`volume move show`

Detailed status
`volume move show-details`

## 5. Final Phase: Cutover
ONTAP performs a brief "cutover" during which the volume is finally switched over.
If manually required:
`volume move trigger-cutover -vserver <SVM> -volume <VOLUME>`
This normally happens automatically.

## 6. Post-Check
6.1 Check whether the volume is in the new aggregate
`volume show -volume <VOLUME> -fields aggregate`
6.2 Check LUN mappings (optional)
LUNs are automatically transferred correctly:
`lun show -fields path,mapped`
6.3 Any SnapMirror/SnapVault relationships
`snapmirror show`

Notes & Best Practices
- Volume Move is completely online and suitable for production VMs
- Always check space in the destination aggregate beforehand
- Aggregates must belong to the same HA pair
- FlexVols up to several hundred TB → no problem
- Volume Move generates load → best not to run during backup windows

# Hyper-V Cluster: Missing iSCSI Paths Despite a Successful Port Test

## 1. Scenario

A Hyper-V cluster consists of two hosts. Each host should use two iSCSI connections to access the same cluster LUNs on the storage VM `svm_hyperv`.

All hostnames, SVM/LIF names, and IP addresses in this example are fictitious. The addresses belong to the documentation network `192.0.2.0/24`; replace them with the actual values before implementation. The table reflects the specified path assignment and is not a general network design recommendation.

| Hyper-V Host | Local iSCSI IP (Initiator) | NetApp Node | Target IP (Target LIF) | Example LIF |
|---|---|---|---|---|
| `hv-a` | `192.0.2.101` | `node-a` | `192.0.2.11` | `iscsi_a1` |
| `hv-a` | `192.0.2.102` | `node-b` | `192.0.2.13` | `iscsi_b1` |
| `hv-b` | `192.0.2.103` | `node-b` | `192.0.2.14` | `iscsi_b2` |
| `hv-b` | `192.0.2.104` | `node-a` | `192.0.2.12` | `iscsi_a2` |

In System Manager under **Storage VMs > svm_hyperv > Settings > iSCSI**, only `192.0.2.14` and `192.0.2.12` are listed. The targets intended for `hv-a` are missing. At the same time, a TCP test to port 3260 on its target addresses succeeds.

**Important:** Target LIFs are not exclusively assigned to individual Hyper-V hosts. Multiple authorized initiators can use the same LIFs. Active sessions, connections, and LUN paths must be checked to determine whether `hv-a` actually has no storage access or merely lacks its intended paths.

## 2. Why a Successful Port Test Is Not Enough

```powershell
Test-NetConnection -ComputerName 192.0.2.11 -Port 3260 -InformationLevel Detailed
Test-NetConnection -ComputerName 192.0.2.13 -Port 3260 -InformationLevel Detailed
```

`TcpTestSucceeded : True` only confirms that a TCP connection is accepted over the network path selected by Windows. It does not prove that the address belongs to the correct SVM, that iSCSI login succeeds, that a LUN is mapped, or that MPIO works.

Pay particular attention to `SourceAddress` and `InterfaceAlias`: Without explicit binding, Windows may not use the intended iSCSI network adapter. Two adapters in the same subnet make source address selection especially important.

Troubleshooting therefore distinguishes four layers:

1. **Network:** Is the target reachable from the intended source address?
2. **iSCSI:** Does the LIF belong to the correct SVM, and does login to the correct target IQN succeed?
3. **LUN access:** Are the initiator IQN, igroup, and LUN mapping correct?
4. **Multipathing:** Are the intended connections used as paths to the same LUN?

## 3. Read-Only Checks First: Inspect the NetApp Configuration

Run the following commands in the **ONTAP cluster CLI**. Syntax and available fields depend on the ONTAP release; use local help with `?` if they differ.

### Identify the SVM Owning Each Target Address Across the Cluster

```text
network interface show -address 192.0.2.11 -instance
network interface show -address 192.0.2.13 -instance
network interface show -vserver svm_hyperv -instance
```

For each target address, check:

- Which SVM owns the LIF?
- Do the IPspace, netmask, home node, and home port match the SAN network?
- Are both administrative and operational status `up`?
- Is the intended data protocol `iscsi`, and is the service policy suitable for iSCSI?

A response on port 3260 could, for example, come from a LIF belonging to a **different SVM**. Its target and LUN access are independent of `svm_hyperv`. If the CLI cannot find the address at all despite a successful port test, also check for an address used by another device or a duplicate IP, and verify the network path actually tested.

### Check the iSCSI Service and Enabled Interfaces

```text
vserver iscsi show -vserver svm_hyperv
vserver iscsi interface show -vserver svm_hyperv
vserver iscsi interface show -vserver svm_hyperv -enabled false
```

Record the **target IQN** from `vserver iscsi show`. The service must be running. The intended LIFs must be enabled for iSCSI and operational. The additional query with `-enabled false` is important because the default query can omit disabled iSCSI interfaces.

### Check Logins, Connections, and LUN Access

```text
vserver iscsi session show -vserver svm_hyperv
vserver iscsi connection show -vserver svm_hyperv
lun igroup show -vserver svm_hyperv -instance
lun mapping show -vserver svm_hyperv
lun show -vserver svm_hyperv
```

The initiator IQNs of both Hyper-V hosts must have access to the same cluster LUNs through the intended igroups. A shared igroup for both hosts must contain both IQNs; separate igroups require consistent mappings. Use the appropriate Windows host type for Hyper-V.

Missing LUNs despite successful login point more strongly to igroup/mapping issues than to a TCP-only problem. If CHAP is used, also check authentication on both sides without publishing passwords or secrets in diagnostic output.

## 4. Capture the Current State on Both Hyper-V Hosts

Run the following in an elevated PowerShell **locally on each host**:

```powershell
Get-Service -Name MSiSCSI
Get-NetIPAddress -AddressFamily IPv4 |
    Format-Table InterfaceAlias, IPAddress, PrefixLength
Get-InitiatorPort | Format-List NodeAddress, PortAddress
Get-IscsiTargetPortal | Format-List *
Get-IscsiTarget | Format-Table NodeAddress, IsConnected
Get-IscsiSession | Format-List *
Get-IscsiConnection | Format-List *
Get-WindowsFeature -Name Multipath-IO
mpclaim.exe -s -d
Get-Disk | Format-Table Number, FriendlyName, SerialNumber, OperationalStatus, IsOffline
```

Compare the actual initiator and target addresses of the **connections** with the table. A saved discovery portal is not an active session. Likewise, `IsConnected = True` for the target alone does not confirm both intended paths.

`Multipath-IO` must be configured appropriately for multiple paths, and the affected LUNs must be managed by the intended DSM. Follow NetApp Windows Host Utilities guidance and the supported configuration for the combination of Windows, ONTAP, and hardware. Do not casually install or change a missing MPIO configuration during active cluster I/O: Maintenance and a reboot may be required.

## 5. Corrective Actions Based on the Findings

> Only change production SAN paths with a documented baseline, an approved procedure, and verified remaining storage access. Do not delete existing sessions, LIFs, or LUN mappings for troubleshooting. Never reinitialize or format cluster LUNs.
{.is-warning}

### Case A: The LIF Exists with the Correct Configuration but Is Disabled for iSCSI

Only enable the specific interfaces after the queries confirm ownership by `svm_hyperv`, the appropriate data protocol, and the correct network configuration:

```text
vserver iscsi interface enable -vserver svm_hyperv -lif iscsi_a1
vserver iscsi interface enable -vserver svm_hyperv -lif iscsi_b1
```

These commands neither create a missing LIF nor correct an incorrect SVM assignment. If the network LIF is administratively disabled, first determine why; only then, if appropriate, enable that specific LIF with `network interface modify -vserver svm_hyperv -lif <LIFNAME> -status-admin up`.

### Case B: The Required iSCSI LIFs Are Actually Missing

First check ports, broadcast domains, and the existing iSCSI service policy:

```text
network port show
network port broadcast-domain show
network interface service-policy show -vserver svm_hyperv
```

Only use IP addresses that are **verified to be unused and reserved for the SAN**. If an allegedly missing address already responds on port 3260, resolve that contradiction before creating a LIF. Never configure an address that is already in use a second time.

Example for ONTAP 9.6 and later: Replace `<SAN_PORT_NODE_A>`, `<SAN_PORT_NODE_B>`, and `<NETMASK>` with the verified values. The `default-data-iscsi` policy must exist and be suitable. Enter each complete command on a single line in the ONTAP CLI:

```text
network interface create -vserver svm_hyperv -lif iscsi_a1 -data-protocol iscsi -service-policy default-data-iscsi -home-node node-a -home-port <SAN_PORT_NODE_A> -address 192.0.2.11 -netmask <NETMASK>
network interface create -vserver svm_hyperv -lif iscsi_b1 -data-protocol iscsi -service-policy default-data-iscsi -home-node node-b -home-port <SAN_PORT_NODE_B> -address 192.0.2.13 -netmask <NETMASK>
```

Then recheck the LIFs and their iSCSI status as described in section 3. Do not repurpose existing SMB LIFs or apply SMB instructions for LIF migration or LACP to SAN without verifying their applicability. SAN resilience in this configuration relies on the supported MPIO/ALUA configuration; LIF failover depends on the platform and release.

### Case C: The Addresses Belong to a Different SVM or Are Not Used for iSCSI

Do not simply delete or move the LIFs or change their protocol. First clarify their current use. Either add approved, unused iSCSI addresses for `svm_hyperv` or use the existing iSCSI LIFs `192.0.2.12` and `192.0.2.14`, provided the network design and connectivity allow it.

`hv-a` can also use these existing LIFs. Adjust discovery and connections to the **deliberately selected** source/target pairs. A target IP does not need to be assigned exclusively to one host.

### Case D: NetApp Is Configured Correctly, but Windows Does Not Use the Intended Paths

The following examples apply to the original assignment for `hv-a` in section 1, **after** the target LIFs have been checked or corrected. Only add missing portals/connections; do not recreate them on every check.

Prerequisites: MPIO/DSM is already configured correctly, both local IP addresses exist, and the target IQN has been matched to the correct SVM. The examples do not include CHAP parameters; if CHAP is required, add the appropriate authentication parameters instead of disabling CHAP.

```powershell
New-IscsiTargetPortal -TargetPortalAddress 192.0.2.11 -InitiatorPortalAddress 192.0.2.101 -ErrorAction Stop
New-IscsiTargetPortal -TargetPortalAddress 192.0.2.13 -InitiatorPortalAddress 192.0.2.102 -ErrorAction Stop
Get-IscsiTarget
```

Then replace `<SVM_TARGET_IQN>` with the actual verified IQN and establish each missing connection separately:

```powershell
$TargetIqn = '<SVM_TARGET_IQN>'
Connect-IscsiTarget -NodeAddress $TargetIqn -TargetPortalAddress 192.0.2.11 -InitiatorPortalAddress 192.0.2.101 -IsPersistent $true -IsMultipathEnabled $true -ErrorAction Stop
Connect-IscsiTarget -NodeAddress $TargetIqn -TargetPortalAddress 192.0.2.13 -InitiatorPortalAddress 192.0.2.102 -IsPersistent $true -IsMultipathEnabled $true -ErrorAction Stop
```

For `hv-b`, the corresponding pairs are `192.0.2.103 -> 192.0.2.14` and `192.0.2.104 -> 192.0.2.12`. Leave this host's working connections unchanged.

`-IsPersistent $true` saves the login for reconnection. `-IsMultipathEnabled $true` does not replace installing or correctly configuring MPIO/DSM.

## 6. Verification and Rollback

After each change, repeat the read-only queries from sections 3 and 4:

- All intended target LIFs belong to the correct SVM, are enabled for iSCSI, and have status `up/up`.
- Both hosts log in with the expected initiator IQN to this SVM's target IQN.
- Active connections show the planned source/target pairs.
- Both hosts see the same intended cluster LUNs with consistent LUN IDs and disk identities.
- MPIO shows the expected paths **per LUN**, not multiple independent disks for the same LUN. ALUA paths do not all have to be optimized; their number and state depend on factors including the platform and Selective LUN Map.
- Existing cluster disks/CSVs and VMs remain accessible without errors.

A targeted path failure test and a reboot test for persistent connections belong in an agreed maintenance window. Test only one path at a time and verify the remaining paths beforehand; do not run blanket disconnect or restart commands on the production cluster.

If problems occur, undo only your own documented change. Remove or disable a newly added session or LIF only after checking its use and confirming a working alternative path. Keep existing LUN mappings intact.

**Conclusion:** Missing IP addresses in the iSCSI view are an important indication of missing or incorrectly assigned target LIFs. However, neither that observation nor a successful port test proves a host's actual storage access. SVM ownership, iSCSI login, LUN access, and usable MPIO paths are what matter.

## Sources

- [NetApp: Configure an SVM for iSCSI](https://docs.netapp.com/us-en/ontap/san-admin/configure-svm-iscsi-task.html)
- [NetApp: Show iSCSI Interfaces (ONTAP 9.9.1)](https://docs.netapp.com/us-en/ontap-cli-991/vserver-iscsi-interface-show.html)
- [NetApp: Enable an iSCSI Interface (ONTAP 9.9.1)](https://docs.netapp.com/us-en/ontap-cli-991/vserver-iscsi-interface-enable.html)
- [Microsoft: New-IscsiTargetPortal](https://learn.microsoft.com/en-us/powershell/module/iscsi/new-iscsitargetportal)
- [Microsoft: Connect-IscsiTarget](https://learn.microsoft.com/en-us/powershell/module/iscsi/connect-iscsitarget)

# After Migration: Reset Old NetApp Nodes and Verify Initialization

## 1. Starting Point and Steps Already Completed

This guide combines the steps already performed with the subsequent verification. The names `old-node-a` and `old-node-b` are anonymized examples for the old HA pair.

| Phase | Status in the Described Scenario |
|---|---|
| Migration to the remaining/new system | Previous step; functional checks and backups are required before resetting |
| Remove old nodes from the ONTAP cluster | Both old nodes have already been removed |
| Start initialization | `Clean configuration and initialize all disks.` was selected in the boot menu, followed by a waiting period |
| Verify the result | Evidence is required separately for each old node; successful initialization of both nodes has not yet been confirmed |

Here, "cluster" means the **ONTAP storage cluster**, not the Hyper-V failover cluster. This guide does not repeat the node removal procedure.

## 2. Safety Boundary: Work Only on the Retired System

> This boot menu option deletes data and resets the node configuration. Use it only on the positively identified old controllers that have been removed from the cluster. Do not include production shelves/disks or those still required elsewhere. Never restart initialization merely to verify it.
{.is-danger}

Before such a reset, verify migration, backups, and access through the new storage paths. Record controller serial numbers/system IDs and the shelves and disks actually belonging to them. Migration or node removal does not automatically prove that every attached drive is expendable.

**Special considerations before initialization:**

- **ADP/partitioned disks:** Option 4 is not a universal substitute for the platform-appropriate ADP procedure. For root-data-partitioned disks, NetApp requires unpartitioning first and refers to boot option 9. Do not subsequently run `9a`, `9b`, or `9c` without verification; these options also modify or delete data.
- **Encrypting SAS/NVMe drives (SED/NSE/FIPS):** NetApp requires the appropriate procedure to return drives to unprotected mode before boot option 4 or 9. If this may have been skipped, retain keys and records and clarify the next steps with NetApp instead of attempting more resets.
- **Shared disks and the HA pair:** A disk being visible to both controllers does not mean both have initialized it. Ownership and, where applicable, partition ownership determine its assignment.

These points also help assess the operation already started; they are not instructions to repeat it.

## 3. Step Already Performed: Boot Menu Option 4

The following ONTAP boot menu option was selected through the console of the respective old controller:

```text
(4) Clean configuration and initialize all disks.
```

This selection resets the node configuration and initializes the node's disks, including creation of a new root volume. Treat it as a **per-node** operation, not a single reset of the entire HA pair. If it has only been selected on one controller so far, the second is not automatically complete; check its state and prerequisites separately first.

Do not interrupt the operation by powering off or forcing a reboot. Duration and console output depend on the ONTAP release, platform, disk type, and zeroing method. Systems freshly installed or reinitialized with ONTAP 9.4 or later can use fast zeroing. A short duration therefore does not by itself indicate failure; conversely, a long wait does not prove success.

## 4. Check Now: Inspect Both Controller Consoles Separately

Open the serial console or the **system console through SP/BMC** for `old-node-a` and `old-node-b`. A reachable SP/BMC login alone says nothing about ONTAP completion.

For **each controller**:

1. Verify its identity against the previously recorded serial number/system ID. The old node name may be absent after the reset.
2. Save the console history: initialization start, progress, any errors, and the subsequent boot. Use the complete sequence if console logging is available.
3. Compare the current state with the following table.

| Console State | Assessment and Next Step |
|---|---|
| Initial setup, for example `Welcome to the cluster setup wizard` | The node has booted to initial setup. Together with an error-free initialization history, this is strong evidence of a successful node/root reset, but not proof that all disks in the HA pair were erased. |
| Initialization, zeroing, or root creation still running | Not yet complete. Continue monitoring; do not power off. If progress stops, save messages and timing information and investigate for the specific platform. |
| `LOADER>` or the boot menu appears again | Not proof of success. Inspect preceding messages. Only when certain that initialization is no longer running and no unexplained errors remain, try normal boot using `boot_ontap` at LOADER or `1` in the boot menu; do not select option 4 again. |
| Panic, boot loop, disk/RAID errors, missing root volume | Do not mark as successful. Save the exact messages and investigate using the appropriate NetApp documentation or support. |
| Old login or old cluster configuration reappears | Do not treat this as a successful reset. Check controller identity, boot history, and the option actually executed. |

Example of possible output after successfully booting to initial setup; wording and subsequent steps depend on the release:

```text
Welcome to the cluster setup wizard...
```

**Do not create a new cluster solely for verification, and never add the old nodes back to the production cluster.** If the system should remain reset, do not continue configuring the wizard. A single wizard screenshot without preceding history confirms neither that option 4 was actually executed nor that all intended disks were covered.

If console history is missing, the exact historical sequence cannot be reconstructed from the current wizard alone. Document the available state and missing evidence instead of trying to establish certainty by initializing again.

## 5. Additional Disk Checks During Planned Recommissioning

Use the following **read-only ONTAP cluster CLI commands** only once the old system has been newly configured as part of an already planned recommissioning and the CLI is available. They do not work at `LOADER>`, at the SP/BMC prompt, or directly in the unfinished setup wizard.

```text
system node show
storage disk show
storage disk show -ownership
storage disk show -partition-ownership
storage disk show -longop
storage disk show -errors
storage aggregate show
volume show
```

Compare the output with the hardware inventory captured before the reset:

- Are **all intended disks and shelves** visible? Check counts, serial numbers, and assignments; only visible disks can be assessed.
- Do disk ownership and, where applicable, partition ownership match the newly configured nodes? `shared` can be normal with ADP and is not an error on its own.
- Are the expected new root aggregates/volumes present and online? Root data and ownership are normal after initialization; "all disks unassigned" is not a success criterion.
- Are there unexpected old data aggregates or volumes? If so, clarify the reset's scope rather than simply deleting more disks.
- Does `storage disk show -longop` still show running zeroing/copy/reconstruction operations? That work is not yet complete. Empty or inapplicable percentage fields do not universally prove that disks have been fully overwritten.
- Are there disk errors or missing drives? Address these separately; a successfully booted node does not confirm the condition of every disk.

These queries show the **current state**. They are neither a complete retrospective log of option 4 nor proof of sanitization.

## 6. Completion Record for Both Nodes

Complete this checklist for each controller. Record "unknown" where evidence is missing.

| Check | `old-node-a` | `old-node-b` |
|---|---|---|
| Correct controller identified through serial number/system ID | pending | pending |
| Removed from cluster; affected disks no longer in production use | pending | pending |
| Execution of option 4 documented for this node | pending | pending |
| Initialization finished without unexplained errors | pending | pending |
| Normal boot to initial setup documented | pending | pending |
| Intended disks covered, including ADP/encryption considerations | pending | pending |
| During recommissioning: disk inventory and new root state checked | pending/not applicable | pending/not applicable |

**Assessment:** The reset of both nodes is confirmed only with separate evidence for each controller. Claiming that "all intended disks were covered" additionally requires reconciliation of the full disk/partition scope. Without console output and an inventory, success on the actual system cannot be inferred from elapsed waiting time.

## 7. Reset Does Not Mean Secure Erasure

> `Clean configuration and initialize all disks.` and a zeroing status are not proof of secure, unrecoverable data erasure. For sale, return, or disposal, plan a sanitization/secure erase or cryptographic erasure procedure supported for the platform and drive type, with its own completion evidence.
{.is-warning}

A successful reset makes the system ready for new setup. Secure erasure is a **separate objective**; failed, missing, or otherwise excluded drives must also be handled under the applicable erasure policy. This verification therefore deliberately includes no blanket additional erase commands.

## Sources for Reset and Verification

- [NetApp: Manage a Node Using the Boot Menu, Including Options 4 and 9](https://docs.netapp.com/us-en/ontap/system-admin/manage-node-boot-menu-task.html)
- [NetApp: Create a Cluster and Join Nodes - Setup Wizard](https://docs.netapp.com/us-en/ontap/software_setup/setup-cluster.html)
- [NetApp: Display Disk Inventory, Ownership, Long Operations, and Errors (ONTAP 9.9.1)](https://docs.netapp.com/us-en/ontap-cli-991/storage-disk-show.html)
- [NetApp: Fast Zeroing](https://docs.netapp.com/us-en/ontap/disks-aggregates/fast-zeroing-drives-concept.html)
- [NetApp: Return FIPS/SED Drives to Unprotected Mode Before Initialization](https://docs.netapp.com/us-en/ontap/encryption-at-rest/return-seds-unprotected-mode-task.html)
- [NetApp: Disk Sanitization](https://docs.netapp.com/us-en/ontap/disks-aggregates/sanitization-overview-concept.html)