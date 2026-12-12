---
title: winget
description: A package manager on Windows that allows installing software via the command line
published: true
date: 2026-05-11T16:28:39.358Z
tags: package manager, install, powershell
editor: markdown
dateCreated: 2026-05-11T16:28:39.358Z
---

# Enable Winget on Server 2025
Actually, winget is preinstalled on Server 2025, but if it is still not available, you can install it afterwards.

There are two approaches: either the actual client, which should be installed via the Microsoft Store (or you can somewhat laboriously obtain the appx package and install it), or the simple way, the PowerShell module.
With the PowerShell module, however, the commands are structured differently than with the regular winget.

## Procedure
1. Open PowerShell as Administrator
2. `Install-Module -Name Microsoft.WinGet.Client -Force`
3. Check whether everything was installed cleanly with `Get-Command *winget*`
