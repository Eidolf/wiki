---
title: 0x1AD Error
description: 
published: true
date: 2023-12-31T13:35:54.922Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:35:51.932Z
---

# 0x1AD Error

<div class="vector-body" id="bkmrk-bei-server-2008-auf-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">- On Server 2008 
    - Install OOMADs.msi on affected domain controllers
    - Located under SCOM installation directory --&gt; HelperObjects --&gt; x64 or i386 --&gt; OOMADs.msi
    - After installation, restart the "System Center Manager" service

</div></div></div>During a push installation to the affected domain controller, this package is installed automatically. During a manual installation, the package must be installed afterwards (see the points above).
