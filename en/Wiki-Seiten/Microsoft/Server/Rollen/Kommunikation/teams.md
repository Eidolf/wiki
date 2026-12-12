---
title: Teams
description: 
published: true
date: 2023-12-31T11:55:43.251Z
tags: 
editor: markdown
dateCreated: 2023-12-31T11:55:40.307Z
---

# Teams

If in the year &gt;= 2021 you get the idea to migrate your users to Teams, you won't get far with the GUI anymore.  
If you keep up with the current patch level and have a hybrid environment, you couldn't avoid installing the Teams PowerShell module.  
From that point on, the GUI could no longer use modern commands from the Teams PowerShell module because the Skype PowerShell module was hardcoded.  
Therefore, there is no choice left but to use PowerShell.  
  
Command to migrate a user to Teams:

<dl id="bkmrk-move-csuser-benutzer"><dt>`Move-CsUser Benutzer@Domain.de -Target sipfed.online.lync.com`  
</dt></dl>In my environment I had to use the **-Force** switch for individual users; in a corporate environment I would strongly avoid it because contacts are lost as a result.

<dl id="bkmrk-move-csuser-benutzer-1"><dt>`Move-CsUser Benutzer@Domain.de -Target sipfed.online.lync.com -Force`</dt></dl>
