---
title: Time Service Issues
description: 
published: true
date: 2023-12-31T14:29:45.178Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:29:41.993Z
---

# Time Service Issues

If net start w32time does not work because an error message states that it cannot find a file, first re-register w32tm.

<div class="vector-body" id="bkmrk-w32tm-%2Funregister-w3"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- w32tm /unregister
- w32tm /register

</div></div></div>Source:

```
<a class="external free" href="http://blogs.technet.com/b/industry_insiders/archive/2006/08/29/w32-tm-service.aspx" rel="nofollow">http://blogs.technet.com/b/industry_insiders/archive/2006/08/29/w32-tm-service.aspx</a>
```
