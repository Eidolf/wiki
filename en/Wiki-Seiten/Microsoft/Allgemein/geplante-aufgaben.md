---
title: Scheduled Tasks
description: 
published: true
date: 2024-05-06T08:24:54.260Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:28:39.995Z
---

# Scheduled Tasks

# Run a PowerShell Script

1. Grant the service account permissions on the folders and/or files to be accessed.
2. Under Actions, enter the following: 
	2.1. Program/script = `PowerShell`
	2.2. Arguments = `-command "C:\Skriptpfad\Skript.ps1"`
	2.3. Start in = Path accessible to the service account

# Configure a Reboot

1. Run as local administrator
2. Under Actions, enter the following: 
	2.1. Program/script = Select `shutdown.exe` from `system32`
	2.2. Arguments = `-r -t 30`