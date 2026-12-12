---
title: dpm-installation
description: 
published: true
date: 2023-12-31T14:32:14.226Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:32:09.501Z
---

# DPM Installation

# <span class="mw-headline" id="bkmrk-dpm-2012">DPM 2012</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Installation&action=edit&section=1 "Edit section: DPM 2012")<span class="mw-editsection-bracket">\]</span></span>

## <span class="mw-headline" id="bkmrk-voraussetzungen">Prerequisites</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Installation&action=edit&section=2 "Edit section: Prerequisites")<span class="mw-editsection-bracket">\]</span></span>

<div class="vector-body" id="bkmrk-dom%C3%A4ne-beigetreten-i"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Joined to the domain
2. Installation of DotNetFramework 3.5 
    - On Server 2012 as follows:
    
    
    1. Server 2012 DVD inserted
    2. Open PowerShell and enter the following command
    3. Install-WindowsFeature -name Net-Framework-Core -source D:\\sources\\sxs\\
3. Installation of SIS Filter 
    - Run the command C:\\&gt; dism /online /enable-feature:SIS-Limited

</div></div></div>## <span class="mw-headline" id="bkmrk-installation">Installation</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Installation&action=edit&section=3 "Edit section: Installation")<span class="mw-editsection-bracket">\]</span></span>

<div class="vector-body" id="bkmrk-dpm-setup-ausf%C3%BChren-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Run DPM Setup
2. Select and install local SQL (an existing instance on a SQL Server can also be selected here) 
    - For DPM 2012 R2, a full SQL instance is required with the following settings
    
    
    1. Features: 
        1. Database Engine Services
        2. Full-Text and Semantic Extractions for Search
        3. Reporting Services - Native
        4. Management Tools
    2. Settings: 
        1. For simplicity, a default instance
        2. Set **SQL Server Agent** to **Automatic**
        3. Specify a domain service account for the following services: **Agent**, **Engine**, and **Reporting**.
        4. Set collation to **SQL\_Latin1\_General\_CP1\_CI\_AS**
        5. Specify an admin management group for SQL administration
3. Finish

</div></div></div># <span class="mw-headline" id="bkmrk-dpm-2010-beta-auf-dp-1">DPM 2010 Beta to DPM 2010 RC</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Installation&action=edit&section=4 "Edit section: DPM 2010 Beta to DPM 2010 RC")<span class="mw-editsection-bracket">\]</span></span>

## <span class="mw-headline" id="bkmrk-probleme">Problems</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Installation&action=edit&section=5 "Edit section: Problems")<span class="mw-editsection-bracket">\]</span></span>

<div class="vector-body" id="bkmrk-wenn-am-dpm-server-2"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- If an evaluation version was installed on DPM Server 2010 and the RC version was installed afterwards, it may happen that SQL Server can no longer be opened with the error message "Evaluation period has expired..."

</div></div></div>Both instances can be found in SQL Configuration Manager, and even after disabling the old instance, error messages continue to appear in Event Viewer.

<div class="vector-body" id="bkmrk-in-der-dienste-verwa"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- In Services management, you still cannot start or stop the SQL and SQL Reporting services.

</div></div></div>  
[![DPMBeta-RC 01.png](https://wiki.eidolf.de/images/8/87/DPMBeta-RC_01.png)](https://wiki.eidolf.de/index.php/Datei:DPMBeta-RC_01.png)

<div class="vector-body" id="bkmrk-die-%C3%9Cberpr%C3%BCfung-ergi"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Checking reveals that the EVAL version from the previous BETA version of DPM 2010 is still active as a second instance.

- You now have to delete this via "Uninstall a program" in Control Panel. The SQL Install Wizard is launched, where you simply delete the instance using "Remove".

</div></div></div>  
Select "Remove" [![DPMBeta-RC 02.png](https://wiki.eidolf.de/images/d/dc/DPMBeta-RC_02.png)](https://wiki.eidolf.de/index.php/Datei:DPMBeta-RC_02.png)

<div class="vector-body" id="bkmrk-die-veraltete%2Fabgela"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Select the outdated/expired instance

</div></div></div>  
[![DPMBeta-RC 03.png](https://wiki.eidolf.de/images/6/64/DPMBeta-RC_03.png)](https://wiki.eidolf.de/index.php/Datei:DPMBeta-RC_03.png)

  
And then simply click through the wizard.

# <span class="mw-headline" id="bkmrk-manuelle-installatio-1">Manual Installation of the Agent</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Installation&action=edit&section=6 "Edit section: Manual Installation of the Agent")<span class="mw-editsection-bracket">\]</span></span>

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

## <span class="mw-headline" id="bkmrk-manuelle-installatio-3">Manual Installation of the Agent on a Workgroup Computer</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Installation&action=edit&section=7 "Edit section: Manual Installation of the Agent on a Workgroup Computer")<span class="mw-editsection-bracket">\]</span></span>

<div class="vector-body" id="bkmrk-hinweis%3Af%C3%BCr-jeden-ar"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- **Note**: For each workgroup computer, a separate user is required, which is created from the client side and then registered on the DPM server.

</div></div></div>  
The installation is the same up to step 4; in step 4, the command is changed to the following:

```
SetDpmServer.exe –dpmServerName DPM01 -isNonDomainServer -UserName dpmagent
```

This creates a local user with the assigned password; this user is required for the agent.

Afterwards, on the DPM server, you can add the server with the newly created user either via the GUI or via the following command in the DPM Shell:

```
Attach-NonDomainServer.ps1 <DPM server name> <production server name> <user name> <password>
```

# <span id="bkmrk--4"></span><span class="mw-headline" id="bkmrk-firewalleinstellunge-1">Firewall Settings for DPM</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=DPM_Installation&action=edit&section=8 "Edit section: Firewall Settings for DPM")<span class="mw-editsection-bracket">\]</span></span>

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
