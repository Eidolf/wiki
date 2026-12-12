---
title: Net-App CLI
description: Useful commands for managing Net-App storage via the command line
published: true
date: 2026-12-03T12:39:15.523Z
tags: net-app, speicher, storage, cli
editor: markdown
dateCreated: 2025-09-15T08:14:47.149Z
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