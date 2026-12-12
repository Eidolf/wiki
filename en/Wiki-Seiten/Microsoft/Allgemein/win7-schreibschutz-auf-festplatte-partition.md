---
title: Win7 Write Protection on Hard Drive / Partition
description: 
published: true
date: 2023-12-31T14:29:35.910Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:29:32.747Z
---

# Win7 Write Protection on Hard Drive / Partition

# <span class="mw-headline" id="bkmrk-info-1">Info</span>

A new "feature" introduced in Windows 7 and thus also in Windows 2008 R2 is that hard drives, individual partitions, USB sticks, and other media are mounted read-only under certain conditions. As a result, it is not even possible to create new folders or files in Windows Explorer.

# <span class="mw-headline" id="bkmrk-schreibschutz-aufheb-1">Remove Write Protection</span>

<div class="vector-body" id="bkmrk-diskpart-eingeben-fe"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Enter diskpart
2. Select hard drive
3. Enter ATTRIBUTES DISK CLEAR READONLY as the command

</div></div></div># <span class="mw-headline" id="bkmrk-quelle-1">Source</span>

```
<a class="external free" href="http://www.espend.de/artikel/schreibgeschuetzte-festplatte-partition-unter-windows-7-und-server-2008-r2.html" rel="nofollow">http://www.espend.de/artikel/schreibgeschuetzte-festplatte-partition-unter-windows-7-und-server-2008-r2.html</a>
```

```
<a class="external free" href="http://www.microsoft.com/windowsserver2003/evaluation/whyupgrade/supportedpaths.mspx" rel="nofollow">http://www.microsoft.com/windowsserver2003/evaluation/whyupgrade/supportedpaths.mspx</a>
```