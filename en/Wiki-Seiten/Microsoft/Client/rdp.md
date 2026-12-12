---
title: RDP
description: This page deals with the Microsoft Remote Desktop Protocol
published: true
date: 2025-07-24T16:10:02.584Z
tags: microsoft, rdp
editor: markdown
dateCreated: 2025-07-24T16:06:41.604Z
---

# Errors
## Clipboard does not work
No policy is being used to block the clipboard in the remote session,
and the checkbox for the clipboard is enabled in the application.
![rdp-001.png](/media/rdp-001.png)

It was also checked in the registry that the clipboard is allowed in principle.
> HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp
> "fDisableClip"=dword:00000000
{.is-info}


In this case, there may be an error with `rdpclip.exe`.
Even if the **EXE** is running in principle (see Task Manager), problems can still occur.
The error would normally be resolved by a reboot, but if that is not possible, like in my case, simply terminate the process
and then start it again.
