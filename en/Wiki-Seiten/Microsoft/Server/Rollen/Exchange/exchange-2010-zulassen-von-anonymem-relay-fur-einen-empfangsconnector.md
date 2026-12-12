---
title: exchange-2010-zulassen-von-anonymem-relay-fur-einen-empfangsconnector
description: 
published: true
date: 2023-12-31T13:32:43.022Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:32:39.628Z
---

# Exchange 2010 Allowing Anonymous Relay on a Receive Connector

# <span class="mw-headline" id="bkmrk-beispiel%3A-1">Example:</span>

## <span class="mw-headline" id="bkmrk-erstellen-des-empfan-1">Use the Shell to create the Receive connector</span>

This example uses the `New-ReceiveConnector` cmdlet to create the "Anonymous Relay" Receive connector, which listens on the local IP address `10.2.3.4` on port 25 from a source server with the IP address `192.168.5.77`:

```
New-ReceiveConnector -Name "Anonymous Relay" -Usage Custom -PermissionGroups AnonymousUsers -Bindings 10.2.3.4:25 -RemoteIpRanges 192.168.5.77
```

## <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-erteilen-von-relaybe-1">Use the Shell to grant relay permissions to anonymous connections on the new Receive connector</span>

This example retrieves the specified Receive connector information and pipes the result to the `Add-ADPermission` cmdlet to configure relay permissions for anonymous connections on the new Receive connector.

```
Get-ReceiveConnector "Anonymous Relay" | Add-ADPermission -User "NT AUTHORITY\ANONYMOUS LOGON" -ExtendedRights "Ms-Exch-SMTP-Accept-Any-Recipient"
```

Note:  
For the PowerShell command on a German AD, `"NT-Autorität\Anonymous-Anmeldung"` must be entered in German for the Anonymous user.

# <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://technet.microsoft.com/de-de/library/bb232021.aspx" rel="nofollow">http://technet.microsoft.com/de-de/library/bb232021.aspx</a>
```
