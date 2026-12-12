---
title: Command Prompt - CMD
description: 
published: true
date: 2026-09-02T12:02:17.932Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:28:44.725Z
---

# BootRec

Fix problems with the Windows boot sector.

1. `bootrec /FixMBR`
2. `bootrec /ScanOS`
3. `bootrec /RebuildBCD`
4. `bootrec /FixBoot`

If no operating system can be found anymore, you can write a boot entry with the following command.

`bcdboot C:\Windows /s C: /f BIOS`
## Source:
https://appuals.com/how-to-fix-bootrec-fixboot-access-denied-on-windows-78-and-10/
https://www.computerwoche.de/a/windows-10-boot-manager-anpassen-entfernen-und-reparieren,2079024,2

# Scripting
[batch-erstellen-cmd-befehle](/en/Wiki-Seiten/Microsoft/Allgemein/batch-erstellen-cmd-befehle)

# Symbolic Link ( mklink )

1. mklink is used to redirect files or paths so that the target file being modified can be edited from any starting location. The first example is the default mklink usage without options, linking a file.
`mklink E:\Ausgangsordner\Ausgangsdatei.txt C:\Users\Zielordner\Zieldatei.txt`
2. With **/j** you create a directory junction. This is primarily used to redirect a folder to another path. It is also strictly necessary for remote access from other computers since symbolic links to a path cannot do this. Furthermore, the source folder must not already exist; it is created by the command.
`mklink /j E:\Ausgangsordner C:\Users\Zielordner`
3. With **/d** you create a symbolic link to a path (the default in item 1 without an option is to a file). It is similar to the /j option, but remote access is problematic.
`mklink /d E:\Ausgangsordner C:\Users\Zielordner`
4. With **/h** you create a hard link. Hard links link files in different folders on the same volume.
`mklink /h C:\Ausgangsordner\Ausgangsdatei.txt C:\Users\Zielordner\Zieldatei.txt`

## Source:

https://technet.microsoft.com/de-de/library/cc753194(v=ws.10).aspx
https://superuser.com/questions/343074/directory-junction-vs-directory-symbolic-link
https://msdn.microsoft.com/de-de/library/windows/desktop/aa365006(v=vs.85).aspx

# Assign Permissions

## icacls

`ICACLS name /save aclfile \[/T\] \[/C\] \[/L\] \[/Q\]`
Stores the DACLs for the files and folders that match the name into the ACL file for later use with "/restore". Note that SACLs, owner, or integrity labels are not saved.

`ICACLS directory \[/substitute SidOld SidNew \[...\]\] /restore aclfile \[/C\] \[/L\] \[/Q\]`
Applies the stored ACLs to files in the directory.

`ICACLS name /setowner user \[/T\] \[/C\] \[/L\] \[/Q\]`
Changes the owner of all matching names. This option does not force a change of ownership; use the "takeown.exe" utility for that purpose.

`ICACLS name /findsid Sid \[/T\] \[/C\] \[/L\] \[/Q\]`
Finds all matching names that contain an ACL explicitly mentioning the SID.

`ICACLS name /verify \[/T\] \[/C\] \[/L\] \[/Q\]`
Finds all files whose ACL is not in canonical form or whose lengths are inconsistent with ACE counts.

`ICACLS name /reset \[/T\] \[/C\] \[/L\] \[/Q\]`
Replaces ACLs with default inherited ACLs for all matching files.

ICACLS name \[/grant\[:r\] Sid:perm\[...\]\] \[/deny Sid:perm \[...\]\] \[/remove\[:g|:d\]\] Sid\[...\]\] \[/T\] \[/C\] \[/L\] \[/Q\] \[/setintegritylevel Level:policy\[...\]\]

`/grant\[:r\] Sid:perm` grants the specified user access rights. With :r, the permissions replace any previously granted explicit permissions. Without :r, the permissions are added to any previously granted explicit permissions.

`/deny Sid:perm` explicitly denies the specified user access rights. An explicit deny ACE is added for the stated permissions and the same permissions in any explicit grant are removed.

`/remove\[:\[g|d\]\]` Sid removes all occurrences of SID in the ACL. With :g, it removes all occurrences of granted rights to that SID. With :d, it removes all occurrences of denied rights to that SID.

`/setintegritylevel \[(CI)(OI)\]Level` explicitly adds an integrity ACE to all matching files. The level is specified as one of these values: **L\[ow\] M\[edium\] H\[igh\]**. Inheritance options for the integrity ACE may precede the level and are applied only to directories.

/inheritance:e|d|r e - enables inheritance. d - disables inheritance and copies the ACEs. r - removes all inherited ACEs.

  
> Note:
> IDs may be in either numerical or friendly name form.
> If a numerical form is given, affix a \* to the beginning of the SID.
{.is-info}


/T indicates that this operation is performed on all matching files/directories below the directories specified in the name.

/C indicates that this operation will continue on all file errors. Error messages will still be displayed.

/L indicates that this operation is performed on a symbolic link itself versus its target.

/Q indicates that ICACLS should suppress success messages.

ICACLS preserves the canonical ordering of ACE entries: Explicit denials, Explicit grants, Inherited denials, Inherited grants.

`perm` is a permission mask and can be specified in one of two forms:
- A sequence of simple rights:
  - N - No access
  - F - Full access
  - M - Modify access
  - RX - Read and execute access
  - R - Read-only access
  - W - Write-only access
  - D - Delete access
- A comma-separated list in parentheses of specific rights: 
  - DE - Delete
  - RC - Read control
  - WDAC - Write DAC
  - WO - Write owner
  - S - Synchronize
  - AS - Access system security
  - MA - Maximum allowed
  - GR - Generic read
  - GW - Generic write
  - GE - Generic execute
  - GA - Generic all
  - RD - Read data/list directory
  - WD - Write data/add file
  - AD - Append data/add subdirectory
  - REA - Read extended attributes
  - WEA - Write extended attributes
  - X - Execute/traverse
  - DC - Delete child
  - RA - Read attributes
  - WA - Write attributes
- Inheritance rights may precede either form and are applied only to directories:
  - (OI) - Object inherit
  - (CI) - Container inherit
  - (IO) - Inherit only
  - (NP) - Don't propagate inherit
  - (I) - Permission inherited from parent container

Examples:

- `icacls "D:\test" /grant John:(OI)(CI)F`
Grants the user John full access to the folder D:\Test and inherits the permission to all subfolders and files.

- `icacls c:\windows\* /save AclFile /T`
Saves the ACLs for all files under "c:\windows" and its subdirectories to AclFile.

- `icacls c:\windows\ /restore AclFile`
Restores the ACLs for every file within AclFile that exists in "c:\windows" and its subdirectories.

- `icacls file /grant Administrator:(D,WDAC)`
Grants the user Administrator Delete and Write DAC permissions to the file.

- `icacls file /grant *S-1-1-0:(D,WDAC)`
Grants the user defined by SID S-1-1-0 Delete and Write DAC permissions to the file.


### Source:

http://stackoverflow.com/questions/2928738/how-to-grant-permission-to-users-for-a-directory-using-command-line-in-windows

# dism

## Install DotNet 3.5

`DISM /Online /Enable-Feature /FeatureName:NetFx3 /All /LimitAccess /Source:d:\sources\sxs`

# Install a Process as a Service

A third-party tool is required for this; a favorite is **"SRVSTART.EXE"**, which can be found in the source link.  
As a brief description of how to easily register an EXE as a service, proceed as follows.

1. Download and extract it, e.g., to C:\\SRVSTART (srvstart.exe should be in that folder in our example)
2. Check whether "msvcrt.dll" exists in the System32 folder (it should be there by default)
3. In the same folder, create a "srvstart.ini" with the following content:
\[Dienstname_zusammengeschrieben\]
startup=C:\\Programmpfad\\Programm.EXE
4. Open CMD as Admin
5. Install the service with the following command: `srvstart.exe install Dienstname -c C:\SRVSTART\SRVSTART.INI`
6. Start the service with `net start Dienstname`

## Source:
https://github.com/rozanski/srvstart
http://www.rozanski.org.uk/software (Original site, points to the GitHub page)

# xcopy

## Copy folders and subfolders with NTFS and share permissions

`Xcopy Quelle Ziel /O /X /E /H /K /Y /C`

## Description

- `/O` Copies file ownership and ACL information.
- `/X` Copies file audit settings (implies /O).
- `/E` Copies directories and subdirectories, including empty ones. Same as /S /E. May be used to modify /T.
- `/H` Copies hidden and system files also.
- `/K` Copies attributes. Normal xcopy will reset read-only attributes.
- `/Y` Suppresses prompting to confirm you want to overwrite an existing destination file.
- `/C` Continues copying even if errors occur.

## Source:

https://www.ubackup.com/backup-restore/xcopy-command-to-copy-folders-and-subfolders-6688.html

# wmic

## Read product key from BIOS

`wmic path softwarelicensingservice get OA3xOriginalProductKey`

# Terminal / RDS - Server
## Enable install mode for software
### Install
In this mode you can install software
```bash
change user /install

```
### Execute Mode
This enables normal execution mode, which should also be the default mode after a reboot.
```bash
change user /execute

```
### Query
Use this to check which mode is currently enabled.
```bash
change user /query

```
