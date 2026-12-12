---
title: dpm-backup-sharepoint-server
description: 
published: true
date: 2023-12-31T14:31:32.752Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:31:29.341Z
---

# DPM Backup Sharepoint Server

If changes have been made to SharePoint, existing backup jobs may fail. DPM suggests re-registering the "WSSCmdletsWrapper".

<div class="vector-body" id="bkmrk-mit-folgender-vorgeh"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- This can be repaired using the following procedure:

1. Find out which user is registered as Farm Administrator 
    1. Run the command **dcomcnfg**, or open Component Services via Explorer
    2. Under **Component Services &gt; Computers &gt; My Computers &gt; DCOM Config**, look for the **WSSCmdletWrapper** object.
    3. Open the properties via a right-click
    4. On the Identity tab, you can check which user is registered; this is needed for the following commands.
2. On the SharePoint server, run the following command ```
    C:\Program Files\Microsoft Data Protection Manager\DPM\bin>ConfigureSharepoint.exe -EnableSharepointProtection
    ```
3. If the Search Server is also installed, enter the following command as well ```
    C:\Program Files\Microsoft Data Protection Manager\DPM\bin>ConfigureSharepoint.exe -EnableSPSearchProtection
    ```

- If one of the two points above fails, proceed as follows for troubleshooting:

1. Go to "%commonprogramfiles%\\Microsoft Shared\\web server extensions\\12\\BIN", and run "stsadm -o registerwsswriter" command.
2. If the user with which you installed dpm agent is not an admin, then give full permissions to the user on: 
    1. DPM folder (%programfiles%\\Microsoft Data Protection Manager)
    2. Registry Key (HKEY\_LOCAL\_MACHINE\\SOFTWARE\\Microsoft\\Microsoft Data Protection Manager)
3. Change wsscmdletswrapper dcom class's identity to the farm admin 
    1. From the command prompt, run dcomcnfg.
    2. Under Component Services-&gt;Computers-&gt;My Computers-&gt;DCOM Config, search for the WSSCmdletWrapper object.
    3. Right-click the object and select Properties.
    4. On the Identity tab, enter the credentials of the farm admin.
4. Go to directory "%windir%\\Microsoft.NET\\Framework\\v2.0.50727", and run Manager\\DPM\\bin\\WSSCmdlets.dll". (For WSS4/O14, register WSS4Cmdlets.dll instead)

</div></div></div>Source:

```
<a class="external free" href="http://www.eggheadcafe.com/software/aspnet/35386296/problems-backup-sharepoint-services-30-with-dpm2010.aspx" rel="nofollow">http://www.eggheadcafe.com/software/aspnet/35386296/problems-backup-sharepoint-services-30-with-dpm2010.aspx</a>
```
