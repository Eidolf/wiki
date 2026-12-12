---
title: Exchange 2003 No Connection via ActiveSync
description: 
published: true
date: 2023-12-31T14:32:43.337Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:32:40.125Z
---

# Exchange 2003 No Connection via ActiveSync

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-unterst%C3%BCtzungscode-0-1">Support Code 0x85010014</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Exchange_2003_keine_Verbindung_%C3%BCber_ActiveSync&action=edit&section=1 "Edit section: Support Code 0x85010014")<span class="mw-editsection-bracket">\]</span></span>

## <span class="mw-headline" id="bkmrk-wahrscheinliche-syst-1">Probable System Configuration</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Exchange_2003_keine_Verbindung_%C3%BCber_ActiveSync&action=edit&section=2 "Edit section: Probable System Configuration")<span class="mw-editsection-bracket">\]</span></span>

<div class="vector-body" id="bkmrk-server-2003-sp1-oder"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Server 2003 SP1 or SP2, not SBS
2. Exchange 2003 with SP1 or SP2
3. Domain controller, certificate authority, and Exchange on one server (unconfirmed)
4. Certificate issued properly, since the certificate authority and OWA (Exchange) can be opened over 443
5. SSL is enforced on the Default Web Site and forms-based authentication may be enabled

</div></div></div>## <span id="bkmrk--1"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung">Solution</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Exchange_2003_keine_Verbindung_%C3%BCber_ActiveSync&action=edit&section=3 "Edit section: Solution")<span class="mw-editsection-bracket">\]</span></span>

**Disable Forms-Based Authentication for the Exchange Virtual Directory**  
To create a secondary virtual directory for Exchange based on steps 1 through 7 in the procedure below, verify that forms-based authentication is disabled for the Exchange virtual directory before you make the copy. Before performing these steps, disable forms-based authentication in Exchange System Manager, and then restart Internet Information Services (IIS). To do this, follow these steps:

<div class="vector-body" id="bkmrk-%C3%96ffnen-sie-den-excha"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Open Exchange System Manager.
2. Expand Administrative Groups, expand the first administrative group, and then expand Servers.
3. Expand the server container for the Exchange Server 2003 server that you want to configure, expand Protocols, and then expand HTTP.
4. Under the HTTP container, right-click the Exchange Virtual Server container, and then click Properties.
5. Click the Settings tab, clear the Enable forms-based authentication check box, and then click OK.
6. Close Exchange System Manager.
7. Click Start, click Run, type IISRESET/NOFORCE, and then press ENTER to restart Internet Information Services (IIS).

</div></div></div>**Create a Secondary Virtual Directory for Exchange Server**  
For this virtual directory to work for Exchange ActiveSync and Outlook Mobile Access, you must create it using IIS Manager. If you are running Windows Server 2003, follow these steps:

<div class="vector-body" id="bkmrk-starten-sie-den-iis-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Start IIS Manager.
2. Locate the Exchange virtual directory. The default location for this is: <dl><dd>Web Sites\\Default Web Site\\Exchange</dd></dl>
3. Right-click the Exchange virtual directory, click All Tasks, and then click Save Configuration to a File.
4. In the File name box, type a name. For example, type ExchangeVDir. Click OK.
5. Right-click the root of the Web site. Typically, this is "Default Web Site". Click New, and then click Virtual Directory (from file).
6. In the Import Configuration dialog box, click Browse, locate the file that you created in step 4, click Open, and then click Read File.
7. Under Select a configuration to import, click Exchange, and then click OK.  
    A message appears stating that the virtual directory already exists.
8. Select the Create a new virtual directory option. In the Alias box, type the name of the new virtual directory to be used by Exchange ActiveSync and Outlook Mobile Access. For example, type exchange-oma. Click OK.
9. Right-click the new virtual directory. In this example, exchange-oma. Click Properties.
10. Click the Directory Security tab.
11. Under Authentication and access control, click Edit.
12. Verify that only the following authentication methods are enabled, and then click OK: 
    - Integrated Windows authentication
    - Basic authentication
13. On the Directory Security tab, under IP address and domain name restrictions, click Edit.
14. Click the Denied access option, click Add, and then click Single computer. Specify the IP address of the server that you are configuring, and then click OK.
15. Under Secure communications, click Edit. Make sure Require secure channel (SSL) is not checked, and then click OK.
16. Click OK, and close IIS Manager.
17. Click Start, click Run, type regedit, and then click OK.
18. Locate the following registry subkey: <dl><dd>HKEY\_LOCAL\_MACHINE\\SYSTEM\\CurrentControlSet\\Services\\MasSync\\Parameters</dd></dl>
19. Right-click the Parameters key, point to New, and then click String Value.
20. Type ExchangeVDir, and then press ENTER. Right-click ExchangeVDir, and then click Modify.  
    **Note**  
    ExchangeVDir is case-sensitive. If you do not type ExchangeVDir in the exact case shown here, ActiveSync will not find the key when it encounters the exchange-oma folder.
21. In the Value data box, type the name of the new virtual directory that you created in step 8. For example, type /exchange-oma. Click OK.
22. Quit Registry Editor.
23. Restart the IIS Admin Service. To do this, follow these steps: 
    1. Click Start, click Run, type services.msc, and then click OK.
    2. In the list of services, right-click IIS Admin Service, and then click Restart.
24. If you want to use forms-based authentication on the Exchange server again, follow these steps to re-enable forms-based authentication for the "/Exchange" virtual directory in Exchange System Manager. 
    1. Open Exchange System Manager.
    2. Expand Administrative Groups, expand the first administrative group, and then expand Servers.
    3. Expand the server container for the Exchange Server 2003 server that you want to configure, expand Protocols, and then expand HTTP.
    4. Under the HTTP container, right-click the Exchange Virtual Server container, and then click Properties.
    5. Click the Settings tab, select the Enable forms-based authentication check box, and then click OK.
    6. Close Exchange System Manager.
    7. Click Start, click Run, type IISRESET/NOFORCE, and then press ENTER to restart Internet Information Services (IIS).

</div></div></div>## <span class="mw-headline" id="bkmrk-quelle%3A">Source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Exchange_2003_keine_Verbindung_%C3%BCber_ActiveSync&action=edit&section=4 "Edit section: Source:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="http://www.administrator.de/index.php?content=c0caad190cc335ea6a4cd014475fc2f7" rel="nofollow">http://www.administrator.de/index.php?content=c0caad190cc335ea6a4cd014475fc2f7</a>
<a class="external free" href="http://support.microsoft.com/kb/817379" rel="nofollow">http://support.microsoft.com/kb/817379</a>
```