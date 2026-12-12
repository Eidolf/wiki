---
title: Start Application as a Service
description: 
published: true
date: 2023-12-31T13:28:19.623Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:28:16.639Z
---

# Start Application as a Service

If a program is to be started as a service, you can work with "sc.exe"

<div class="vector-body" id="bkmrk-sc-create-%E2%80%9Etestdiens"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- sc create "Testdienst" start= auto binpath= "C:\\Programme\\Beispieldatei.exe"

</div></div></div>To delete:

<div class="vector-body" id="bkmrk-sc-delete-testdienst"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- sc delete Testdienst

</div></div></div>Settings can be found under:

<div class="vector-body" id="bkmrk-hkey_local_machine%5Cs"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- HKEY\_LOCAL\_MACHINE\\SYSTEM\\CurrentControlSet\\Services\\"created service"

</div></div></div>If the service does not start properly, you can use **srvany.exe** from the Windows Server 2003 Resource Kit (also up to Server 2008 R2; here only an issue message appears during installation)

<div class="vector-body" id="bkmrk-sc-create-%E2%80%9Etestdiens-1"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. sc create "Testdienst" start= auto binpath= "C:\\Programme\\Windows Resource Kits\\Tools\\srvany.exe"
2. Open Regedit
3. HKEY\_LOCAL\_MACHINE\\SYSTEM\\CurrentControlSet\\Services\\"created service"
4. Create a key named: **Parameters**
5. Create a new String value named: **Application**
6. Value of the key: **Path to the desired application (can also be used with parameters)**

</div></div></div>  
Source:

```
<a class="external free" href="http://www.serverhowto.de/Applikationen-als-Dienste-einrichten.228.0.html" rel="nofollow">http://www.serverhowto.de/Applikationen-als-Dienste-einrichten.228.0.html</a>
<a class="external free" href="http://www.wewimo.de/aus-einem-programm-einen-dienst-erstellen-windows-server-2003-danke-sc/" rel="nofollow">http://www.wewimo.de/aus-einem-programm-einen-dienst-erstellen-windows-server-2003-danke-sc/</a>
```