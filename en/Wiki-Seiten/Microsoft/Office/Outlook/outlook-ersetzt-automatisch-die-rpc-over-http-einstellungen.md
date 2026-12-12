---
title: Outlook Automatically Replaces RPC over HTTP Settings
description: 
published: true
date: 2023-12-31T13:30:20.149Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:30:16.970Z
---

# Outlook Automatically Replaces RPC over HTTP Settings

Use the following command to check whether the certificate name is entered under **CertPrincipalName**

```
Get-OutlookProvider |FL
```

If nothing is entered, the internal name is used, e.g., for intern.domamin.local → msstd:intern.domain.local  
However, since you want to use the external name, you must enter the following command to set the default here.

```
Set-OutlookProvider EXPR -CertPrincipalName msstd:mail.company.org
```

# <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://www.experts-exchange.com/Software/Office_Productivity/Groupware/Outlook/Q_24815951.html" rel="nofollow">http://www.experts-exchange.com/Software/Office_Productivity/Groupware/Outlook/Q_24815951.html</a>
<a class="external free" href="http://blogs.technet.com/b/exchange/archive/2008/09/29/3406352.aspx" rel="nofollow">http://blogs.technet.com/b/exchange/archive/2008/09/29/3406352.aspx</a>
```