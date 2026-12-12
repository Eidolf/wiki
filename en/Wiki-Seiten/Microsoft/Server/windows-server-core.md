---
title: windows-server-core
description: 
published: true
date: 2023-12-31T11:56:11.009Z
tags: 
editor: markdown
dateCreated: 2023-12-31T11:56:07.954Z
---

# Windows Server Core

# <span class="mw-headline" id="bkmrk-einrichten-1">Setup</span>

## <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-konfigurationsmen%C3%BC-1">Configuration Menu</span>

Enter the following command (works in PowerShell and CMD):  
`sconfig`

## <span class="mw-headline" id="bkmrk-zugriff-zulassen-1">Allow Access</span>

### <span class="mw-headline" id="bkmrk-dns-oder-hosteintrag-1">Create DNS or Hosts Entry</span>

If the computer is in a workgroup, do not forget to create a hosts entry or a DNS entry.

### <span class="mw-headline" id="bkmrk-firewallregeln-1">Firewall Rules</span>

For a Core server in a workgroup, remote management should still be enabled.  
For simplicity, I allowed inbound traffic completely:  
[Allow inbound connections for network profile](https://wiki.eidolf.de/index.php/Windows_Firewall#Zulassen_Eingehender_Verbindungen_f%C3%BCr_Netzwerkprofil "Windows Firewall")

### <span class="mw-headline" id="bkmrk-remote-management-1">Remote Management</span>

<div class="vector-body" id="bkmrk-server"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Server

</div></div></div>`winrm quickconfig`

<div class="vector-body" id="bkmrk-client"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Client

</div></div></div>`Set-Item wsman:\localhost\Client\TrustedHosts ServerFQDN -Concatenate -Force`

## <span class="mw-headline" id="bkmrk-quellen-1">Sources</span>

Add Server to Servermanager:

```
https://technet.microsoft.com/en-us/library/hh831453(v=ws.11).aspx
```

Remote Management: Server 2012 R2 &amp; Hyper-V – Workgroup:

```
<a class="external free" href="https://jack-brennan.com/remotely-manage-server-2012-r2-core-hyper-v-workgroup/" rel="nofollow">https://jack-brennan.com/remotely-manage-server-2012-r2-core-hyper-v-workgroup/</a>
```
