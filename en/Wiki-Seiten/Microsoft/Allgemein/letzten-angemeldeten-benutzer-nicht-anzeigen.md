---
title: do-not-display-last-signed-in-user
description: 
published: true
date: 2023-12-31T14:28:40.328Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:28:37.282Z
---

# Do Not Display Last Signed-In User

If the last user should not be displayed on the logon screen, this can be achieved via a Group Policy or via a registry entry.

<div class="vector-body" id="bkmrk-gruppenrichtlinie-co"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Group Policy <dl><dd>Computer Configuration → Policies → Windows Settings → Security Settings → Local Policies → Security Options → Set "Interactive logon: Do not display last user name" to **1**</dd></dl>
- Registry entry <dl><dd>HKEY\_LOCAL\_MACHINE\\Software\\Microsoft\\Windows\\CurrentVersion\\Policies\\System → Set "dontdisplaylastusername" to **1**.</dd></dl>

</div></div></div>  
Source:

```
<a class="external free" href="http://www.maxi-pedia.com/do+not+display+last+user+name" rel="nofollow">http://www.maxi-pedia.com/do+not+display+last+user+name</a>
```
