---
title: PS Show Locked-Out Users
description: 
published: true
date: 2023-12-31T14:30:38.193Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:30:35.136Z
---

# PS Show Locked-Out Users

Searching for the actually locked-out accounts and especially unlocking those user accounts can be done very easily. The solution once again is AD PowerShell! With this state-of-the-art tool, this can be done quickly and easily with a one-liner.  
  
This command displays all actually locked-out users:

```
Search-ADAccount –LockedOut | FT Name
```

  
The following command unlocks all actually locked-out users:

```
Search-ADAccount -LockedOut | Unlock-ADAccount
```

  
  
Source:

```
<a class="external free" href="http://blog.dikmenoglu.de/CategoryView,category,Active%2BDirectory,AD-Powershell.aspx" rel="nofollow">http://blog.dikmenoglu.de/CategoryView,category,Active%2BDirectory,AD-Powershell.aspx</a>
```
