---
title: Create Windows Service Account
description: 
published: true
date: 2023-12-31T14:30:47.715Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:30:44.559Z
---

# Create Windows Service Account

## <span class="mw-headline" id="bkmrk-managed-service-acco-1">Managed Service Accounts</span>

Introduced starting with 2008 R2, Managed Service Accounts are managed directly by the system, meaning you do not have to worry about changing passwords, which increases security.

### <span class="mw-headline" id="bkmrk-voraussetzung-1">Prerequisite</span>

<div class="vector-body" id="bkmrk-ad-einheitlich-auf-s"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- AD uniformly on Server 2008R2 or higher, otherwise perform a schema extension
- PowerShell

</div></div></div>### <span class="mw-headline" id="bkmrk-erstellung-1">Creation</span>

Open PowerShell as Administrator  
Import the Active Directory module

```
import-Module ActiveDirectory
```

Create account

```
New-ADServiceAccount -SamAccountName MyService -Name MyService
```

Install/initialize account in AD

```
Install-ADServiceAccount -Identity MyService
```

### <span class="mw-headline" id="bkmrk-quelle-1">Source</span>

```
<a class="external free" href="http://blog.icewolf.ch/archive/2010/08/03/managed-service-accounts-in-windows-2008-r2.aspx" rel="nofollow">http://blog.icewolf.ch/archive/2010/08/03/managed-service-accounts-in-windows-2008-r2.aspx</a>
```