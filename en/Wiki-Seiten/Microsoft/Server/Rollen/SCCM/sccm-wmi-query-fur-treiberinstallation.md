---
title: sccm-wmi-query-fur-treiberinstallation
description: 
published: true
date: 2023-12-31T13:34:59.574Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:34:56.457Z
---

# SCCM WMI Query for Driver Installation

# <span class="mw-headline" id="bkmrk-am-client-1">On the Client</span>

If you want to assign a package, e.g. a driver package, to a specific computer, you must run a WMI query that uniquely identifies the PC. The simplest way is to declare it via the computer model, although with many motherboards no name is transmitted (useful if you want to deploy by group, e.g. all DELL D430s). To make it unique, you should use the computer's UUID.

<div class="vector-body" id="bkmrk-computermodell"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Computer model

</div></div></div>```
WMIC ComputerSystem GET Model
```

<div class="vector-body" id="bkmrk-uuid"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- UUID

</div></div></div>```
WMIC CSProduct GET UUID
```

# <span class="mw-headline" id="bkmrk-am-sccm-1">On SCCM</span>

A Select query is entered on SCCM.

<div class="vector-body" id="bkmrk-computermodell-1"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Computer model

</div></div></div>```
SELECT * FROM Win32_ComputerSystem WHERE Model LIKE “%D430%”
```

<div class="vector-body" id="bkmrk-uuid-1"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- UUID

</div></div></div>```
SELECT * FROM Win32_ComputerSystemProduct WHERE UUID LIKE “%D43014-63452-3986F%”
```

# <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

[http://systemmanagement.ro/blog/2009/05/22/install-drivers-by-computer-model-using-wmi-query/](http://systemmanagement.ro/blog/2009/05/22/install-drivers-by-computer-model-using-wmi-query/)
