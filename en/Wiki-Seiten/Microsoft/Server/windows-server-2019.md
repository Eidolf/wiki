---
title: Windows Server 2019
description: 
published: true
date: 2023-12-31T11:56:06.323Z
tags: 
editor: markdown
dateCreated: 2023-12-31T11:56:03.173Z
---

# Windows Server 2019

# <span class="mw-headline" id="bkmrk-rollen-1">Roles</span>

## <span class="mw-headline" id="bkmrk-storage-migration-se-1">Storage Migration Service</span>

### <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="https://docs.microsoft.com/en-us/windows-server/storage/storage-migration-service/overview" rel="nofollow">https://docs.microsoft.com/en-us/windows-server/storage/storage-migration-service/overview</a>
```

# <span class="mw-headline" id="bkmrk-fehler-1">Errors</span>

## <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-wiederkehrende-meldu-1">Recurring Message After Improper Shutdown</span>

The message after a crash keeps appearing repeatedly, even though it is confirmed with a description every time.  
According to the source, it supposedly works to log in with the local administrator account, confirm it there, and then perform a reboot.  
A solution with somewhat less effort is also in the same thread: deleting a couple of registry entries.  
Under the path  
`Computer\HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\CurrentVersion\Reliability`  
Delete the following entries:  
**DirtyShutdown**  
**DirtyShutdownTime**

### <span class="mw-headline" id="bkmrk-quelle%3A-3">Source:</span>

```
<a class="external free" href="https://social.technet.microsoft.com/Forums/windowsserver/en-US/c543eed6-f647-4563-85ce-8e72d1b36a85/shutdown-event-tracker-keeps-appearing-after-installing-kb4490481-and-an-unexpected-shutdown?forum=ws2019" rel="nofollow">https://social.technet.microsoft.com/Forums/windowsserver/en-US/c543eed6-f647-4563-85ce-8e72d1b36a85/shutdown-event-tracker-keeps-appearing-after-installing-kb4490481-and-an-unexpected-shutdown?forum=ws2019</a>
```
