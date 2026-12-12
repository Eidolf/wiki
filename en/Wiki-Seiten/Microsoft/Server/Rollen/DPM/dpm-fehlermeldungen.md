---
title: dpm-fehlermeldungen
description: 
published: true
date: 2023-12-31T14:31:52.015Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:31:48.415Z
---

# DPM Error Messages

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-wsb-event-id%3A-521%2C-w-1">WSB Event ID: 521, WSB Error Code: 0x807800A1</span>

## <span class="mw-headline" id="bkmrk-fehlermeldung%3A-1">Error message:</span>

```
DPM cannot create a backup because Windows Server Backup (WSB) on the protected computer encountered an error
(WSB Event ID: 521, WSB Error Code:  0x807800A1).
(ID 30229 Details: Internal error code: 0x809909FB)
```

## <span class="mw-headline" id="bkmrk-in-der-ereignisanzei-1">This error can be found in Event Viewer:</span>

```
Volume Shadow Copy Service warning: ASR writer Error 0x80070001. hr = 0x00000000
Operation:

PrepareForBackup event

PrepareForBackup event

Context:

Execution Context: ASR Writer

Execution Context: Writer

Writer Class Id: {be000cbe-11fe-4426-9c58-531aa6355fc4}

Writer Name: ASR Writer

Writer Instance ID: {1ccde221-84af-4883-8f77-5d59953bca5e}
```

## <span id="bkmrk--1"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A">Solution:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=4 "Edit section: Solution:")<span class="mw-editsection-bracket">\]</span></span>

An OEM partition appears to be present and set as the active partition; the primary partition must be set to active.

<div class="vector-body" id="bkmrk-diskpart-select-disk"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Diskpart
2. **select disk** (disk with OEM/Recovery/C: partition)
3. **select Partition** (partition with OEM/Recovery that is shown as the system partition)
4. **inactive**
5. **select Partition** (the main system partition, usually C:)
6. **active**
7. Exit Diskpart with Exit
8. Enter `BCDBOOT c:\windows /s C:` (if the system partition is C:)
9. Reboot
10. Verify that the OEM/Recovery partition is no longer listed as the system partition

</div></div></div>## <span class="mw-headline" id="bkmrk-quelle%3A">Source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=5 "Edit section: Source:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="http://itcookbook.net/blog/removing-windows-7-recovery-partition" rel="nofollow">http://itcookbook.net/blog/removing-windows-7-recovery-partition</a>
<a class="external free" href="http://social.technet.microsoft.com/forums/en-US/winservergen/thread/f5e53544-3a00-4863-a5bf-594b3310c4f2/" rel="nofollow">http://social.technet.microsoft.com/forums/en-US/winservergen/thread/f5e53544-3a00-4863-a5bf-594b3310c4f2/</a>
```

# <span class="mw-headline" id="bkmrk-id%3A-3055-0x8000ffff">ID: 3055 0x8000FFFF</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=6 "Edit section: ID: 3055 0x8000FFFF")<span class="mw-editsection-bracket">\]</span></span>

## <span class="mw-headline" id="bkmrk-fehlermeldung%3A-2">Error message:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=7 "Edit section: Error message:")<span class="mw-editsection-bracket">\]</span></span>

When attempting to perform an Item Level Recovery, the following message appears when trying to access the VHD file.

```
DPM is unable to enumerate on computer (dpmserver). Please ensure that ist accessible to protection agent.
ID: 3055
Details: Catastrophic Failure (0x8000FFFF)
```

## <span id="bkmrk--2"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A-1">Solution:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=8 "Edit section: Solution:")<span class="mw-editsection-bracket">\]</span></span>

Check whether Automount is enabled on the DPM server

<div class="vector-body" id="bkmrk-cmd-%C3%B6ffnen-diskpart%C2%A0"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Open CMD
2. Enter **diskpart**
3. Enter **automount**

</div></div></div>If it is disabled, enter the following commands in a command prompt

<div class="vector-body" id="bkmrk-cmd-%C3%B6ffnen-mountvol-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Open CMD
2. Enter **mountvol /e**

</div></div></div>## <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=9 "Edit section: Source:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="http://social.technet.microsoft.com/Forums/en-AU/dpmhypervbackup/thread/0e89671e-cc29-4643-b2c8-c60395f7dcd1" rel="nofollow">http://social.technet.microsoft.com/Forums/en-AU/dpmhypervbackup/thread/0e89671e-cc29-4643-b2c8-c60395f7dcd1</a>
```

# <span class="mw-headline" id="bkmrk-id%3A-30112-0x800423f3-1">ID: 30112 0x800423F3</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=10 "Edit section: ID: 30112 0x800423F3")<span class="mw-editsection-bracket">\]</span></span>

## <span class="mw-headline" id="bkmrk-fehlermeldung%3A-3">Error message:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=11 "Edit section: Error message:")<span class="mw-editsection-bracket">\]</span></span>

DPM cannot back up a virtual guest machine on a specific cluster/Hyper-V node.

## <span id="bkmrk--3"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A-2">Solution:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=12 "Edit section: Solution:")<span class="mw-editsection-bracket">\]</span></span>

Restart the **Hyper-V Virtual Machine Management** **(Hyper-V-Verwaltung für virtuelle Computer)** service

## <span class="mw-headline" id="bkmrk-quelle%3A-2">Source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=13 "Edit section: Source:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="http://social.technet.microsoft.com/Forums/en-US/winserverhyperv/thread/3b6e3816-f8d4-4cd5-be25-6727ea4f31a7/" rel="nofollow">http://social.technet.microsoft.com/Forums/en-US/winserverhyperv/thread/3b6e3816-f8d4-4cd5-be25-6727ea4f31a7/</a>
```

## <span class="mw-headline" id="bkmrk-fehlermeldung2%3A">Error message 2:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=14 "Edit section: Error message 2:")<span class="mw-editsection-bracket">\]</span></span>

DPM cannot back up a virtual guest machine on a specific cluster/Hyper-V node running a SQL Server with multiple instances.

## <span class="mw-headline" id="bkmrk-zusatz%3A">Additional note:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=15 "Edit section: Additional note:")<span class="mw-editsection-bracket">\]</span></span>

As a cross-check, you can try whether the second SQL instance can be backed up.

## <span id="bkmrk--4"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung2%3A">Solution 2:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=16 "Edit section: Solution 2:")<span class="mw-editsection-bracket">\]</span></span>

The security user `NT AUTHORITY\SYSTEM` (`NT-Autorität\System`) required for the SQL VSS Provider must have the **sysadmin** role on every instance.

# <span class="mw-headline" id="bkmrk-id%3A-30111-0x800423f4-1">ID: 30111 0x800423F4</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=17 "Edit section: ID: 30111 0x800423F4")<span class="mw-editsection-bracket">\]</span></span>

## <span class="mw-headline" id="bkmrk-fehlermeldung%3A-4">Error message:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=18 "Edit section: Error message:")<span class="mw-editsection-bracket">\]</span></span>

When attempting to start a synchronization of protected virtual machines, the following message appears.

```
Der Status von VSS Writer für Anwendung oder des VSS-Anbieters ist ungültig. Der Status ist entweder
beim Ausführen des aktuellen Vorgangs ungültig geworden oder war schon vorher ungültig.(ID 30111
VssError:Für den Generator wurde ein nicht vorübergehender Fehler festgestellt.
Wenn der Sicherungsvorgang wiederholt wird,tritt der Fehler höchstwahrscheinlich erneut auf. (0x800423F4))
```

## <span id="bkmrk--5"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A-3">Solution:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=19 "Edit section: Solution:")<span class="mw-editsection-bracket">\]</span></span>

Check whether Automount is enabled on the individual cluster nodes; if not, enable it on all cluster nodes

<div class="vector-body" id="bkmrk-cmd-%C3%B6ffnen-diskpart%C2%A0-1"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Open CMD
2. Enter **diskpart**
3. Enter **automount**

</div></div></div>If it is disabled, enter the following commands in a command prompt

<div class="vector-body" id="bkmrk-cmd-%C3%B6ffnen-mountvol--1"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Open CMD
2. Enter **mountvol /e**

</div></div></div>## <span class="mw-headline" id="bkmrk-zusatz%3A-1">Additional note:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=20 "Edit section: Additional note:")<span class="mw-editsection-bracket">\]</span></span>

On a second DPM server, the same error message can mean something else; the second link under Sources describes the problem here and offers a suggested solution

## <span class="mw-headline" id="bkmrk-quelle%3A-3">Source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=21 "Edit section: Source:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="http://blogs.technet.com/b/davguents_blog/archive/2011/02/03/dpm-2010-backup-error-0x800423f4.aspx" rel="nofollow">http://blogs.technet.com/b/davguents_blog/archive/2011/02/03/dpm-2010-backup-error-0x800423f4.aspx</a>
<a class="external free" href="http://social.technet.microsoft.com/Forums/en-US/dpmdrbackup/thread/413207bd-f907-45bb-b26b-7bcd0f6ada3a/" rel="nofollow">http://social.technet.microsoft.com/Forums/en-US/dpmdrbackup/thread/413207bd-f907-45bb-b26b-7bcd0f6ada3a/</a>
```

# <span class="mw-headline" id="bkmrk-id%3A-30111-0x80042308-1">ID: 30111 0x80042308</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=22 "Edit section: ID: 30111 0x80042308")<span class="mw-editsection-bracket">\]</span></span>

## <span class="mw-headline" id="bkmrk-fehlermeldung%3A-5">Error message:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=23 "Edit section: Error message:")<span class="mw-editsection-bracket">\]</span></span>

When attempting to start a synchronization of protected SQL databases, the following message appears.

```
Der Status von VSS Writer für Anwendung oder des VSS-Anbieters ist ungültig. Der Status ist entweder
beim Ausführen des aktuellen Vorgangs ungültig geworden oder war schon vorher ungültig.(ID 30111: Details: VssError:
Das angegebene Objekt wurde nicht gefunden. (0x80042308))
```

[Datei:DPM-Fehler-80042308.png](https://wiki.eidolf.de/index.php?title=Spezial:Hochladen&wpDestFile=DPM-Fehler-80042308.png "Datei:DPM-Fehler-80042308.png")

## <span class="mw-headline" id="bkmrk-in-der-ereignisanzei-3">This error can be found in Event Viewer:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=24 "Edit section: This error can be found in Event Viewer:")<span class="mw-editsection-bracket">\]</span></span>

```
Ereignis-ID: 24581: Sqllib-Fehler: Die Systemtabelle 'sys.databases' in der SQL Server-Instanz XXX ist leer.
```

[Datei:Ereignis-24581-Uebersicht.png](https://wiki.eidolf.de/index.php?title=Spezial:Hochladen&wpDestFile=Ereignis-24581-Uebersicht.png "Datei:Ereignis-24581-Uebersicht.png")  
[Datei:Ereignis-24581.png](https://wiki.eidolf.de/index.php?title=Spezial:Hochladen&wpDestFile=Ereignis-24581.png "Datei:Ereignis-24581.png")

**Matching message on the Microsoft website:**

```
Message 3
When you use SQL Server VSS Writer to create a backup copy, you may encounter the following error message:

Log Name: Application
Source: SQLWRITER
Event ID: 24581
Task Category: None
Level: Error
Description:
Sqllib error: System table sys.sysdatabases in SQL Server instance < SQL Server name > is empty.
If the Local System account does not have ALTER ANY DATABASE or VIEW ANY DATABASE server-level permission or CREATE DATABASE permission in
the master database, the above error will occur because it cannot query the sys.databases catalog view.
db_datareader rights are not sufficient for this operation to succeed.
```

## <span id="bkmrk--6"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A-4">Solution:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=25 "Edit section: Solution:")<span class="mw-editsection-bracket">\]</span></span>

<div class="vector-body" id="bkmrk-sql-management-studi"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Open SQL Management Studio
2. Connect to the instance specified in the error
3. Open the properties of the instance
4. Select Permissions
5. Add NT AUTHORITY\\SYSTEM (NT-AUTORITÄT\\SYSTEM)
6. Grant permission to **Alter** and **View** any database
7. Open the properties of the **master** database
8. Select Permissions
9. Add NT AUTHORITY\\SYSTEM (NT-AUTORITÄT\\SYSTEM)
10. Grant permission to **Create** database

</div></div></div>## <span class="mw-headline" id="bkmrk-quelle%3A-4">Source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Fehlermeldungen&action=edit&section=26 "Edit section: Source:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="http://support.microsoft.com/kb/919023/de" rel="nofollow">http://support.microsoft.com/kb/919023/de</a>
```
