---
title: Hyper-V Live Migration Error 21066 / 0x80070002 (ConfigStoreRootPath)
description: Analysis, root cause, verified workaround, and prevention for failed Hyper-V live migrations after a storage migration caused by a stale ConfigStoreRootPath / SharedStoragePath (Windows Server 2025, cluster HV-CLUSTER01).
published: true
date: 2026-12-14T01:04:00.000Z
tags: hyper-v, failover-cluster, live-migration, configstorerootpath, sharedstoragepath, 21066, 21024, 0x80070002, 0x80070032, windows-server-2025, netapp, veeam, csv, storage-migration, kb4488568
editor: markdown
dateCreated: 2026-12-14T01:04:00.000Z
---

# Hyper-V Live Migration Error 21066 / 0x80070002 after Storage Migration (`ConfigStoreRootPath` / `SharedStoragePath`)

> **Search terms:** *Hyper-V Live Migration Error 21066 / 0x80070002 after Storage Migration* — *Failed to verify collection registry* — `ConfigStoreRootPath` — `SharedStoragePath` — `KB 4488568`
> {.is-info}

> **Key takeaway:** Once set, `ConfigStoreRootPath` on the `Virtual Machine Cluster WMI` cluster resource can become a **permanent dependency on a specific CSV path**. After decommissioning the old Cluster Shared Volume (CSV), live migrations can fail across the entire cluster even though all VM files and virtual disks reside cleanly on the new storage.
> {.is-warning}

---

## Summary

Following a NetApp storage migration in the production Windows Server 2025 Hyper-V cluster **HV-CLUSTER01**, live migrations between cluster nodes **HV-NODE01** and **HV-NODE02** failed for all virtual machines — including newly created test VMs (`LM-Test`, `TempTestServer`). Regular VM operation on the hosts remained unaffected.

Investigation identified a stale, non-existent storage reference:

- `ConfigStoreRootPath` (parameter of the `Virtual Machine Cluster WMI` cluster resource): `C:\ClusterStorage\Volume3\Shared`
- `SharedStoragePath` (property of the Hyper-V host cluster): `C:\ClusterStorage\Volume3\Shared`

Because the original CSV `C:\ClusterStorage\Volume3` had been removed after migrating VMs to `C:\ClusterStorage\Volume2`, Hyper-V could no longer verify the collection registry during live migration (`0x80070002`). Directly changing this value via `Set-VMHostCluster` or `Set-ClusterParameter` is not supported by Windows Server (`0x80070032` / **Microsoft KB 4488568**).

As a **workaround successfully verified in this environment**, a new **10 GB LUN (NTFS)** was provisioned on the current NetApp array, added back as a CSV at `C:\ClusterStorage\Volume3`, and the subfolder `C:\ClusterStorage\Volume3\Shared` was created. Live migrations immediately worked again without rebuilding the cluster, moving production VMs, or manually editing the cluster database (`CLUSDB`).

---

## Quick Reference (Error Codes, Event IDs, Components, Search Terms)

| Category | Value / Term |
|----------|--------------|
| **Event IDs** | `21066` (VMMS-Admin), `21024` (VMMS-Admin), `1106` (VMMS-Operational) |
| **Error codes** | `0x80070002` (*The system cannot find the file specified*), `0x80070032` (*The request is not supported*) |
| **Affected components** | Microsoft Hyper-V, Windows Server Failover Clustering, `Virtual Machine Cluster WMI`, VMMS (`vmmsvmmigrationsourcetask.cpp`), Cluster Shared Volume (CSV), Hyper-V collection registry |
| **Relevant parameters** | `ConfigStoreRootPath`, `SharedStoragePath` |
| **Key PowerShell cmdlets** | `Get-ClusterSharedVolume`, `Get-ClusterResource`, `Get-ClusterParameter`, `Set-ClusterParameter`, `Get-VMHostCluster`, `Set-VMHostCluster`, `Get-VM`, `Get-VMHardDiskDrive`, `Get-ClusterQuorum`, `Invoke-Command` |
| **Microsoft KB** | KB 4488568 (*Can't change the ConfigStoreRootPath value of a Hyper-V cluster*) |
| **Wiki search terms** | `Hyper-V Live Migration Error 21066 / 0x80070002 after Storage Migration`, `ConfigStoreRootPath`, `SharedStoragePath`, `Virtual Machine Cluster WMI`, `Failed to verify collection registry`, `0x80070032`, `HV-CLUSTER01`, `NetApp CSV` |

---

## Affected Environment

| Component | Configuration |
|-----------|---------------|
| Cluster name | `HV-CLUSTER01` |
| Cluster node 1 | `HV-NODE01` |
| Cluster node 2 | `HV-NODE02` |
| Operating system | Windows Server 2025 Datacenter |
| Windows build | `26100` |
| Virtualization | Microsoft Hyper-V |
| High availability | Windows Server Failover Clustering |
| Storage | NetApp |
| Backup software | Veeam Backup & Replication |
| Production CSV | `C:\ClusterStorage\Volume2` |
| Quorum | Separate 1 GB disk (`Cluster Disk <N>`, `Majority`) |
| Failing path | `C:\ClusterStorage\Volume3\Shared` |
| Restored CSV | `C:\ClusterStorage\Volume3` |
| Size of new CSV | `10 GB` |
| File system | `NTFS` |

### Background

As part of a storage migration, an older NetApp system was replaced by a new storage environment. New LUNs were provisioned and all production VMs (configuration files and virtual hard disks) were migrated to the new CSV `C:\ClusterStorage\Volume2`. The original CSV `C:\ClusterStorage\Volume3` resided on the old NetApp and was removed once the migration completed.

However, an internal reference to `C:\ClusterStorage\Volume3\Shared` remained inside the Hyper-V cluster configuration.

---

## Symptoms

After the storage migration, live migrations between `HV-NODE01` and `HV-NODE02` stopped working. Affected workloads included:

- production virtual machines that had existed for years,
- virtual machines that had previously migrated without issues,
- newly created virtual machines,
- dedicated test VMs such as `LM-Test` and `TempTestServer`.

The issue was therefore **not** limited to a specific VM. Normal VM operation on each host continued to work; only live migration to the other cluster node failed.

---

## Error Messages

### Event Log `Microsoft-Windows-Hyper-V-VMMS-Admin`

#### Event ID `21066`

English error message:

```text
Failed to verify collection registry
for virtual machine 'LM-Test':

The system cannot find the file specified.

0x80070002
```

German error message (on German OS installations):

```text
Fehler beim Überprüfen der Sammlungsregistrierung
für den virtuellen Computer "LM-Test":

Das System kann die angegebene Datei nicht finden.

0x80070002
```

#### Event ID `21024`

```text
Fehler beim Migrationsvorgang für den
virtuellen Computer "LM-Test"
an der Migrationsquelle "HV-NODE02".
```

*(English equivalent: The migration operation for virtual machine 'LM-Test' failed at migration source 'HV-NODE02'.)*

### Event Log `Microsoft-Windows-Hyper-V-VMMS-Operational`

#### Event ID `1106`

```text
vmmsvmmigrationsourcetask.cpp

Exception(2205)

80070002

Das System kann die angegebene Datei nicht finden.
```

*(Error text: `The system cannot find the file specified.`)*

### Meaning and Relationship of These Events

- **Event ID `21066` (`0x80070002`)** is the primary indicator: before transferring the VM, the Hyper-V Virtual Machine Management Service (VMMS) verifies the **collection registry**. In a failover cluster, this lookup depends on the configured `ConfigStoreRootPath` / `SharedStoragePath`. Because `C:\ClusterStorage\Volume3\Shared` no longer exists, Windows aborts with `ERROR_FILE_NOT_FOUND` (`0x80070002`).
- **Event ID `1106` (Operational log)** records the same error code `80070002` inside the migration source task (`vmmsvmmigrationsourcetask.cpp`, `Exception(2205)`).
- **Event ID `21024`** is the follow-up summary event stating that the migration operation failed on the source node.

---

## Troubleshooting

### 1. Cluster Shared Volume (CSV)

```powershell
Get-ClusterSharedVolume |
    ForEach-Object {
        $_.SharedVolumeInfo.FriendlyVolumeName
    }
```

Result:

```text
C:\ClusterStorage\Volume2
```

The production CSV `Volume2` was online and accessible from both cluster nodes. It was neither in maintenance mode nor in redirected access mode.

### 2. VM Configuration Files and Virtual Hard Disks

```powershell
Get-VM |
    Select-Object Name, State,
        ConfigurationLocation,
        SnapshotFileLocation,
        SmartPagingFilePath
```

```powershell
Get-VM | Get-VMHardDiskDrive |
    Select-Object VMName, Path
```

All checked paths (configuration, snapshots, smart paging, VHDX) pointed correctly to `C:\ClusterStorage\Volume2`. No stale `Volume3` paths were found in the checked VM configurations.

### 3. Checkpoints / AVHDX

No relevant Hyper-V checkpoints were present, and searching for `.avhdx` files returned no matches. Orphaned recovery checkpoints were therefore ruled out as the likely cause.

### 4. Hyper-V Migration Settings

Both hosts (`HV-NODE01`, `HV-NODE02`) used the following settings:

```text
VirtualMachineMigrationEnabled            : True
VirtualMachineMigrationAuthenticationType : CredSSP
VirtualMachineMigrationPerformanceOption  : Compression
MaximumVirtualMachineMigrations           : 1
UseAnyNetworkForMigration                 : False
```

Credential Guard was disabled on both hosts.

### 5. Cluster Networks

| Network | Subnet | Role |
|---------|--------|------|
| Clusternetzwerk 1 | `10.0.10.0/24` *(example)* | `ClusterAndClient` |
| Clusternetzwerk 3 | `10.0.20.0/24` *(example)* | `None` |

Live migration was enabled on `Clusternetzwerk 1`. The cluster parameters `MigrationNetworkOrder` and `MigrationExcludeNetworks` pointed correctly to the existing networks, with no orphaned network GUIDs.

### 6. Quorum

```powershell
Get-ClusterQuorum |
    Format-List *
```

Result:

```text
Cluster         : HV-CLUSTER01
QuorumResource  : Cluster Disk <N>
QuorumType      : Majority
```

The quorum disk was a separate 1 GB disk (not a CSV) and was not modified.

### 7. Inspecting `Virtual Machine Cluster WMI` and `SharedStoragePath`

```powershell
Get-ClusterResource |
    Where-Object {
        $_.ResourceType -like "*WMI*"
    } |
    Format-List Name, ResourceType, State, OwnerNode
```

Result:

```text
Name         : Virtual Machine Cluster WMI
ResourceType : Virtual Machine Cluster WMI
State        : Online
OwnerNode    : HV-NODE02
```

Parameter query:

```powershell
Get-ClusterResource "Virtual Machine Cluster WMI" |
    Get-ClusterParameter |
    Format-Table Name, Value -AutoSize
```

Relevant result:

```text
ConfigStoreRootPath    C:\ClusterStorage\Volume3\Shared
```

Additional check at host cluster level:

```powershell
Get-VMHostCluster -ClusterName HV-CLUSTER01 |
    Format-List ClusterName, SharedStoragePath
```

Result:

```text
ClusterName       : HV-CLUSTER01
SharedStoragePath : C:\ClusterStorage\Volume3\Shared
```

This confirmed that the Hyper-V cluster configuration still referenced the removed CSV path `C:\ClusterStorage\Volume3\Shared`.

---

## Root Cause

### Documented Technical Facts vs. Conclusions from This Incident

**Documented technical facts (Microsoft / Veeam / community sources):**

- **`ConfigStoreRootPath`** is a parameter of the `Virtual Machine Cluster WMI` cluster resource serving as a central path for cluster-wide configuration and metadata (used, for example, by backup software such as **Veeam Backup & Replication** for VHD Sets / shared virtual disks or VM group/collection metadata).
- **`SharedStoragePath`** on `Get-VMHostCluster` exposes the corresponding cluster-wide shared storage path for Hyper-V host cluster management.
- Per **Microsoft KB 4488568** (*Can't change the ConfigStoreRootPath value of a Hyper-V cluster*), once `ConfigStoreRootPath` is set it **cannot** be changed through standard interfaces (`Set-ClusterParameter` / `Set-VMHostCluster`) because internal components cache or rely on this path. Direct modification of the cluster registry is **not supported** by Microsoft.

**Conclusions from the `HV-CLUSTER01` incident:**

- **Connection to the collection registry:** During live migration, VMMS verifies access to the collection registry against this global configuration store (`C:\ClusterStorage\Volume3\Shared`). When the underlying CSV path is missing, the check fails with `0x80070002` (Event ID `21066`).
- **Why VM files remained accessible:** Running VMs point directly to the production CSV `C:\ClusterStorage\Volume2` for their `.vmcx`/`.vhdx` files, so workloads continued running on their current hosts.
- **Why all VMs (including new test VMs) were affected:** `ConfigStoreRootPath` / `SharedStoragePath` is a **cluster-wide** setting rather than per-VM, so even freshly created test VMs (`LM-Test`, `TempTestServer`) failed the check.

### Why Direct Modification Failed

Attempt 1 using `Set-VMHostCluster`:

```powershell
Set-VMHostCluster -ClusterName HV-CLUSTER01 `
    -SharedStoragePath "C:\ClusterStorage\Volume2\Shared"
```

Error:

```text
HRESULT 0x80070032
The request is not supported.
```

Attempt 2 using `Set-ClusterParameter`:

```powershell
$Resource = Get-ClusterResource "Virtual Machine Cluster WMI"

$Resource | Set-ClusterParameter `
    -Name ConfigStoreRootPath `
    -Value "C:\ClusterStorage\Volume2\Shared"
```

Error:

```text
Unable to save property changes for 'Virtual Machine Cluster WMI'.
The request is not supported.
```

Both attempts reproduce the limitation documented in **Microsoft KB 4488568**.

---

## Verified Workaround (Field Experience from `HV-CLUSTER01`)

> **Classification:** This approach is a **workaround successfully verified in the production cluster `HV-CLUSTER01`** that minimally restores the missing storage path. It is **not** a general official Microsoft procedure for relocating `ConfigStoreRootPath`, although it relies exclusively on standard supported storage/CSV operations.
> {.is-warning}

Because `ConfigStoreRootPath` could not be repointed to `Volume2`, the expected storage path was recreated:

1. An additional LUN was provisioned on the current **NetApp** storage:
   - **Size:** `10 GB`
   - **File system:** `NTFS`
   - **Usage:** Cluster Shared Volume (CSV)
2. The LUN was presented to both cluster nodes (`HV-NODE01`, `HV-NODE02`) and added to the failover cluster as an additional CSV.
3. The CSV was mounted at the originally expected path:
   ```text
   C:\ClusterStorage\Volume3
   ```
4. The required directory was created:
   ```text
   C:\ClusterStorage\Volume3\Shared
   ```

**What was explicitly not required:**

- no renaming of the production `Volume2`,
- no re-migration of production VM files,
- no manual editing of the cluster database (`CLUSDB`),
- no modification to the quorum disk (`Cluster Disk <N>`),
- no full rebuild of the cluster.

---

## Validation

### Verify Path Access on Both Cluster Nodes

```powershell
Invoke-Command -ComputerName HV-NODE01,HV-NODE02 -ScriptBlock {
    Test-Path "C:\ClusterStorage\Volume3\Shared"
}
```

Expected output:

```text
True
True
```

### Functional Verification

- Perform live migrations of test and production VMs between `HV-NODE01` and `HV-NODE02` in **both directions**.
- Check `Microsoft-Windows-Hyper-V-VMMS-Admin` and `Microsoft-Windows-Hyper-V-VMMS-Operational` event logs for recurring Event IDs `21066`, `21024`, or `1106`.
- Confirm the `Virtual Machine Cluster WMI` cluster resource and all CSVs remain online.

**Result in `HV-CLUSTER01`:** After restoring `C:\ClusterStorage\Volume3\Shared`, live migrations succeeded again.

---

## Supported Long-Term Alternatives (Windows Server 2025 Status)

Reviewing current Microsoft documentation and known technical references for **Windows Server 2025** shows:

### Comparison of Approaches

| Approach | Support Status | Assessment |
|----------|----------------|------------|
| **Rebuild cluster / migrate to a new cluster** (without carrying over the old `ConfigStoreRootPath`) | **Officially supported** | Only completely clean way to eliminate the legacy path dependency permanently without a workaround |
| **Provide a small placeholder CSV at the old path** (as implemented in `HV-CLUSTER01`) | **Documented field workaround** (uses only supported CSV/storage operations) | Very low risk, zero VM downtime, no `CLUSDB` manipulation |
| **Change/clear `ConfigStoreRootPath` via PowerShell** (`Set-ClusterParameter` / `Set-VMHostCluster`) | **Blocked by design** (`0x80070032` / KB 4488568) | Fails as expected |
| **Manually edit `CLUSDB` / cluster registry** | **Unsupported by Microsoft** (community-only hack) | **Not** recommended as a standard repair procedure; risks cluster inconsistency and supportability |

### Specific Assessment for Windows Server 2025

- **Does Microsoft KB 4488568 still apply to Windows Server 2025?**
  **Yes.** This incident occurred on **Windows Server 2025 Datacenter (Build 26100)** with the exact same behavior (`0x80070032` when attempting to modify the value). There is **no** officially documented Microsoft cmdlet or supported method in Windows Server 2025 to change, clear, or reinitialize `ConfigStoreRootPath` once set.
- **Is recreating the `Virtual Machine Cluster WMI` resource supported?**
  Microsoft does **not** document a supported procedure to delete and recreate only the `Virtual Machine Cluster WMI` resource to reset `ConfigStoreRootPath`.
- **Is there an official in-place repair without rebuilding the cluster?**
  **No.** Based on publicly available Microsoft documentation, there is no supported in-place reset procedure for an existing `ConfigStoreRootPath`. For exceptional cases, contact Microsoft Support before attempting any undocumented changes.
- **Cluster rebuild as a long-term option:**
  - *Requirements & steps:* A new cluster (or scheduled maintenance window), full documentation/backup of cluster roles, networks, CSVs, VM configurations, and Veeam job mappings, followed by migrating VMs to the new cluster. Set any required `ConfigStoreRootPath` only on the **final** target CSV.
  - *Impact:* Significant planning effort, potential downtime or temporary loss of high availability during cutover, and reconfiguration/rescan of backup software (such as Veeam).
- **Recommendation for `HV-CLUSTER01`:**
  Because the **10 GB CSV workaround** on the new NetApp works reliably and cleanly, an immediate cluster rebuild is generally **not justified**. Retiring this path is best deferred to the next already-planned **cluster rebuild or OS generation upgrade**.

---

## Risks and Limitations

- **Permanent path binding:** As long as `C:\ClusterStorage\Volume3` is referenced, this 10 GB LUN must not be accidentally removed or renamed — otherwise Event `21066` / `0x80070002` will return immediately.
- **Documentation requirement:** Other administrators could easily mistake the small `Volume3` LUN for "empty" or "unused". Label it clearly in NetApp, CSV, and cluster documentation as a **`ConfigStoreRootPath` path dependency**.
- **Backup integration (Veeam):** If backup software relies on `ConfigStoreRootPath` (for example with shared virtual disks / VHD Sets), always coordinate CSV changes or future cluster rebuilds with the backup platform.
- **No CLUSDB edits:** Directly modifying `C:\Windows\Cluster\CLUSDB` (described in some community blogs) is **unsupported** by Microsoft and should be avoided in production clusters.

---

## Prevention for Future NetApp Migrations

### Before Migration

Capture and document the current cluster storage references:

```powershell
Get-VMHostCluster -ClusterName HV-CLUSTER01 |
    Format-List *

Get-ClusterResource "Virtual Machine Cluster WMI" |
    Get-ClusterParameter

Get-ClusterSharedVolume
```

### During Migration

- Check whether internal cluster references (`ConfigStoreRootPath`, `SharedStoragePath`) point to **old CSVs**.
- **Always check `ConfigStoreRootPath`** before detaching or deleting old NetApp LUNs.
- If the old CSV is to be retired while referenced by `ConfigStoreRootPath`, decide beforehand whether to keep/provision a matching target CSV path (e.g., a small 10 GB LUN) or schedule a cluster rebuild.
- Test live migrations between cluster nodes.
- Account for dependencies in **Veeam Backup & Replication** and other backup software.
- Keep **quorum disks** and **CSVs** strictly separated in planning and documentation.

### After Migration

- Verify CSV paths (`C:\ClusterStorage\...`) on **all** cluster nodes.
- Test live migrations in **both directions**.
- Check event logs (`Microsoft-Windows-Hyper-V-VMMS-Admin` and `...-Operational`) for errors.
- Document the updated cluster configuration.
- Remove old LUNs only **after** full validation has succeeded.

---

## References

- **Microsoft Learn (KB 4488568):** *Can't change the ConfigStoreRootPath value of a Hyper-V cluster* — [https://learn.microsoft.com/en-us/troubleshoot/windows-server/virtualization/cannot-change-configstorerootpath-value-hyperv-cluster](https://learn.microsoft.com/en-us/troubleshoot/windows-server/virtualization/cannot-change-configstorerootpath-value-hyperv-cluster)
- **Microsoft Learn:** *Hyper-V Live Migration Troubleshooting* — [https://learn.microsoft.com/en-us/troubleshoot/windows-server/virtualization/hyper-v-virtual-machine-live-migration](https://learn.microsoft.com/en-us/troubleshoot/windows-server/virtualization/hyper-v-virtual-machine-live-migration)
- **Community field report:** *Live Migration Fails due to non-existent SharedStoragePath or ConfigStoreRootPath* — [https://blog.workinghardinit.work/2018/09/27/live-migration-fails-due-to-non-existent-sharedstoragepath-or-configstorerootpath/](https://blog.workinghardinit.work/2018/09/27/live-migration-fails-due-to-non-existent-sharedstoragepath-or-configstorerootpath/)
- **Community field report:** *Unable to live migrate VMs, ConfigStoreRootPath* — [https://www.em-soft.si/myblog/elvis/?p=961](https://www.em-soft.si/myblog/elvis/?p=961)
