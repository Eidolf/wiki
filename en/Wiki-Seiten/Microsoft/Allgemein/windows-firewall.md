---
title: windows-firewall
description: 
published: true
date: 2023-12-31T13:29:25.471Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:29:22.461Z
---

# Windows Firewall

# <span class="mw-headline" id="bkmrk-powershell-1">PowerShell</span>

## <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-zulassen-eingehender-1">Allow Inbound Connections for Network Profile</span>

`Set-NetFirewallProfile -Profile Domain,Private,Public -DefaultInboundAction Allow`

## <span class="mw-headline" id="bkmrk-quellen%3A-1">Sources:</span>

```
<a class="external free" href="https://msdn.microsoft.com/de-de/library/hh831755(v=ws.11).aspx" rel="nofollow">https://msdn.microsoft.com/de-de/library/hh831755(v=ws.11).aspx</a>
```
