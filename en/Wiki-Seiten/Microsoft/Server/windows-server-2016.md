---
title: Windows Server 2016
description: 
published: true
date: 2024-07-01T10:54:50.624Z
tags: 
editor: markdown
dateCreated: 2023-12-31T11:55:58.473Z
---

# Windows Server 2016

# Features

## Storage Spaces

### Poor write speed

If the write speed with **Storage Spaces with Parity** is very poor, all physical hard drives should be checked in Device Manager.  
Device Manager &gt; Disk drives &gt; HDD Properties &gt; Policies  
"Enable write caching on the device" should be checked. Furthermore, at your **!own risk!**, Storage Space must be manually told that a UPS is present.

1. Open administrative PowerShell
2. `Set-StoragePool -FriendlyName StoragePoolName -IsPowerProtected $true`

Overall, this improves performance by at most double; unfortunately, the value is still not good.

### Remove hard drive from pool

I was able to remove one hard drive via the GUI without any issues and all existing data was redistributed to the remaining drives, but when I then wanted to remove a second hard drive that was also easily covered by the others, it ran into an error.  
The error message was approximately: "Disk cannot be removed, add a new one first to transfer the data"  
[![Storage-Spaces-001.jpg](https://wiki.eidolf.de/images/e/e9/Storage-Spaces-001.jpg)](https://wiki.eidolf.de/index.php/Datei:Storage-Spaces-001.jpg)  

  
With PowerShell, however, the drive could be removed as follows.

1. Check which hard drives are present and note down the ID of the one to be removed 
`Get-PhysicalDisk`
2. Set the disk to **Retired**
`Get-PhysicalDisk | where {$_.DeviceId -eq "ID hier rein"} | Set-PhysicalDisk -Usage retired`
3. Repair the virtual disk pool from which the drive was removed
`Repair-VirtualDisk -FriendlyName "Virtueller-Disk-Verbund"`
4. Afterwards, the disk can also be removed via the GUI

# Roles

## Active Directory

### FSMO roles cannot be transferred

After some investigation in Event Viewer, the following errors stand out

- Event 2213
- Event 4012 (was additionally present in my case)

First I had to get rid of error 4012 (SYSVOL share had not synchronized via DFSR for too long)  
`wmic.exe /namespace:\\root\microsoftdfs path DfsrMachineConfig set MaxOfflineTimeInDays=Tage eingeben über den geforderten in Fehler 2213`  
Second, run the command from event 2213  
`wmic /namespace:\\root\microsoftdfs path dfsrVolumeConfig where volumeGuid="GUID aus der Fehlermeldung" call ResumeReplication`  
Finally, once replication works (the share should appear on all DCs), reset **MaxOfflineTimeInDays** back to the default (60 days).  
Only perform this error cleanup if all other domain controllers do not have a share at all!

### Migration of FSMO roles

The following example is a migration of the roles from Server 2012 R2 to 2016 or newer.

#### Prerequisites:

1. New domain controller is available
2. Logged on to the new DC as **Domain Admin**, additionally temporarily assigned the **Schema Admin** role.
3. An administrative PowerShell open on the new DC.

#### Procedure:

1. Check the existing Domain and Forest Functional Level:
	1.1. Forest: `Get-ADForest | fl Name,ForestMode`
	1.2. Domain: `Get-ADDomain | fl Name,DomainMode`
2. If the levels are below the oldest server version, I would raise them to the oldest server version. 
	Thus, with Server 2012 R2, to that exact level. 
	2.1. [Raising the Forest Functional Level](/en/Wiki-Seiten/Microsoft/Server/Rollen/AD/ad-anheben-des-forest-function-levels)
	2.2. [Raising the Domain Functional Level](/en/Wiki-Seiten/Microsoft/Server/Rollen/AD/ad-anheben-des-domain-function-levels)
3. Check with `netdom query fsmo` which domain controller holds the respective roles.
4. Run the following command to move all roles to "SRV-DCNeu01"
`Move-ADDirectoryServerOperationMasterRole -Identity SRV-DCNeu01 -OperationMasterRole SchemaMaster, DomainNamingMaster, PDCEmulator, RIDMaster, InfrastructureMaster`

#### Source:
https://blogs.technet.microsoft.com/canitpro/2017/05/24/step-by-step-migrating-active-directory-fsmo-roles-from-windows-server-2012-r2-to-2016/

### Restoring AD objects from a backup

If wrong values were distributed across many AD objects by, for example, a script, you can use an existing backup to open the old/clean state in parallel and edit the live state using scripts.  
If you performed a Windows backup with built-in tools and therefore have a VHDX file of the domain controller available, you can restore individual objects as follows.

1. Mount the backup VHD until you have access to the Windows partition.
2. Open an administrative CMD
3. Mount the AD database with an additional port `dsamain -dbpath "G:\Windows\NTDS\ntds.dit" -ldapport 10389` and leave the CMD window open afterwards. (Closing the window also closes the database connection)
4. From now on, access to AD is available via **Servername:10389**.

#### Source:
https://stealthbits.com/blog/how-to-rollback-and-recover-active-directory-object-attributes/

# Windows Update

## Windows Update stays stuck at 0 percent

KB3200970 must be installed manually; after that, updates should work again. In my case it occurred on a server where I had performed an upgrade. You can download the update via the [Windows Update Catalog](https://www.catalog.update.microsoft.com/Search.aspx?q=KB3200970%7C)

### Source:
https://www.antary.de/2016/12/09/windows-server-2016-update-haengt-bei-0/
