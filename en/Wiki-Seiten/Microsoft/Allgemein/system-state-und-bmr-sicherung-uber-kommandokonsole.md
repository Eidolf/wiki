---
title: System State and BMR Backup via Command Console
description: 
published: true
date: 2023-12-31T14:29:12.272Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:29:09.246Z
---

# System State and BMR Backup via Command Console

To verify whether a System State backup or a Bare Metal Recovery backup works, enter the following in the command console.

System State Backup:

```
wbadmin start systemstatebackup -backupTarget:<VolumeName>
```

Bare Metal Recovery:

```
wbadmin start backup -allcritical -backuptarget:\\<Servername>\<Freigabenname>
```