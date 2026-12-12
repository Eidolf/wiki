---
title: Print Notification in Taskbar
description: 
published: true
date: 2023-12-31T14:28:17.118Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:28:14.048Z
---

# Print Notification in Taskbar

To disable the pop-up print notification in the taskbar, set the following registry entry.

```
HKEY_CURRENT_USER\Printers\Settings "EnableBalloonNotificationsLocal" DWORD:"0"
```
