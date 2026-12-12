---
title: vdi-disconnection-on-group-policy-update
description: 
published: true
date: 2023-12-31T14:37:16.188Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:37:13.021Z
---

# VDI Disconnection on Group Policy Update

Disconnection of the VDI remote session when Group Policy is updated.

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A-1">Solution:</span>

Modify the following registry key on the server

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server\fDenyTSConnections
```

Change the value from the default "1" to "0". This must also be done on every individual VDI desktop, since each one operates independently of the others.

# <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
Will be added later
```
