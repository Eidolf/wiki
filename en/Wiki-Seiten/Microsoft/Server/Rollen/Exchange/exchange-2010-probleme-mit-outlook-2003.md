---
title: Exchange 2010 Issues with Outlook 2003
description: 
published: true
date: 2023-12-31T14:33:03.359Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:32:59.791Z
---

# Exchange 2010 Issues with Outlook 2003

# <span class="mw-headline" id="bkmrk-freigegebene-kalende-1">Shared calendars have connection issues</span>

<div class="vector-body" id="bkmrk-die-transferverschl%C3%BC"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Enable transfer encryption between the Outlook 2003 client and the Exchange 2010 server in the Outlook profile
- Set the RCAMaxConcurrency value to 100 and apply it to all mailboxes that work with Outlook 2003. <dl><dd>For the change to take effect immediately, you must trigger an AD replication and restart the "Throttling Service" and "RPCClientAccess Service" on the CAS and MBX servers.</dd></dl>

</div></div></div># <span class="mw-headline" id="bkmrk-quelle%3A">Source:</span>

```
<a class="external free" href="http://www.msxfaq.de/clients/outlook2003e2010.htm" rel="nofollow">http://www.msxfaq.de/clients/outlook2003e2010.htm</a>
<a class="external free" href="http://support.microsoft.com/kb/2006508/en-us?fr=1" rel="nofollow">http://support.microsoft.com/kb/2006508/en-us?fr=1</a>
<a class="external free" href="http://blogs.technet.com/b/exchange/archive/2010/04/23/3409853.aspx" rel="nofollow">http://blogs.technet.com/b/exchange/archive/2010/04/23/3409853.aspx</a>
```
