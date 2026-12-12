---
title: WSUS
description: 
published: true
date: 2023-12-31T13:35:50.407Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:35:47.194Z
---

# WSUS

# <span class="mw-headline" id="bkmrk-wsus-daten-verschieb-1">Move WSUS Data</span>

With the command “wsusutil.exe movecontent”, you can move the data on WSUS 3.0 and above.  
The tool can be found under “C:\\Programme\\Update Services\\Tools”.  
It is important that the target path is completely created beforehand, otherwise an error message will be returned.

## <span class="mw-headline" id="bkmrk-beispiel%3A-1">Example:</span>

```
“C:\Programme\Update Services\Tools > wsusutil.exe movecontent d:\wsus d:\wsus\log.txt”
```

### <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://edvtraining.wordpress.com/2010/08/25/wsus-content-daten-verschieben/" rel="nofollow">http://edvtraining.wordpress.com/2010/08/25/wsus-content-daten-verschieben/</a>
```

# <span class="mw-headline" id="bkmrk-wsus-mit-sql-server-1">WSUS with SQL Server</span>

If the WSUS setup aborts with the error message  
`System.Data.SqlClient.SqlException (0x80131904): Login failed for user 'NT-AUTORITÄT\ANONYMOUS-ANMELDUNG'`  
the following solution should be attempted.

<div class="vector-body" id="bkmrk-verbinden-auf-die-ko"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Connect to the command console (CMD) of the WSUS server
2. Run command `wsusutil.exe postinstall SQL_INSTANCE_NAME="SQLServer\Instanz" CONTENT_DIR=C:\WSUS`

</div></div></div>## <span class="mw-headline" id="bkmrk-quelle%3A-3">Source:</span>

```
<a class="external free" href="https://social.technet.microsoft.com/wiki/contents/articles/10020.installing-wsus-server-role-on-windows-server-2012-with-microsoft-sql-database.aspx?Sort=MostUseful&PageIndex=1" rel="nofollow">https://social.technet.microsoft.com/wiki/contents/articles/10020.installing-wsus-server-role-on-windows-server-2012-with-microsoft-sql-database.aspx?Sort=MostUseful&PageIndex=1</a>
```

# <span class="mw-headline" id="bkmrk-wsus-datenbank-berei-1">Clean Up WSUS Database</span>

## <span class="mw-headline" id="bkmrk-benutzerdefinierte-i-1">Create Custom Indexes</span>

Only needed once to improve data cleanup speed.  
**SQL Script:**

```
-- Create custom index in tbLocalizedPropertyForRevision
USE [SUSDB]

CREATE NONCLUSTERED INDEX [nclLocalizedPropertyID] ON [dbo].[tbLocalizedPropertyForRevision]
(
     [LocalizedPropertyID] ASC
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]


-- Create custom index in tbRevisionSupersedesUpdate
CREATE NONCLUSTERED INDEX [nclSupercededUpdateID] ON [dbo].[tbRevisionSupersedesUpdate] 
( 
     [SupersededUpdateID] ASC 
)WITH (PAD_INDEX = OFF, STATISTICS_NORECOMPUTE = OFF, SORT_IN_TEMPDB = OFF, DROP_EXISTING = OFF, ONLINE = OFF, ALLOW_ROW_LOCKS = ON, ALLOW_PAGE_LOCKS = ON) ON [PRIMARY]
```

## <span class="mw-headline" id="bkmrk-defragmentieren-der--1">Defragment the Database:</span>

**SQL Script:**

```
 /****************************************************************************** 
This sample T-SQL script performs basic maintenance tasks on SUSDB 
1. Identifies indexes that are fragmented and defragments them. For certain 
   tables, a fill-factor is set in order to improve insert performance. 
   Based on MSDN sample at http://msdn2.microsoft.com/en-us/library/ms188917.aspx 
   and tailored for SUSDB requirements 
2. Updates potentially out-of-date table statistics. 
******************************************************************************/ 
 
USE SUSDB; 
GO 
SET NOCOUNT ON; 
 
-- Rebuild or reorganize indexes based on their fragmentation levels 
DECLARE @work_to_do TABLE ( 
    objectid int 
    , indexid int 
    , pagedensity float 
    , fragmentation float 
    , numrows int 
) 
 
DECLARE @objectid int; 
DECLARE @indexid int; 
DECLARE @schemaname nvarchar(130);  
DECLARE @objectname nvarchar(130);  
DECLARE @indexname nvarchar(130);  
DECLARE @numrows int 
DECLARE @density float; 
DECLARE @fragmentation float; 
DECLARE @command nvarchar(4000);  
DECLARE @fillfactorset bit 
DECLARE @numpages int 
 
-- Select indexes that need to be defragmented based on the following 
-- * Page density is low 
-- * External fragmentation is high in relation to index size 
PRINT 'Estimating fragmentation: Begin. ' + convert(nvarchar, getdate(), 121)  
INSERT @work_to_do 
SELECT 
    f.object_id 
    , index_id 
    , avg_page_space_used_in_percent 
    , avg_fragmentation_in_percent 
    , record_count 
FROM  
    sys.dm_db_index_physical_stats (DB_ID(), NULL, NULL , NULL, 'SAMPLED') AS f 
WHERE 
    (f.avg_page_space_used_in_percent < 85.0 and f.avg_page_space_used_in_percent/100.0 * page_count < page_count - 1) 
    or (f.page_count > 50 and f.avg_fragmentation_in_percent > 15.0) 
    or (f.page_count > 10 and f.avg_fragmentation_in_percent > 80.0) 
 
PRINT 'Number of indexes to rebuild: ' + cast(@@ROWCOUNT as nvarchar(20)) 
 
PRINT 'Estimating fragmentation: End. ' + convert(nvarchar, getdate(), 121) 
 
SELECT @numpages = sum(ps.used_page_count) 
FROM 
    @work_to_do AS fi 
    INNER JOIN sys.indexes AS i ON fi.objectid = i.object_id and fi.indexid = i.index_id 
    INNER JOIN sys.dm_db_partition_stats AS ps on i.object_id = ps.object_id and i.index_id = ps.index_id 
 
-- Declare the cursor for the list of indexes to be processed. 
DECLARE curIndexes CURSOR FOR SELECT * FROM @work_to_do 
 
-- Open the cursor. 
OPEN curIndexes 
 
-- Loop through the indexes 
WHILE (1=1) 
BEGIN 
    FETCH NEXT FROM curIndexes 
    INTO @objectid, @indexid, @density, @fragmentation, @numrows; 
    IF @@FETCH_STATUS < 0 BREAK; 
 
    SELECT  
        @objectname = QUOTENAME(o.name) 
        , @schemaname = QUOTENAME(s.name) 
    FROM  
        sys.objects AS o 
        INNER JOIN sys.schemas as s ON s.schema_id = o.schema_id 
    WHERE  
        o.object_id = @objectid; 
 
    SELECT  
        @indexname = QUOTENAME(name) 
        , @fillfactorset = CASE fill_factor WHEN 0 THEN 0 ELSE 1 END 
    FROM  
        sys.indexes 
    WHERE 
        object_id = @objectid AND index_id = @indexid; 
 
    IF ((@density BETWEEN 75.0 AND 85.0) AND @fillfactorset = 1) OR (@fragmentation < 30.0) 
        SET @command = N'ALTER INDEX ' + @indexname + N' ON ' + @schemaname + N'.' + @objectname + N' REORGANIZE'; 
    ELSE IF @numrows >= 5000 AND @fillfactorset = 0 
        SET @command = N'ALTER INDEX ' + @indexname + N' ON ' + @schemaname + N'.' + @objectname + N' REBUILD WITH (FILLFACTOR = 90)'; 
    ELSE 
        SET @command = N'ALTER INDEX ' + @indexname + N' ON ' + @schemaname + N'.' + @objectname + N' REBUILD'; 
    PRINT convert(nvarchar, getdate(), 121) + N' Executing: ' + @command; 
    EXEC (@command); 
    PRINT convert(nvarchar, getdate(), 121) + N' Done.'; 
END 
 
-- Close and deallocate the cursor. 
CLOSE curIndexes; 
DEALLOCATE curIndexes; 
 
 
 IF EXISTS (SELECT * FROM @work_to_do) 
BEGIN 
    PRINT 'Estimated number of pages in fragmented indexes: ' + cast(@numpages as nvarchar(20)) 
    SELECT @numpages = @numpages - sum(ps.used_page_count) 
    FROM 
        @work_to_do AS fi 
        INNER JOIN sys.indexes AS i ON fi.objectid = i.object_id and fi.indexid = i.index_id 
        INNER JOIN sys.dm_db_partition_stats AS ps on i.object_id = ps.object_id and i.index_id = ps.index_id 
 
    PRINT 'Estimated number of pages freed: ' + cast(@numpages as nvarchar(20)) 
END 
GO 
 
 
--Update all statistics 
PRINT 'Updating all statistics.' + convert(nvarchar, getdate(), 121)  
EXEC sp_updatestats 
PRINT 'Done updating statistics.' + convert(nvarchar, getdate(), 121)  
GO 
```

## <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-veraltete-updates-l%C3%B6-1">Delete Obsolete Updates</span>

Decline obsolete updates:

```
Get-WsusUpdate -Classification All -Status Any -Approval AnyExceptDeclined | Where-Object { $_.Update.GetRelatedUpdates(([Microsoft.UpdateServices.Administration.UpdateRelationship]::UpdatesThatSupersedeThisUpdate)).Count -gt 0} | Deny-WsusUpdate
```

Then clean up the updates:

```
Invoke-WsusServerCleanup -CleanupObsoleteUpdates -CleanupUnneededContentFiles
```

### <span class="mw-headline" id="bkmrk-cleanup-script-1">Cleanup Script</span>

After trying various approaches, I have concluded that the following script is one of the best for cleaning up WSUS.

<div class="vector-body" id="bkmrk-https%3A%2F%2Fgithub.com%2Fd"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- [https://github.com/djdomi/WSUS-Cleanup-Scripts/blob/master/wsus-cleanup-updates-v4.ps1](https://github.com/djdomi/WSUS-Cleanup-Scripts/blob/master/wsus-cleanup-updates-v4.ps1)

</div></div></div>## <span class="mw-headline" id="bkmrk-quelle%3A-5">Source:</span>

```
<a class="external free" href="https://support.microsoft.com/de-de/help/4490644/complete-guide-to-microsoft-wsus-and-configuration-manager-sup-maint" rel="nofollow">https://support.microsoft.com/de-de/help/4490644/complete-guide-to-microsoft-wsus-and-configuration-manager-sup-maint</a>
<a class="external free" href="https://dscottraynsford.wordpress.com/2015/05/13/wsus-declining-all-superceded-updates/" rel="nofollow">https://dscottraynsford.wordpress.com/2015/05/13/wsus-declining-all-superceded-updates/</a>
```

# <span class="mw-headline" id="bkmrk-wsus-auf-ssl-umstell-1">Switch WSUS to SSL</span>

<div class="vector-body" id="bkmrk-webserverzertifikat-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Issue a web server certificate for the WSUS FQDN and store it in the local machine store
2. In IIS, bind port 8531 to the certificate.
3. For each of the following subpages of **WSUS Administration**, enable **Require SSL**. 
    - APIremoting30
    - ClientWebService
    - DSSAuthWebService
    - ServerSyncWebService
    - SimpleAuthWebService
4. Open a CMD console and change to the following path `%ProgramFiles%\Update Services\Tools\`
5. Use the following command to switch to SSL `wsusutil.exe configuressl FQDN-des-Servers`

</div></div></div>## <span class="mw-headline" id="bkmrk-quelle%3A-7">Source:</span>

```
<a class="external free" href="https://www.windowspro.de/wolfgang-sommergut/wsus-fuer-ssl-verbindung-konfigurieren" rel="nofollow">https://www.windowspro.de/wolfgang-sommergut/wsus-fuer-ssl-verbindung-konfigurieren</a>
```

# <span class="mw-headline" id="bkmrk-fehler-1">Errors</span>

## <span class="mw-headline" id="bkmrk-verbindung-zu-wsus-b-1">Connection to WSUS Drops</span>

This can have many causes, but if the following error appears in Event Viewer: **WAS 5002**, the application pool on the web server has crashed.

### <span id="bkmrk--1"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A-1">Solution:</span>

<div class="vector-body" id="bkmrk-iis-manager-%C3%B6ffnen-a"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Open IIS Manager
2. Select Application Pools
3. WSUS Pool &gt; Advanced Settings
4. Enter the following values 
    1. Queue Length: **25000** | <small>Old value: 3000</small>
    2. Private Memory Limit: 0 | <small>Old value: 7843200</small>

</div></div></div>#### <span class="mw-headline" id="bkmrk-quelle%3A-9">Source:</span>

```
<a class="external free" href="https://blog.blackseals.net/2017/07/28/fehler-bei-suche-nach-updates-0x8024401c/" rel="nofollow">https://blog.blackseals.net/2017/07/28/fehler-bei-suche-nach-updates-0x8024401c/</a>
<a class="external free" href="https://jmcblog.de/2017/03/24/loesung-microsoft-windows-was-5002-wsus-webserver-stuerzt-ab/" rel="nofollow">https://jmcblog.de/2017/03/24/loesung-microsoft-windows-was-5002-wsus-webserver-stuerzt-ab/</a>
```

## <span class="mw-headline" id="bkmrk-wsus-kann-nicht-mehr-1">WSUS Can No Longer Synchronize</span>

I observed the following on a WSUS on Server 2016 (the solution found was for an older version, so presumably MS product quality has been poor for years)

<div class="vector-body" id="bkmrk-an-clients-sieht-man"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- No error message is visible on clients, only that updates have not been installed for a month.
- Cannot synchronize on WSUS
- Cannot approve or decline updates on WSUS (error message appears)
- Last synchronization has status "Unknown"
- Database cleanup does not work via the GUI
- Restarting the services or the server does not help

</div></div></div>### <span id="bkmrk--2"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A-3">Solution:</span>

Mind you, I do not have an SSL WSUS and actually didn't think the solution would succeed.

<div class="vector-body" id="bkmrk-powershell-%C3%B6ffnen-in"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Open PowerShell
2. Change to the folder `C:\Programme\Update Services\Tools`
3. Enter commands ```
    .\wsusutil.exe configuressl voller.wsus.fqdn
    Restart-Service wsusservice
    Restart-Service bits
    iisreset
    ```

</div></div></div>#### <span class="mw-headline" id="bkmrk-quelle%3A-11">Source:</span>

```
<a class="external free" href="https://social.technet.microsoft.com/Forums/de-DE/bd5b1b2f-7db6-47fa-89a1-5bdda111c5b4/wsus-server-synchronisiert-nach-windows-update-nicht-mehr?forum=windows_Serverde" rel="nofollow">https://social.technet.microsoft.com/Forums/de-DE/bd5b1b2f-7db6-47fa-89a1-5bdda111c5b4/wsus-server-synchronisiert-nach-windows-update-nicht-mehr?forum=windows_Serverde</a>
<a class="external free" href="https://www.wsus.de/cgi-bin/yabb/YaBB.pl?num=1339526094" rel="nofollow">https://www.wsus.de/cgi-bin/yabb/YaBB.pl?num=1339526094</a>
```

## <span class="mw-headline" id="bkmrk-wsus-kann-datenbank--1">WSUS Cannot Clean Up Database</span>

Since my solution to the synchronization problem helped somewhat, but unfortunately not with cleaning up the database, here is the next solution.  
Cleaning up the database via SQL query.

### <span id="bkmrk--3"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung-1%3A-1">Solution 1:</span>

I tried Solution 2 below first, but problems occurred there as well when deleting the unnecessary updates. After another search, there was the following tip.

<div class="vector-body" id="bkmrk-zur-wsus-sql-datenba"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Connect to the WSUS SQL database
2. Open the database properties (right-click on the top node of the tree)
3. Connections tab
4. Set Remote query timeout from 600 to 0 (unlimited)
5. Save with **OK**

</div></div></div>After this change, I was even able to perform the normal cleanup via PowerShell  
`Get-WsusServer | Invoke-WsusServerCleanup -CleanupObsoleteUpdates -CleanupUnneededContentFiles -CompressUpdates -DeclineExpiredUpdates -DeclineSupersededUpdates`

#### <span class="mw-headline" id="bkmrk-quelle%3A-13">Source:</span>

```
<a class="external free" href="https://social.technet.microsoft.com/Forums/sharepoint/en-US/7b12f8b2-d0e6-4f63-a98a-019356183c29/getting-past-wsus-cleanup-wizard-time-out-removing-unnecessary-updates?forum=winserverwsus" rel="nofollow">https://social.technet.microsoft.com/Forums/sharepoint/en-US/7b12f8b2-d0e6-4f63-a98a-019356183c29/getting-past-wsus-cleanup-wizard-time-out-removing-unnecessary-updates?forum=winserverwsus</a>
```

### <span id="bkmrk--4"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung-2%3A-1">Solution 2:</span>

<div class="vector-body" id="bkmrk-entweder-auf-die-lok"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Either connect to the local WSUS database or, as in my case, to the SQL database of the WSUS
2. Run the following script:

</div></div></div>```
USE SUSDB;
DECLARE @var1 INT 
DECLARE @msg nvarchar(100) 
CREATE TABLE #results (Col1 INT) INSERT INTO #results(Col1) 
EXEC spGetObsoleteUpdatesToCleanup 
DECLARE WC Cursor FOR SELECT Col1 FROM #results 
OPEN WC 
FETCH NEXT FROM WC INTO @var1 WHILE (@@FETCH_STATUS > -1) 
BEGIN SET @msg = 'Deleting ' + CONVERT(varchar(10), @var1) RAISERROR(@msg,0,1) WITH NOWAIT 
EXEC spDeleteUpdate @localUpdateID=@var1 
FETCH NEXT FROM WC INTO @var1 
END 
CLOSE WC 
DEALLOCATE WC 
DROP TABLE #results
```

#### <span class="mw-headline" id="bkmrk-quelle%3A-15">Source:</span>

```
<a class="external free" href="https://www.administrator.de/wissen/wsus-assistent-serverbereinigung-bricht-l%C3%B6schen-nicht-ben%C3%B6tigter-updates-serverknoten-zur%C3%BCcksetzen-330038.html" rel="nofollow">https://www.administrator.de/wissen/wsus-assistent-serverbereinigung-bricht-l%C3%B6schen-nicht-ben%C3%B6tigter-updates-serverknoten-zur%C3%BCcksetzen-330038.html</a>
```