---
title: TMG Service Pack 1
description: 
published: true
date: 2023-12-31T14:36:52.012Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:36:48.848Z
---

# TMG Service Pack 1

# <span class="mw-headline" id="bkmrk-fehler-1">Errors</span>

## <span class="mw-headline" id="bkmrk-sql-logging-1">SQL Logging</span>

Log files written to an enterprise SQL Server have issues with arithmetic special characters (- + etc.) in database names. For example, if the default instance of the database is named "TMG-Firewall", a query tries to subtract "Firewall" from "TMG", which is an invalid query.

  
You can verify this as follows:

<div class="vector-body" id="bkmrk-sql-profiler-%C3%B6ffnen-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Open SQL Profiler
2. Search the log for the service account name used to access SQL (e.g. TMGUser)
3. Find out which queries are being attempted against the database with that user.
4. Copy the query and run it manually in SQL Manager against the database.
5. If an error message occurs, you can now check what the cause is.

</div></div></div>## <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-logging-anzeige-von--1">Logging display of older entries</span>

After Update Rollup 1 for TMG SP1, all old entries are not displayed in the log query. However, real-time logging works without any issues.  
Solution:  
Change the language for NT AUTHORITY\\NetworkService to Swedish.  
Procedure:

<div class="vector-body" id="bkmrk-anmelden-am-tmg-als-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Log on to the TMG as local administrator
- Install Microsoft SQL Server 2008 Management Studio Express
- Connect to the corresponding database as follows:

</div></div></div>  
Server type: Database Engine  
Server name: Server-Name\\msfw  
Authentication: Windows Authentication

<div class="vector-body" id="bkmrk-punkt-security-erwei"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Expand Security
- Expand Logins
- Right-click NT AUTHORITY\\NetworkService and select Properties
- Under General - change default language to Swedish
- Restart SQL services

</div></div></div>  
  
Source:

```
<a class="external free" href="http://social.technet.microsoft.com/Forums/de-DE/forefrontde/thread/03c296d5-9657-4e64-b8c6-c93b3220233f" rel="nofollow">http://social.technet.microsoft.com/Forums/de-DE/forefrontde/thread/03c296d5-9657-4e64-b8c6-c93b3220233f</a>
```
