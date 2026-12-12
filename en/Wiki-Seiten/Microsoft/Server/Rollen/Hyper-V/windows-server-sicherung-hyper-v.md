---
title: windows-server-backup-hyper-v
description: 
published: true
date: 2023-12-31T14:34:59.905Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:34:56.686Z
---

# Windows Server Backup Hyper-V

# <span class="mw-headline" id="bkmrk-beschreibung">Description</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Windows_Server_Sicherung_Hyper-V&action=edit&section=1 "Edit section: Description")<span class="mw-editsection-bracket">\]</span></span>

By default, Windows Server Backup cannot back up Hyper-V; for this, the Hyper-V VSS Provider must first be made available to the backup feature.

# <span class="mw-headline" id="bkmrk-batchdateien">Batch Files</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Windows_Server_Sicherung_Hyper-V&action=edit&section=2 "Edit section: Batch Files")<span class="mw-editsection-bracket">\]</span></span>

The following code can be written into a batch file first to check whether the Hyper-V registry entry for Windows Server Backup is present, and if not, to add it with the second batch file.

## <span class="mw-headline" id="bkmrk-hyperv-vss-check.bat-1">HyperV-VSS-Check.bat</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Windows_Server_Sicherung_Hyper-V&action=edit&section=3 "Edit section: HyperV-VSS-Check.bat")<span class="mw-editsection-bracket">\]</span></span>

```
reg query "HKLM\Software\Microsoft\Windows nt\currentversion\WindowsServerBackup\Application Support\{66841CD4-6DED-4F4B-8F17-FD23F8DDC3DE}" /s
```

## <span class="mw-headline" id="bkmrk-hyperv-vss.bat">HyperV-VSS.bat</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Windows_Server_Sicherung_Hyper-V&action=edit&section=4 "Edit section: HyperV-VSS.bat")<span class="mw-editsection-bracket">\]</span></span>

```
reg add "HKLM\Software\Microsoft\Windows nt\currentversion\WindowsServerBackup\Application Support\{66841CD4-6DED-4F4B-8F17-FD23F8DDC3DE}"
reg add "HKLM\Software\Microsoft\Windows nt\currentversion\WindowsServerBackup\Application Support\{66841CD4-6DED-4F4B-8F17-FD23F8DDC3DE}" /v "Application Identifier" /t REG_SZ /d Hyper-V
```

# <span class="mw-headline" id="bkmrk-quelle%3A">Source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Windows_Server_Sicherung_Hyper-V&action=edit&section=5 "Edit section: Source:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="http://technet.microsoft.com/en-us/video/how-do-i-backup-hyper-v-with-windows-server-backup.aspx" rel="nofollow">http://technet.microsoft.com/en-us/video/how-do-i-backup-hyper-v-with-windows-server-backup.aspx</a>
```
