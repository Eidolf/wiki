---
title: Mount VHD as a Drive
description: 
published: true
date: 2023-12-31T14:29:26.418Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:29:23.237Z
---

# Mount VHD as a Drive

# <span class="mw-headline" id="bkmrk-server-2008-1">Server 2008</span>

On Server 2008 R2, you can mount a VHD file directly via Disk Management with mouse clicks. On Server 2008, this is only possible via a VBS script.

Example Mount Script

```
Option Explicit 

Dim WMI 
Dim VHD 
Dim filename 

filename = "G:\HyperV\Windows Server 2003\Harddisk1.vhd" 

Set WMI = GetObject("winmgmts:\\.\root\virtualization") 

Set VHD= WMI.ExecQuery("SELECT * FROM Msvm_ImageManagementService").ItemIndex(0) 

VHD.Mount(filename) 
REM VHD.Unmount(filename)
```

Example Dismount Script

```
Option Explicit 

Dim WMI 
Dim VHD 
Dim filename 

filename = "G:\HyperV\Windows Server 2003\Harddisk1.vhd" 

Set WMI = GetObject("winmgmts:\\.\root\virtualization") 

Set VHD= WMI.ExecQuery("SELECT * FROM Msvm_ImageManagementService").ItemIndex(0) 

REM VHD.Mount(filename) 
VHD.Unmount(filename)
```