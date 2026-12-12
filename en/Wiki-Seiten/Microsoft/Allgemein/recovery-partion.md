---
title: Recovery Partition
description: Information and adjustments for the Windows Recovery Partition
published: true
date: 2025-12-15T17:59:29.282Z
tags: partition, recovery, windows client, windows server, extend, erweitern
editor: markdown
dateCreated: 2025-12-15T17:59:29.282Z
---

# Description
The Windows Recovery partition is not strictly necessary for daily operation, but it is very useful because it contains the Windows Recovery Environment (WinRE) to troubleshoot startup problems, perform system restores, or reset Windows without needing installation media. You can delete the partition, but you will then lose the convenient, built-in option for system recovery and will have to rely on an external USB drive or DVD instead.

# Extending a Partition Blocked by the Recovery Disk
In principle, you can use third-party partitioning tools to move the Recovery Disk in front of the primary disk, but there is also a quick and rough method using Diskpart.
In the following description, the Recovery Disk is removed; you could recreate it afterwards if 100MB of free space is available.
The instructions include recreating it, though I use it to extend a VM to which a disk can also easily be attached.

1. Disable recovery: Open CMD or PowerShell as Admin and disable the recovery partition with `reagentc /disable`.
2. Open Diskpart: Type `diskpart` in CMD.
3. Identify and select the disk: 
3.1. `list disk` 
3.2. Select the Windows disk with `select disk X`.
4. Identify and select the recovery partition: 
4.1. `list partition`
4.2. Select the recovery partition with `select partition X`.
5. Delete the partition with `delete partition override`.
6. Close Diskpart with `exit` 
7. Now disk C: can be extended via Disk Management
8. Re-enable recovery: In the Admin CMD, run `reagentc /enable`. (Prerequisite: free space is available)
