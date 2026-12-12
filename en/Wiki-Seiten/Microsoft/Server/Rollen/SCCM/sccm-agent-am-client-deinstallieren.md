---
title: sccm-agent-am-client-deinstallieren
description: 
published: true
date: 2023-12-31T13:34:40.581Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:34:37.442Z
---

# Uninstalling the SCCM Agent on the Client

# <span class="mw-headline" id="bkmrk-vor-sccm-2007-1">Before SCCM 2007</span>

Run command **ccmclean**

# <span class="mw-headline" id="bkmrk-ab-sccm-2007-1">Starting with SCCM 2007</span>

<div class="vector-body" id="bkmrk-vor-windows-server-2"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">- Before Windows Server 2008: **C:\\Windows\\system32\\ccmsetup** is where **ccmsetup.exe** can be found.
- Starting with Windows Server 2008: **C:\\Windows\\ccmsetup** is where **ccmsetup.exe** can be found.

</div></div></div>```
ccmsetup.exe /uninstall
```