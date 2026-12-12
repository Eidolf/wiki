---
title: sql-protokoll-logging
description: 
published: true
date: 2023-12-31T14:35:16.253Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:35:12.989Z
---

# SQL Log Logging

# <span class="mw-headline" id="bkmrk-einrichtung">Setup</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=SQL_Protokoll_Logging&action=edit&section=1 "Edit section: Setup")<span class="mw-editsection-bracket">\]</span></span>

To store a TMG log directly on a SQL Server, several permissions must be set correctly. A server certificate is also required for encrypted transmission.

Setup guide:

```
<a class="external free" href="http://www.it-training-grote.de/download/TMG-SQL-Logging.pdf" rel="nofollow">http://www.it-training-grote.de/download/TMG-SQL-Logging.pdf</a>
```

## <span class="mw-headline" id="bkmrk-quelle%3A">Source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=SQL_Protokoll_Logging&action=edit&section=2 "Edit section: Source:")<span class="mw-editsection-bracket">\]</span></span>

```
TMG: <a class="external free" href="http://technet.microsoft.com/en-us/library/bb838859.aspx" rel="nofollow">http://technet.microsoft.com/en-us/library/bb838859.aspx</a>
SQL: <a class="external free" href="http://technet.microsoft.com/en-us/library/bb794867.aspx" rel="nofollow">http://technet.microsoft.com/en-us/library/bb794867.aspx</a>
```

# <span class="mw-headline" id="bkmrk-fehler">Errors</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=SQL_Protokoll_Logging&action=edit&section=3 "Edit section: Errors")<span class="mw-editsection-bracket">\]</span></span>

## <span class="mw-headline" id="bkmrk-sp1-probleme">SP1 issues</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=SQL_Protokoll_Logging&action=edit&section=4 "Edit section: SP1 issues")<span class="mw-editsection-bracket">\]</span></span>

```
see <a href="https://wiki.eidolf.de/index.php/TMG_Service_Pack_1#SQL_Logging" title="TMG Service Pack 1">TMG SP1 SQL Logging Problem</a>
```

## <span class="mw-headline" id="bkmrk-sql-logging-bricht-w-1">SQL logging aborts due to expired certificate</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=SQL_Protokoll_Logging&action=edit&section=5 "Edit section: SQL logging aborts due to expired certificate")<span class="mw-editsection-bracket">\]</span></span>

Error message:

<div class="vector-body" id="bkmrk-test-connection-fail"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Test Connection failed because of an error in initializing provider DBNETLIB Connection open SecDoClient Handshake SSL Security error

</div></div></div>Troubleshooting:

<div class="vector-body" id="bkmrk-erneuern-des-sql-zer"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Renew the SQL certificate on the SQL Server under &gt; SQL Server Configuration Manager &gt; SQL Server XXX Network Configuration &gt; Right-click "Protocols for 'MSSQLSERVER'" &gt; Certificate

</div></div></div>### <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=SQL_Protokoll_Logging&action=edit&section=6 "Edit section: Source:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="http://technet.microsoft.com/en-us/library/ms189067.aspx" rel="nofollow">http://technet.microsoft.com/en-us/library/ms189067.aspx</a>
```
