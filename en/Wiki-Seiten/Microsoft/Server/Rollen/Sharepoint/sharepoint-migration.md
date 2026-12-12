---
title: SharePoint Migration
description: 
published: true
date: 2023-12-31T14:35:54.272Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:35:51.034Z
---

# SharePoint Migration

**Starting Situation:**

<div class="vector-body" id="bkmrk-quellserver-spsalt.f"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Source server spsalt.firma.local (Server 2008 Standard Edition X64 with SharepointServices 3.0 SP1 X64)
2. Target server spsneu.firma.local (Server 2008 Standard Edition X64)

</div></div></div>**Preparation:**

<div class="vector-body" id="bkmrk-installieren-von-sha"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Install SharepointServices 3.0 SP1 X64 on the target server (base installation only according to the wizard)
2. Disable User Account Control on both the source and target servers (can cause an "Access denied" error message during backup)

</div></div></div>**Backup and Restore:**

<div class="vector-body" id="bkmrk-eingabeaufforderung-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Open a command prompt on the source server
2. Change to the directory ‘‘C:\\Program Files\\Common Files\\Microsoft Shared\\Web Server Extensions\\12\\BIN"
3. Start the backup with the following command: stsadm.exe -o backup -url [http://spsalt](http://spsalt/) -filename c:\\sicherung-spsalt\\backup.dat -overwrite <dl><dd>(Now the backup is created in the specified path)</dd></dl>
4. Copy the backup to the target server
5. Open a command prompt on the target server
6. On the target server, change to the directory ‘‘C:\\Program Files\\Common Files\\Microsoft Shared\\Web Server Extensions\\12\\BIN"
7. Start the restore with the following command: stsadm.exe -o restore -url [http://spsneu](http://spsneu/) -filename c:\\sicherung-spsalt\\backup.dat -overwrite
8. Now open SharePoint 3.0 Central Administration
9. Under "Application Management" - "Policy for Web Application", add an administrator with permissions on SharePoint site users
10. Now the SharePoint sites should be available at the new URL [http://spsneu/default.aspx](http://spsneu/default.aspx)

</div></div></div>**Post-processing:**

<div class="vector-body" id="bkmrk-eventuell-m%C3%BCssen-log"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Logos and other images may need to be manually updated afterwards

</div></div></div>  
  
The scenario described above covers only the bare basics for a backup and restore to another system.

Source:

```
Some forum, I need to look it up
```