---
title: outlook-mail-versand-empfang
description: 
published: true
date: 2023-12-31T14:30:13.774Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:30:10.664Z
---

# Outlook Mail Sending / Receiving

# <span class="mw-headline" id="bkmrk-fehler-1">Errors</span>

## <span class="mw-headline" id="bkmrk-automatischer-mailve-1">Automatic mail flow does not work</span>

### <span class="mw-headline" id="bkmrk-firewall-1">Firewall</span>

Behind a firewall, emails can only be received / sent when explicitly clicking the button (Send/Receive).  
For this, in addition to RPC port 135, the following additional ports must be opened:

<div class="vector-body" id="bkmrk-6001-%28information-st"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">- 6001 (Information Store)
- 6002 (Directory Referral)
- 6004 (DSProxy/NSPI)

</div></div></div>  
Source:  
Section " Microsoft Exchange Server and Outlook clients "

```
 <a class="external free" href="http://support.microsoft.com/default.aspx?scid=kb;en-us;832017" rel="nofollow">http://support.microsoft.com/default.aspx?scid=kb;en-us;832017</a>
```