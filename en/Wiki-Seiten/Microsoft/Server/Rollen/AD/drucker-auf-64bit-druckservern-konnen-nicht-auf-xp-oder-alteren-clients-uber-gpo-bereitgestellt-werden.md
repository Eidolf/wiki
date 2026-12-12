---
title: drucker-auf-64bit-druckservern-konnen-nicht-auf-xp-oder-alteren-clients-uber-gpo-bereitgestellt-werden
description: 
published: true
date: 2023-12-31T14:30:23.855Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:30:20.756Z
---

# Printers on 64-bit print servers cannot be deployed to XP or older clients via GPO

# <span class="mw-headline" id="bkmrk-info%3A-1">Info:</span>

Due to the missing connection to the required **PushPrinterConnections.exe**, printers cannot be deployed via a GPO on any clients prior to Windows Vista, unless an old 32-bit version of **PushPrinterConnections.exe** is used in the Group Policy.

# <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://technet.microsoft.com/en-us/library/cc722179(WS.10).aspx" rel="nofollow">http://technet.microsoft.com/en-us/library/cc722179(WS.10).aspx</a>
```
