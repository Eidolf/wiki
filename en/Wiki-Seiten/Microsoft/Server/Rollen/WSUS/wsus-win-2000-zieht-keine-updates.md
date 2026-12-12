---
title: wsus-win-2000-zieht-keine-updates
description: 
published: true
date: 2023-12-31T14:37:30.325Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:37:27.242Z
---

# WSUS Win 2000 Not Pulling Updates

Windows 2000 clients no longer pull WSUS updates, and no helpful error message appears in Event Viewer. In WindowsUpdate.log under "C:\\WindowsNT\\WindowsUpdate.log", the following is displayed:

```
2011-11-23 10:22:46:750 1036 74c Misc Validating signature for C:\WINNT\SoftwareDistribution\Download\5eec8c5b386a4412753bdd033b3363ee\650a4537454d6e51e143883502047d29b328bcd6:
2011-11-23 10:22:46:797 1036 74c Misc WARNING: Error: 0x800b0109 when verifying trust for C:\WINNT\SoftwareDistribution\Download\5eec8c5b386a4412753bdd033b3363ee\650a4537454d6e51e143883502047d29b328bcd6
2011-11-23 10:22:46:797 1036 74c Misc WARNING: Digital Signatures on file C:\WINNT\SoftwareDistribution\Download\5eec8c5b386a4412753bdd033b3363ee\650a4537454d6e51e143883502047d29b328bcd6 are not trusted: Error 0x800b0109
2011-11-23 10:22:46:797 1036 74c DnldMgr WARNING: File failed postprocessing, error = 800b0109
```

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-erkl%C3%A4rung%3A-1">Explanation:</span>

Microsoft released a new root certificate that was no longer distributed via Windows Updates to Win2000 clients, and therefore a connection to WSUS can no longer be established.

# <span id="bkmrk--1"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A-1">Solution:</span>

Install the new root certificate "Microsoft Root Certificate Authority" with the expiration date of 05/10/2021 as a trusted root certificate. It can be exported from any other computer.

Furthermore, the following DLL files can be re-registered if the certificate is already present:

```
Regsvr32 WINTRUST.DLL
Regsvr32 INITPKI.DLL
Regsvr32 DSSENH.DLL
Regsvr32 RSAENH.DLL 
Regsvr32 Gpkcsp.dll
Regsvr32 Sccbase.dll
Regsvr32 Slbcsp.dll
Regsvr32 CRYPTDLG.DLL
Regsvr32 Mssip32.dll
```

# <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://social.technet.microsoft.com/Forums/en-US/Forefrontclientgeneral/thread/7fcae7e1-85c7-43d9-8193-0ad10c4161e0" rel="nofollow">http://social.technet.microsoft.com/Forums/en-US/Forefrontclientgeneral/thread/7fcae7e1-85c7-43d9-8193-0ad10c4161e0</a>
```
