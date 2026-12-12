---
title: exchange-2010-no-connection-via-activesync
description: 
published: true
date: 2023-12-31T14:32:57.952Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:32:54.288Z
---

# Exchange 2010 No Connection via ActiveSync

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-fehler%3A-ger%C3%A4t-wird-g-1">Error: Device Is Blocked</span>

During an ActiveSync connection, error code " 0x86000C1C " is displayed.  
An email is sent to the affected person with the following content.

```
Your mobile phone's access to the server via Exchange ActiveSync has been denied because of server policies.

Your phone cannot synchronize with the server via Exchange ActiveSync because of an access policy defined on the server.

Device model: PocketPC 
Device type: PocketPC 
Device ID: BAD73E6E02156460E800185977C03182 
Device OS:  
Device user agent:  
Device IMEI:  
Exchange ActiveSync version: 14.0 
Device access state: Blocked 
Device access state reason: Global 
```

## <span id="bkmrk--1"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A-1">Solution:</span>

<div class="vector-body" id="bkmrk-exchange-shell-%C3%B6ffne"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Open Exchange Shell
2. Enter command " Get-ActiveSyncOrganizationSettings "
3. Check whether " DefaultAccessLevel " is set to **Block**
4. Enter command " Set-ActiveSyncOrganizationSettings -DefaultAccessLevel Allow"
5. Optionally verify again with " Get-ActiveSyncOrganizationSettings " whether " DefaultAccessLevel " is now set to **Allow**.

</div></div></div>## <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
 <a class="external free" href="http://mobilitydojo.net/2009/09/28/restricting-exchange-activesync-access/" rel="nofollow">http://mobilitydojo.net/2009/09/28/restricting-exchange-activesync-access/</a>
```
