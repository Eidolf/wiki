---
title: Exchange Authenticate New Distribution Groups
description: 
published: true
date: 2026-08-26T12:53:38.892Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:33:22.292Z
---

# Description

In Exchange 2007 and 2010, newly created distribution lists are not reachable externally by default because the option "Require that all senders are authenticated" is enabled in the "Message Delivery Restrictions" settings. It does not matter whether the distribution group was created graphically via the Exchange Management Console or with the PowerShell command new-DistributionGroup.

A single distribution list is enabled to receive emails from outside the organization with the following command:

```powershell
set-DistributionGroup -identity "NeueVerteilergruppe" -RequireSenderAuthenticationEnabled $false
```

  
If you want to edit all existing distribution lists in a single command, that is of course also possible:

```powershell
Get-DistributionGroup | set-DistributionGroup -RequireSenderAuthenticationEnabled $false
```

# Source:
http://www.roland-ehle.de/archives/589
