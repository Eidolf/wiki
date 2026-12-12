---
title: Windows Update
description: 
published: true
date: 2026-08-31T09:46:03.954Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:29:31.735Z
---

# Errors

## MS Updates are not installed properly

This tool checks MS Update for inconsistencies.  
  
Source:

http://support.microsoft.com/kb/947821

## Windows 7 and Windows 2008 R2 can no longer install updates after a certain point

If the operating systems mentioned have not received updates for a long time and the last patch level was before updates were switched to rollups, it may happen that no updates after August 2019 can be installed.  
This is related to the transition of patch packages from SHA1 encoding to SHA2 encoding.  
There was a patch for this in March 2019, which apparently is occasionally not installed along with rollups.

### Exact Error Description:

Windows Updates **KB4512506** or **KB4512486** cause error **0x80092004**  
All subsequent rollups show the exact same error in the DISM log or Windows Update log.

### Solution:

Install the Servicing Stack Update **KB4490628**  
[https://www.catalog.update.microsoft.com/Search.aspx?q=KB4490628](https://www.catalog.update.microsoft.com/Search.aspx?q=KB4490628)

### Source:
https://www.borncity.com/blog/2019/08/14/windows-updates-kb4512506-kb4512486-verursachen-error-0x80092004/

# Verify

## Search for KB Article with DISM

`dism /online /get-packages | findstr KB2894856`

## Update Settings via Registry

Path to the settings:  
`HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate`  
The following settings can be set, for example:

- "WUServer"="https://WSUS-Server.domain.de:8531"
- "WUStatusServer"="https://WSUS-Server.domain.de:8531"
- "UpdateServiceUrlAlternate"=""
- "ElevateNonAdmins"=dword:00000001
- "TargetGroupEnabled"=dword:00000001
- "TargetGroup"="Server-Patch-Tuesday"

Path to additional settings:  
`HKEY_LOCAL_MACHINE\SOFTWARE\Policies\Microsoft\Windows\WindowsUpdate\AU`  
The following settings can be set, for example:

- "UseWUServer"=dword:00000001
- "NoAutoRebootWithLoggedOnUsers"=dword:00000001
- "NoAutoUpdate"=dword:00000000
- "AUOptions"=dword:00000004
- "ScheduledInstallDay"=dword:00000006
- "ScheduledInstallTime"=dword:0000000c
- "ScheduledInstallThirdWeek"=dword:00000001

### Source:
https://docs.microsoft.com/en-us/previous-versions/windows/it-pro/windows-server-2008-R2-and-2008/cc708449(v=ws.10)
