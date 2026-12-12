---
title: PS with Script
description: 
published: true
date: 2023-12-31T14:28:49.563Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:28:46.458Z
---

# PS with Script

To execute a PowerShell script, enter the following command

```
C:\WINDOWS\system32\WindowsPowerShell\v1.0\powershell.exe -command C:\Users\poweruser\Desktop\Skript.ps1
```

  
The script processes PowerShell commands one after another; for example, to load the AD module and then run an AD query, the "Skript.ps1" file must be structured as follows.

```
import-module activedirectory 
Search-ADAccount -LockedOut | Unlock-ADAccount
```

  
  
Source:

```
<a class="external free" href="http://www.fam-lange.com/index.php/exchange-2007/69-powershell-skript-zeitgesteuert-starten-und-email-report" rel="nofollow">http://www.fam-lange.com/index.php/exchange-2007/69-powershell-skript-zeitgesteuert-starten-und-email-report</a>
<a class="external free" href="http://blogs.msdn.com/b/adpowershell/archive/2009/02/25/ad-powershell-quick-start-guide.aspx" rel="nofollow">http://blogs.msdn.com/b/adpowershell/archive/2009/02/25/ad-powershell-quick-start-guide.aspx</a>
```