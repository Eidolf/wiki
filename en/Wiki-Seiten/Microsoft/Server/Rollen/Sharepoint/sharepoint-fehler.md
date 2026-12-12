---
title: sharepoint-fehler
description: 
published: true
date: 2023-12-31T14:35:44.825Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:35:41.793Z
---

# SharePoint Errors

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-fehler-401-%28kein-zug-1">Error 401 (no access)</span>

Source:

```
<a class="external free" href="http://www.pentalogic.net/sharepoint-products/reminder/reminder-manual?p=troubleshooting%2F401errors%2F401errors.htm" rel="nofollow">http://www.pentalogic.net/sharepoint-products/reminder/reminder-manual?p=troubleshooting%2F401errors%2F401errors.htm</a>
```

## <span class="mw-headline" id="bkmrk-nur-lokal-am-sharepo-1">No access only locally on the SharePoint Server</span>

On the local Server 2000/2003, the SharePoint site cannot be displayed; it prompts for a user three times and ends in the 401 error message. From other clients, the site works properly.

  
Fastest and simplest option (not recommended by Microsoft, see source link):

<div class="vector-body" id="bkmrk-set-the-disablestric"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Set the DisableStrictNameChecking registry entry to 1. For more information about how to do this, click the following article number to view the article in the Microsoft Knowledge Base: 281308 ([http://support.microsoft.com/kb/281308/](http://support.microsoft.com/kb/281308/) ) Connecting to SMB share on a Windows 2000-based computer or a Windows Server 2003-based computer may not work with an alias name
2. Open Regedit
3. In Registry Editor, locate the following path ```
    HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Lsa
    ```
4. Right-click **Lsa** &gt; New &gt; DWORD
5. DWORD name= **DisableLoopbackCheck** and confirm with ENTER.
6. Modify **DisableLoopbackCheck**.
7. Value= **1** and confirm with OK.
8. Close Registry Editor and restart the computer.

</div></div></div>  
Source:

```
<a class="external free" href="http://support.microsoft.com/default.aspx?scid=kb;en-us;896861" rel="nofollow">http://support.microsoft.com/default.aspx?scid=kb;en-us;896861</a>
```
