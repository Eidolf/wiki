---
title: Office Online Server Update
description: 
published: true
date: 2025-05-03T13:24:54.159Z
tags: 
editor: markdown
dateCreated: 2023-12-31T11:55:49.577Z
---

# Office Online Server Update

Since Office Online Server and its predecessor often crashed on me during normal Windows Server updates, I am finally sticking to Microsoft's recommendation to delete the farm before installing updates.  
This means following this procedure for ALL update operations on an Office Online Server.  
Caution! All custom settings will be lost, so if much more was configured than "EditingEnabled", you should back up the settings.
1. Open PowerShell
	`Remove-OfficeWebAppsMachine`
2. Install updates
3. Perform a reboot
4. Recreate the farm (example only)
	`New-OfficeWebAppsFarm -InternalURL "https://oos.domäne.de" -ExternalURL "https://oos.domäne.de" -CertificateName "oos.domäne.de" -EditingEnabled` 