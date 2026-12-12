---
title: sql-2008-r2-systemdatenbanken-verschieben
description: 
published: true
date: 2023-12-31T13:34:13.162Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:34:09.052Z
---

# Moving SQL 2008 R2 System Databases

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-model%2C-msdb%2C-tempdb--1">model, msdb, tempdb Databases</span>

This guide is intended for the system databases ( ***model, msdb, tempdb*** ), **not** for the ***master*** and ***Reporting*** databases.

<div class="vector-body" id="bkmrk-ermitteln-sie-die-lo"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. Determine the logical file names of the tempdb database and their current location on disk. ```
    SELECT name, physical_name AS CurrentLocation
    FROM sys.master_files
    WHERE database_id = DB_ID(N'tempdb');
    GO
    ```
2. Change the location of each file by using ALTER DATABASE. ```
    USE master;
    GO
    ALTER DATABASE tempdb 
    MODIFY FILE (NAME = tempdev, FILENAME = 'E:\SQLData\tempdb.mdf');
    GO
    ALTER DATABASE tempdb 
    MODIFY FILE (NAME = templog, FILENAME = 'F:\SQLLog\templog.ldf');
    GO
    ```
3. Stop the instance of SQL Server
4. Move the databases to the new file path (tempdb does not need to be moved, because it is recreated when the SQL service starts)
5. Start the SQL Server instance
6. Verify the file change. ```
    SELECT name, physical_name AS CurrentLocation, state_desc
    FROM sys.master_files
    WHERE database_id = DB_ID(N'tempdb');
    ```
7. Delete the tempdb.mdf and templog.ldf files from the original location.

</div></div></div># <span class="mw-headline" id="bkmrk-master-datenbank-1">master Database</span>

<div class="vector-body" id="bkmrk-zeigen-sie-im-men%C3%BC-s"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. On the Start menu, point to All Programs, point to Microsoft SQL Server 2005, point to Configuration Tools, and then click SQL Server Configuration Manager.
2. In the SQL Server Services node, right-click the instance of SQL Server (for example, SQL Server (MSSQLSERVER)) and select Properties.
3. In the SQL Server (instance\_name) Properties dialog box, click the Advanced tab.
4. Edit the Startup Parameters values to point to the planned location for the master database data and log files, and click OK. Moving the error log file is optional. The parameter value for the data file must match the -d parameter, and the log file value must match the -l parameter. The following example shows the parameter values for the default location of the master data and log files. ```
    -dC:\Program Files\Microsoft SQL Server\MSSQL10_50.MSSQLSERVER\MSSQL\DATA\
    master.mdf;-eC:\Program Files\Microsoft SQL Server\MSSQL10_50.MSSQLSERVER\MSSQL\
    LOG\ERRORLOG;-lC:\Program Files\Microsoft SQL Server\MSSQL10_50.MSSQLSERVER\MSSQL\
    DATA\mastlog.ldf
    ```
    
    If the planned location for moving the master and log files is E:\\SQLData, the parameter values are changed as follows:
    
    ```
    -dE:\SQLData\master.mdf;-eC:\Program Files\Microsoft SQL Server\MSSQL10_50.MSSQLSERVER\MSSQL\LOG\ERRORLOG;-lE:\SQLData\mastlog.ldf
    ```
5. Stop the instance of SQL Server by right-clicking the instance name and choosing Stop.
6. Move the master.mdf and mastlog.ldf files to the new location.
7. Restart the instance of SQL Server.
8. Verify the file change for the master database by running the following query. ```
    SELECT name, physical_name AS CurrentLocation, state_desc
    FROM sys.master_files
    WHERE database_id = DB_ID('master');
    GO
    ```

</div></div></div># <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

[http://msdn.microsoft.com/de-de/library/ms345408.aspx](http://msdn.microsoft.com/de-de/library/ms345408.aspx)