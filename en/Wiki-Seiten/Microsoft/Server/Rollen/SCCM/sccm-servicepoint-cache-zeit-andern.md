---
title: Change SCCM Servicepoint Cache Time
description: 
published: true
date: 2023-12-31T13:34:54.945Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:34:51.873Z
---

# Change SCCM Servicepoint Cache Time

<div class="vector-body" id="bkmrk-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"></div></div>The PXE Servicepoint (WDS) under SCCM cached (caches) requests from clients for one hour, which led (leads) to problems with OS deployments.

Here the following value should be changed to e.g. 2 min (value: 120)

```
HKLM\Software\Microsoft\SMS\PXE\CacheExpire
```

# <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://www.mssccmfaq.de/2010/03/02/wds-pxe-servicepoint-cacheexpire/" rel="nofollow">http://www.mssccmfaq.de/2010/03/02/wds-pxe-servicepoint-cacheexpire/</a>
```