---
title: DPM
description: 
published: true
date: 2023-12-31T13:32:33.206Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:32:28.582Z
---

# DPM

# <span class="mw-headline" id="bkmrk-dpm-allgemein-1">DPM General</span>

## <span class="mw-headline" id="bkmrk-festplatten-migriere-1">Migrate Hard Disks</span>

<div class="vector-body" id="bkmrk-%24disk-%3D-get-dpmdisk-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. $disk = Get-DPMDisk -DPMServerName RKW2K3-DPM
2. ./MigrateDatasourceDataFromDPM.ps1 -DPMServerName &lt;DPM Server Name&gt; -Source $disk\[n\] -Destination $disk\[n\]

</div></div></div>### <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://blogs.technet.com/b/askcore/archive/2009/06/22/how-to-use-the-migratedatasourcedatafromdpm-ps1-dpm-powershell-script-to-move-data.aspx" rel="nofollow">http://blogs.technet.com/b/askcore/archive/2009/06/22/how-to-use-the-migratedatasourcedatafromdpm-ps1-dpm-powershell-script-to-move-data.aspx</a>
```

## <span class="mw-headline" id="bkmrk-versionsnummern-1">Version Numbers</span>

[TechNet Link](http://social.technet.microsoft.com/wiki/contents/articles/4058.list-of-build-numbers-for-system-center-data-protection-manager-dpm.aspx%7C)

## <span class="mw-headline" id="bkmrk-fehler-1">Errors</span>

### <span class="mw-headline" id="bkmrk-ein-anderer-dpm-serv-1">Another DPM server is the owner</span>

#### <span class="mw-headline" id="bkmrk-angezeigte-fehler%3A-1">Displayed Errors:</span>

```
Der Sicherungs- bzw. Wiederherstellungsauftrag für die Datenquelle konnte nicht ausgeführt werden, weil ein anderer DPM-Server der Besitzer ist.
Datenquelle: Servername\MSDPMINSTANCE\ReportServer$MSDPMINSTANCE
DPM-Besitzerserver:  (ID 3184 Details: Die Datei oder das Verzeichnis ist beschädigt und nicht lesbar (0x80070570))
```

#### <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A-1">Solution:</span>

Under the path  
`<Installationsplatte>:\Programme\Microsoft Data Protection Manager\dpm\activeowner`  
or for Azure Backup under  
`<Installationsplatte>:\Programme\Microsoft Azure Backup\DPM\DPM\ActiveOwner`  
Rename all 0KB files to e.g. XXXX.old  
Backup can be started again.  
For further troubleshooting, check the source link

#### <span class="mw-headline" id="bkmrk-quelle%3A-3">Source:</span>

```
<a class="external free" href="http://support.risualblogs.com/blog/2015/04/13/dpm-2012-r2-replica-inconsistent-data-source-owned-by-a-different-dpm-server/" rel="nofollow">http://support.risualblogs.com/blog/2015/04/13/dpm-2012-r2-replica-inconsistent-data-source-owned-by-a-different-dpm-server/</a>
```

# <span class="mw-headline" id="bkmrk-dpm-upgrade-1">DPM Upgrade</span>

## <span class="mw-headline" id="bkmrk-dpm-2012-r2-zu-dpm-2-1">DPM 2012 R2 to DPM 2016</span>

<div class="vector-body" id="bkmrk-durchpatchen-zu-dpm-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Patch up to DPM version 2012 R2 **Update Rollup 10**
2. If using SQL 2008 R2, also patch it to the latest version
3. Extract installer and then run it  
    [![SCDPM2016-01.png](https://wiki.eidolf.de/images/thumb/e/e2/SCDPM2016-01.png/700px-SCDPM2016-01.png)](https://wiki.eidolf.de/index.php/Datei:SCDPM2016-01.png)
4. Confirm license agreement  
    [![SCDPM2016-02.png](https://wiki.eidolf.de/images/0/03/SCDPM2016-02.png)](https://wiki.eidolf.de/index.php/Datei:SCDPM2016-02.png)
5. Confirm warning  
    [![SCDPM2016-03.png](https://wiki.eidolf.de/images/thumb/5/5b/SCDPM2016-03.png/700px-SCDPM2016-03.png)](https://wiki.eidolf.de/index.php/Datei:SCDPM2016-03.png)
6. Check local SQL instance and then start installation  
    [![SCDPM2016-04.png](https://wiki.eidolf.de/images/thumb/b/b5/SCDPM2016-04.png/700px-SCDPM2016-04.png)](https://wiki.eidolf.de/index.php/Datei:SCDPM2016-04.png)
7. After installing some base components, the following notices appear  
    [![Install-DPM2016-03.png](https://wiki.eidolf.de/images/thumb/f/f3/Install-DPM2016-03.png/700px-Install-DPM2016-03.png)](https://wiki.eidolf.de/index.php/Datei:Install-DPM2016-03.png)
8. Reboot and run setup again
9. Open Windows Update and install DPM 2016 Update Rollup 1
10. Once the update has been performed, the agents must be brought up to date.
11. Additional info: An unsupported solution is to then perform an in-place upgrade of the server from 2012-R2 to 2016. It worked for me and after some effort I was even able to use the new storage type. (However, this solution is not recommended for a production environment)

</div></div></div>## <span class="mw-headline" id="bkmrk-dpm-2012-zu-dpm-2012-1">DPM 2012 to DPM 2012 R2</span>

### <span class="mw-headline" id="bkmrk-fehler-bei-sql-updat-1">Error during SQL update</span>

If during the internal SQL update of the DPM Install Wizard an error appears stating that no proper SQL Server is installed and furthermore a WMI error occurs when opening **SQL Server Configuration Manager**, it can be solved as follows.

<div class="vector-body" id="bkmrk-administrative-conso"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Open administrative console
2. mofcomp.exe “C:\\Program Files (x86)\\Microsoft SQL Server\\100\\Shared\\sqlmgmproviderxpsp2up.mof”
3. Check whether the instance is listening on TCP/IP and is enabled

</div></div></div>#### <span class="mw-headline" id="bkmrk-quelle%3A-5">Source:</span>

```
<a class="external free" href="http://edsitonline.com/2013/11/05/upgrade-dpm-2012-sp1-to-dpm-2012-r2/comment-page-1/#comment-240" rel="nofollow">http://edsitonline.com/2013/11/05/upgrade-dpm-2012-sp1-to-dpm-2012-r2/comment-page-1/#comment-240</a>
```

## <span class="mw-headline" id="bkmrk-dpm-2010-beta-auf-dp-1">DPM 2010 Beta to DPM 2010 RC</span>

### <span class="mw-headline" id="bkmrk-probleme-1">Issues</span>

<div class="vector-body" id="bkmrk-wenn-am-dpm-server-2"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- If an evaluation version was installed on the DPM Server 2010 and the RC version was installed afterward, SQL Server may no longer open with the error message "The evaluation has expired..."

</div></div></div>Both instances can be found in SQL Configuration Manager, and even after disabling the old instance, error messages continue to appear in Event Viewer.

<div class="vector-body" id="bkmrk-in-der-dienste-verwa"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- In Services management, you still cannot start or stop the SQL and SQL Reporting services.

</div></div></div>[![DPMBeta-RC 01.png](https://wiki.eidolf.de/images/8/87/DPMBeta-RC_01.png)](https://wiki.eidolf.de/index.php/Datei:DPMBeta-RC_01.png)

<div class="vector-body" id="bkmrk-die-%C3%9Cberpr%C3%BCfung-ergi"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Inspection shows that the EVAL version from the previous BETA version of DPM 2010 is still active as a second instance.
- This must now be removed via "Uninstall a program" in Control Panel. This invokes the SQL Install Wizard where you simply delete the instance using "Remove".

</div></div></div>Select "Remove" [![DPMBeta-RC 02.png](https://wiki.eidolf.de/images/d/dc/DPMBeta-RC_02.png)](https://wiki.eidolf.de/index.php/Datei:DPMBeta-RC_02.png)

<div class="vector-body" id="bkmrk-die-veraltete%2Fabgela"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Select the outdated/expired instance

</div></div></div>[![DPMBeta-RC 03.png](https://wiki.eidolf.de/images/6/64/DPMBeta-RC_03.png)](https://wiki.eidolf.de/index.php/Datei:DPMBeta-RC_03.png)  
And then simply click through the wizard

# <span class="mw-headline" id="bkmrk-dpm-installation-1">DPM Installation</span>

## <span class="mw-headline" id="bkmrk-dpm-2016-1">DPM 2016</span>

### <span class="mw-headline" id="bkmrk-voraussetzungen-1">Prerequisites</span>

#### <span class="mw-headline" id="bkmrk-sql-server-1">SQL Server</span>

<div class="vector-body" id="bkmrk-dotnet-3.5-installie"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. [Install DotNet 3.5](https://wiki.eidolf.de/index.php/Shell#DotNet_3.5_installieren "Shell")
2. Start SQL 2014 EN Standard Installer (I use English to be safe so fewer errors occur)  
    [![Install-DPM2016-SQL2014-01.png](https://wiki.eidolf.de/images/thumb/0/08/Install-DPM2016-SQL2014-01.png/700px-Install-DPM2016-SQL2014-01.png)](https://wiki.eidolf.de/index.php/Datei:Install-DPM2016-SQL2014-01.png)
3. Confirm product key and license agreement
4. Checking Microsoft Update is optional
5. Check prerequisites (Windows Firewall warning only states that it is enabled and that you should open all ports properly)  
    [![Install-DPM2016-SQL2014-02.png](https://wiki.eidolf.de/images/thumb/a/a4/Install-DPM2016-SQL2014-02.png/700px-Install-DPM2016-SQL2014-02.png)](https://wiki.eidolf.de/index.php/Datei:Install-DPM2016-SQL2014-02.png)
6. Select feature-based installation since not all roles are needed  
    [![Install-DPM2016-SQL2014-03.png](https://wiki.eidolf.de/images/thumb/c/c0/Install-DPM2016-SQL2014-03.png/700px-Install-DPM2016-SQL2014-03.png)](https://wiki.eidolf.de/index.php/Datei:Install-DPM2016-SQL2014-03.png)
7. Select the following features  
    [![Install-DPM2016-SQL2014-04.png](https://wiki.eidolf.de/images/thumb/d/da/Install-DPM2016-SQL2014-04.png/700px-Install-DPM2016-SQL2014-04.png)](https://wiki.eidolf.de/index.php/Datei:Install-DPM2016-SQL2014-04.png)  
    [![Install-DPM2016-SQL2014-05.png](https://wiki.eidolf.de/images/thumb/6/61/Install-DPM2016-SQL2014-05.png/300px-Install-DPM2016-SQL2014-05.png)](https://wiki.eidolf.de/index.php/Datei:Install-DPM2016-SQL2014-05.png)
8. Select Named Instance and name it  
    [![Install-DPM2016-SQL2014-06.png](https://wiki.eidolf.de/images/thumb/b/be/Install-DPM2016-SQL2014-06.png/700px-Install-DPM2016-SQL2014-06.png)](https://wiki.eidolf.de/index.php/Datei:Install-DPM2016-SQL2014-06.png)
9. Specify one [Managed Service Account](https://wiki.eidolf.de/index.php/Managed_Service_Accounts "Managed Service Accounts") per service. The SQL installation console may need to be restarted.  
    [![Install-DPM2016-SQL2014-07.png](https://wiki.eidolf.de/images/thumb/0/0d/Install-DPM2016-SQL2014-07.png/700px-Install-DPM2016-SQL2014-07.png)](https://wiki.eidolf.de/index.php/Datei:Install-DPM2016-SQL2014-07.png)
10. On the same page, under the "Collation" tab, change the character set to  
    [![Install-DPM2016-SQL2014-08.png](https://wiki.eidolf.de/images/thumb/8/84/Install-DPM2016-SQL2014-08.png/700px-Install-DPM2016-SQL2014-08.png)](https://wiki.eidolf.de/index.php/Datei:Install-DPM2016-SQL2014-08.png)
11. I use Windows Authentication and add admin users  
    [![Install-DPM2016-SQL2014-09.png](https://wiki.eidolf.de/images/thumb/f/f2/Install-DPM2016-SQL2014-09.png/700px-Install-DPM2016-SQL2014-09.png)](https://wiki.eidolf.de/index.php/Datei:Install-DPM2016-SQL2014-09.png)
12. Reporting service should be configured right away  
    [![Install-DPM2016-SQL2014-10.png](https://wiki.eidolf.de/images/thumb/5/59/Install-DPM2016-SQL2014-10.png/700px-Install-DPM2016-SQL2014-10.png)](https://wiki.eidolf.de/index.php/Datei:Install-DPM2016-SQL2014-10.png)
13. Confirm summary

</div></div></div>### <span class="mw-headline" id="bkmrk-hauptinstallation-1">Main Installation</span>

As can be seen under step 5 below, HyperV PowerShell is required by the installer; this can also be done beforehand.  
`Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-Management-PowerShell`  
During my installation, I performed the reboot after the prompt. All other [prerequisites](https://technet.microsoft.com/en-us/system-center-docs/dpm/get-started/get-dpm-installed#BKMK_Prereq) are handled by the installer without any issues.

<div class="vector-body" id="bkmrk-installer-entpacken-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Extract installer and then run it  
    [![SCDPM2016-01.png](https://wiki.eidolf.de/images/thumb/e/e2/SCDPM2016-01.png/700px-SCDPM2016-01.png)](https://wiki.eidolf.de/index.php/Datei:SCDPM2016-01.png)
2. Confirm license agreement  
    [![SCDPM2016-02.png](https://wiki.eidolf.de/images/0/03/SCDPM2016-02.png)](https://wiki.eidolf.de/index.php/Datei:SCDPM2016-02.png)
3. Skip welcome screen  
    [![Install-DPM2016-01.png](https://wiki.eidolf.de/images/thumb/e/e5/Install-DPM2016-01.png/700px-Install-DPM2016-01.png)](https://wiki.eidolf.de/index.php/Datei:Install-DPM2016-01.png)
4. Enter SQL instance and click **Check and Install**  
    [![Install-DPM2016-02.png](https://wiki.eidolf.de/images/thumb/d/d6/Install-DPM2016-02.png/700px-Install-DPM2016-02.png)](https://wiki.eidolf.de/index.php/Datei:Install-DPM2016-02.png)
5. After installing some base components, the following notices appear  
    [![Install-DPM2016-03.png](https://wiki.eidolf.de/images/thumb/f/f3/Install-DPM2016-03.png/700px-Install-DPM2016-03.png)](https://wiki.eidolf.de/index.php/Datei:Install-DPM2016-03.png)
6. Rebooted and started a second pass
7. Enter required data and key  
    [![Install-DPM2016-04.png](https://wiki.eidolf.de/images/thumb/8/8f/Install-DPM2016-04.png/700px-Install-DPM2016-04.png)](https://wiki.eidolf.de/index.php/Datei:Install-DPM2016-04.png)
8. Select installation path  
    [![Install-DPM2016-05.png](https://wiki.eidolf.de/images/thumb/3/3b/Install-DPM2016-05.png/700px-Install-DPM2016-05.png)](https://wiki.eidolf.de/index.php/Datei:Install-DPM2016-05.png)
9. Select Microsoft Update setting
10. Confirm summary and click **Install**
11. Completion screen  
    [![Install-DPM2016-06.png](https://wiki.eidolf.de/images/thumb/1/1e/Install-DPM2016-06.png/700px-Install-DPM2016-06.png)](https://wiki.eidolf.de/index.php/Datei:Install-DPM2016-06.png)
12. Immediately after installation, run Windows Update again to get Update Rollup 1 for SCDPM.

</div></div></div>## <span class="mw-headline" id="bkmrk-dpm-2012-1">DPM 2012</span>

### <span class="mw-headline" id="bkmrk-voraussetzungen-3">Prerequisites</span>

<div class="vector-body" id="bkmrk-dom%C3%A4ne-beigetreten-i"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Domain joined
2. Installation DotNetFramework 3.5 
    - On Server 2012 as follows:
    
    
    1. Insert Server 2012 DVD
    2. Open PowerShell and enter the following command
    3. Install-WindowsFeature -name Net-Framework-Core -source D:\\sources\\sxs\\
3. Installation SIS Filter 
    - Run command C:\\&gt; dism /online /enable-feature:SIS-Limited

</div></div></div>### <span class="mw-headline" id="bkmrk-installation-1">Installation</span>

<div class="vector-body" id="bkmrk-dpm-setup-ausf%C3%BChren-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Run DPM setup
2. Select and install local SQL (an existing instance on a SQL Server can also be selected here) 
    - DPM 2012 R2 requires a proper SQL instance with the following settings
    
    
    1. Features: 
        1. Database Engine Services
        2. Full-Text and Semantic Extractions for Search
        3. Reporting Services - Native
        4. Management Tools
    2. Settings: 
        1. For simplicity, a default instance
        2. Set **SQL Server Agent** to **Automatic**
        3. Specify a domain service user for the following services: **Agent**, **Engine**, and **Reporting**.
        4. Set collation to **SQL\_Latin1\_General\_CP1\_CI\_AS**
        5. Specify admin management group for SQL administration
3. Finish

</div></div></div># <span class="mw-headline" id="bkmrk-dpm-einstellungen-1">DPM Settings</span>

## <span class="mw-headline" id="bkmrk-dpm-agent-1">DPM Agent</span>

<div class="vector-body" id="bkmrk-falls-ehemals-gesich"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- If previously backed-up clients still have the agent installed and you have rebuilt the DPM server from scratch, the client agent must be uninstalled in order to install the new version.

</div></div></div>### <span class="mw-headline" id="bkmrk-manuelle-installatio-1">Manual Installation of the Agent</span>

<div class="vector-body" id="bkmrk-on-the-computer-on-w"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. On the computer on which you want to install the protection agent, we recommend that you map a network drive to the DPM server. For example, from the command prompt, type ```
    net use Z: \\DPM1\c$.
    ```
2. On the protected computer, from the command prompt, change the directory (CD) to z:\\Program Files\\Microsoft DPM\\DPM\\Agents\\RA\\2.0.8861.0\\i386 (if you have a 64-bit computer, replace \\i386 with AM64), and then type DpmAgentInstaller.exe &lt;DPM server name&gt;. ```
    For example: DPMAgentInstaller.exe DPM1.Fully.qualified.domain
    ```
    
    OR  
    On a 64-bit computer, type DPMAgentInstaller\_amd64.exe &lt;DPM server name&gt;.  
    Note If you use the DPM server name in the command line, DPM installs the protection agent and configures the security permissions for the DPM server.  
      
    You can perform a non-interactive installation by specifying a /q parameter after the DpmAgentInstaller.exe command.  
    For example, type
    
    ```
    DpmAgentInstaller.exe /q <DPM server name>.
    ```
3. Restart the protected server.  
    Note The following step is not required if you specified the DPM server in Step 1.
4. To complete the protection agent configuration for the appropriate DPM server and firewall settings, from the command prompt, type &lt;drive letter&gt;:\\Program Files\\Microsoft Data Protection Manager\\DPM\\bin\\SetDpmServer.exe – dpmServerName &lt;DPM server name&gt;.  
    For example: ```
    SetDpmServer.exe –dpmServerName DPM01
    ```
    
    Where DPM01 is the actual DPM server name.
5. On the DPM server, from the DPM Management Shell prompt, type Attach-ProductionServer.ps1 &lt;DPM server name&gt; &lt;production server name&gt; &lt;user name&gt; &lt;password&gt; &lt;domain&gt;.  
    The password parameter is not required and we recommend that you do not provide it. DPM will prompt you for a password, which will not appear on the screen. However, you can provide the password if you want to use the script to install a protection agent on a large number of servers.

</div></div></div>  
Source:

```
<a class="external free" href="http://technet.microsoft.com/en-us/library/bb870935.aspx" rel="nofollow">http://technet.microsoft.com/en-us/library/bb870935.aspx</a>
```

#### <span class="mw-headline" id="bkmrk-manuelle-installatio-3">Manual Installation of the Agent on a Workgroup Computer</span>

<div class="vector-body" id="bkmrk-hinweis%3Af%C3%BCr-jeden-ar"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- **Note**: A separate user is required for each workgroup computer, which is created from the client side and then registered on the DPM server.

</div></div></div>  
The installation is the same up to step 4; in step 4 the command is changed to the following.

```
SetDpmServer.exe –dpmServerName DPM01 -isNonDomainServer -UserName dpmagent
```

This creates a local user with the assigned password, which is required for the agent.

Afterward, you can add the server on the DPM server with the newly created user either via the GUI or using the following command in the DPM Shell

```
Attach-NonDomainServer.ps1 <DPM server name> <production server name> <user name> <password>
```

## <span class="mw-headline" id="bkmrk-dpm-bare-metal-recov-1">DPM Bare Metal Recovery</span>

### <span class="mw-headline" id="bkmrk-test-welche-laufwerk-1">Test Which Drives Are Backed Up</span>

Since DPM itself does not indicate which system-relevant drives are included in the Bare Metal backup, you must check this via the local wbadmin.  
So connect directly to the target computer, open a CMD, and enter the following command

```
wbadmin start backup -backuptarget:\\Backupserver\backupfolder -allcritical
```

Run this command, but do not confirm with Yes at the end; it displays all drives to be backed up under allcritical (Bare Metal)

### <span class="mw-headline" id="bkmrk-probleme-daten-zu-si-1">Problems Backing Up Data</span>

Unfortunately, this can have several causes, but if everything looks right in DPM and the following points apply on the target server side

<div class="vector-body" id="bkmrk-windows-server-backu"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Windows Server Backup is installed
- Server 2012 / 2012 R2
- Patch level is up to date

</div></div></div>then it can really only be an incorrect storage assignment for the Shadow Copy service.

<div class="vector-body" id="bkmrk-die-sicherung-unter-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. The backup under WSB aborts immediately <dl><dd>This is most likely due to the Recovery drive</dd><dd>Solution: Change the drive used for storing Shadow Copy data for the Recovery drive to C: and increase it to 1024MB</dd></dl>
2. The backup aborts within the first 95MB <dl><dd>Here a change must be made on the C: drive itself</dd><dd>Solution: In the Shadow Copy service, set drive C to e.g. 10GB under Maximum Size <dl><dd>Furthermore, you may need to recreate the DPM protection group and increase storage usage here.</dd></dl></dd></dl>

</div></div></div>#### <span class="mw-headline" id="bkmrk-quelle-1">Source</span>

```
<a class="external free" href="https://social.technet.microsoft.com/Forums/windows/en-US/7373a7b8-01c8-4e2b-aaaa-513b7dad56f4/windows-server-2012-r2-vm-back-up-fails-with-insufficient-storage-available-to-create-either-the?forum=windowsbackup" rel="nofollow">https://social.technet.microsoft.com/Forums/windows/en-US/7373a7b8-01c8-4e2b-aaaa-513b7dad56f4/windows-server-2012-r2-vm-back-up-fails-with-insufficient-storage-available-to-create-either-the?forum=windowsbackup</a>
```

## <span id="bkmrk--2"></span><span class="mw-headline" id="bkmrk-firewalleinstellunge-1">Firewall Settings for DPM</span>

<div class="vector-body" id="bkmrk-protocol-ports-detai"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output"><table cellspacing="5" width="100%"><tbody><tr><td width="20%">**Protocol**</td><td width="20%">**Ports**</td><td width="60%">**Details**</td></tr><tr><td width="20%">DCOM</td><td width="20%">135/TCP  
Dynamic</td><td width="60%">The DPM control protocol uses DCOM. DPM issues commands to the file agent by invoking DCOM calls on the agent. The file agent responds by invoking DCOM calls on the DPM server.  
TCP port 135 is the DCE endpoint resolution point used by DCOM  
By default, DCOM assigns ports dynamically from the TCP port range of 1024 through 65535. You can, however, configure this range by using Component Services. For more information, see Using Distributed COM with Firewalls ([http://go.microsoft.com/fwlink/?LinkId=46088](http://go.microsoft.com/fwlink/?LinkId=46088)).</td></tr><tr><td>TCP</td><td>3148/TCP  
3149/TCP</td><td>The DPM data channel is based on TCP. Both DPM and the file server initiate connections to enable DPM operations such as synchronization and recovery. DPM communicates with the agent coordinator on port 3148 and with the file agent on port 3149.</td></tr><tr><td>DNS</td><td>53/UDP</td><td>Used between DPM and the domain controller, and between the file server and the domain controller, for host name resolution.</td></tr><tr><td>Kerberos</td><td>88/UDP  
88/TCP</td><td>Used between DPM and the domain controller, and between the file server and the domain controller, for authentication of the connection endpoint.</td></tr><tr><td>LDAP</td><td>389/TCP  
389/UDP</td><td>Used between DPM and the domain controller for Active Directory queries.</td></tr><tr><td>NetBIOS</td><td>137/UDP  
138/UDP  
139/TCP</td><td>Used between DPM and the file server, between DPM and the domain controller, and between the file server and the domain controller, for miscellaneous operations.</td></tr></tbody></table>

</div></div></div>  
Source:

```
<a class="external free" href="http://technet.microsoft.com/en-us/library/cc161275.aspx" rel="nofollow">http://technet.microsoft.com/en-us/library/cc161275.aspx</a>
```

## <span class="mw-headline" id="bkmrk-speicher-verwalten-1">Manage Storage</span>

### <span class="mw-headline" id="bkmrk-dpm-2016-speicher-1">DPM 2016 Storage</span>

#### <span class="mw-headline" id="bkmrk-quelle%3A-9">Source:</span>

```
<a class="external free" href="https://technet.microsoft.com/en-us/system-center-docs/dpm/get-started/add-storage" rel="nofollow">https://technet.microsoft.com/en-us/system-center-docs/dpm/get-started/add-storage</a>
```

## <span class="mw-headline" id="bkmrk-bandlaufwerke-1">Tape Drives</span>

[Unlock Tapes](https://wiki.eidolf.de/index.php/B%C3%A4nder_freischalten "Unlock Tapes")  
[Tape Formatting Issues](https://wiki.eidolf.de/index.php/Band_Formatierungs_Probleme "Tape Formatting Issues")
