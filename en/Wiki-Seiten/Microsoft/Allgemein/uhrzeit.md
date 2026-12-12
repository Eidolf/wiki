---
title: Time
description: 
published: true
date: 2025-10-13T14:01:05.406Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:29:17.839Z
---

# Time

## Configure Time Zone
### Time Zone with PowerShell
`
Set-TimeZone -Name "Central European Standard Time"
`

# Time Synchronization

## Registry Entry for w32time

`
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\W32Time\Parameters
`

<table border="1" class="wikitable"><caption>Parameters</caption>
<tbody>
<tr><th>Value Name</th><th> </th><th>Data Type</th><th> </th><th>Description!</th></tr><tr><td>Type</td><td> </td><td>REG\_SZ</td><td> </td><td>Used to control how a computer synchronizes. Nt5DS = Synchronize according to domain hierarchy (default)

NTP = Synchronize according to manually configured source

NoSync = Do not synchronize time

With the value "Nt5DS", no manually configured source can be used.
</td></tr>
</tbody>
</table>

### Source:
http://www.winfaq.de/faq_html/Content/tip1500/onlinefaq.php?h=tip1749.htm

## Manually Enter PDC Time Source

Check which configuration is currently stored.
`w32tm /query /configuration`

To display the currently configured servers outside of the configuration, the following command can also help.
`w32tm /query /status`

To manually assign a time source to a PDC, enter the following:
`w32tm /config /manualpeerlist:"peer1, peer2" /syncfromflags:manual /reliable:yes /update`
> *Ready-to-use example with NTP Germany Pool (can be used directly):
> `w32tm /config /manualpeerlist:"de.pool.ntp.org" /syncfromflags:manual /reliable:yes /update`*
{.is-info}


In the event of a transfer of the PDC FSMO role, the old PDC may continue to interfere.
Therefore, the following commands must be run on the old PDC (some commands are there to force the change and are therefore redundant)
```
w32tm /config /syncfromflags:domhier /reliable:no /update
net stop w32time
net start w32time
w32tm /config /syncfromflags:domhier /update
w32tm /resync
```

### Source:
http://technet.microsoft.com/en-us/library/cc786897(WS.10).aspx
http://technet.microsoft.com/en-us/library/cc773013(WS.10).aspx
http://blog.kopfteam.de/timeserver-sauber-konfigurieren-neue-methode/

# Time Service Issues

If net start w32time does not work because an error message states that it cannot find a file, first re-register w32tm.
- w32tm /unregister
- w32tm /register

## Source:
http://blogs.technet.com/b/industry_insiders/archive/2006/08/29/w32-tm-service.aspx
