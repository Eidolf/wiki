---
title: DHCP Migration
description: 
published: true
date: 2023-12-31T13:32:07.332Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:32:04.308Z
---

# DHCP Migration

# <span class="mw-headline" id="bkmrk-server-2003-zu-serve-1">Server 2003 to Server 2008</span>

## <span class="mw-headline" id="bkmrk-ablauf-1">Procedure</span>

<div class="vector-body" id="bkmrk-eingabe-server-2003%3A"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Command on Server 2003: " netsh dhcp server export c:\\dateiname " <dl><dd>Exports the DHCP configuration to a file under C: with the corresponding filename</dd><dd>In case of an error when importing with the corresponding file, the DHCP scopes must be specified directly; for example, with the command " c:\\dateiname 192.168.1.0 172.16.31.0 " only the scopes **192.168.1.0** and **172.16.31.0** are exported to the file.</dd></dl>
2. Command on Server 2003: " net stop dhcp-server "
3. Command on Server 2008: " netsh dhcp server import c:\\dateiname "

</div></div></div>## <span class="mw-headline" id="bkmrk-fehlermeldung-1">Error Message</span>

e.g. Error importing option "6"

<div class="vector-body" id="bkmrk-l%C3%B6sung%3A-im-dhcp-die-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Solution: Uncheck the server option (option "6" = DNS) in DHCP

</div></div></div>## <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://www.eggheadcafe.com/microsoft/Windows-Server/35630160/dhcp-export--import-unter-w2k8.aspx" rel="nofollow">http://www.eggheadcafe.com/microsoft/Windows-Server/35630160/dhcp-export--import-unter-w2k8.aspx</a>
```

# <span class="mw-headline" id="bkmrk-server-2008-zu-serve-1">Server 2008 to Server 2012</span>

## <span class="mw-headline" id="bkmrk-ablauf-3">Procedure</span>

<div class="vector-body" id="bkmrk-dhcp-rolle-am-zielse"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Install the DHCP role on the target server; this enables the PowerShell cmdlets
2. Open PowerShell on Server 2012
3. Export-DhcpServer –ComputerName win2k8r2-dhcp.corp.contoso.com -Leases -File C:\\export\\dhcpexp.xml -verbose
4. Import-DhcpServer –ComputerName DHCP1.corp.contoso.com -Leases –File C:\\export\\dhcpexp.xml -BackupPath C:\\dhcp\\backup\\ -Verbose
5. Disable or remove the DHCP role on the old server

</div></div></div>## <span class="mw-headline" id="bkmrk-quelle%3A-3">Source:</span>

```
<a class="external free" href="http://blogs.technet.com/b/teamdhcp/archive/2012/09/11/migrating-existing-dhcp-server-deployment-to-windows-server-2012-dhcp-failover.aspx" rel="nofollow">http://blogs.technet.com/b/teamdhcp/archive/2012/09/11/migrating-existing-dhcp-server-deployment-to-windows-server-2012-dhcp-failover.aspx</a>
```