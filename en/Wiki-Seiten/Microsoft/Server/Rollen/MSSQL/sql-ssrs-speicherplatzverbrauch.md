---
title: SQL SSRS Disk Space Usage
description: 
published: true
date: 2023-12-31T14:35:21.170Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:35:17.873Z
---

# SQL SSRS Disk Space Usage

# <span class="mw-headline" id="bkmrk-report-log-konfiguri-1">Configure Report Log</span>

The report log configuration must be set under " \\Program Files\\Microsoft SQL Server\\MSRS10\_50.&lt;instance name&gt;\\Reporting Services\\ReportServer\\bin\\ReportingServicesrService.exe.config "

## <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://msdn.microsoft.com/en-us/library/ms156500.aspx" rel="nofollow">http://msdn.microsoft.com/en-us/library/ms156500.aspx</a>
```

# <span class="mw-headline" id="bkmrk-speicherplatzmangel-1">Low Disk Space</span>

The report directory " \\Program Files\\Microsoft SQL Server\\MSRS10\_50.&lt;instance name&gt;\\ " often uses a very large amount of disk space. You can follow the cleanup procedures in the source here.

## <span class="mw-headline" id="bkmrk-quelle%3A-3">Source:</span>

```
<a class="external free" href="http://www.mssqltips.com/tip.asp?tip=1810" rel="nofollow">http://www.mssqltips.com/tip.asp?tip=1810</a>
```
