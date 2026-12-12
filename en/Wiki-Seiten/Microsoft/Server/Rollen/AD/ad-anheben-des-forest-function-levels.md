---
title: AD Raise Forest Function Level
description: 
published: true
date: 2025-11-19T16:52:19.750Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:31:08.652Z
---

# Description
The forest and domain functional levels should be kept at the highest possible level so that all features can be used.

# Procedure

1. Open Active Directory Domains and Trusts
![forest-001.png](/media/forest-001.png)
2. Right-click on the top-level item > Raise Forest Functional Level  
![forest-002.png](/media/forest-002.png)
3. Select the version and confirm  
![forest-003.png](/media/forest-003.png)
4. Confirm a warning and hopefully see the following window
![forest-007.png](/media/forest-007.png)

## If you want to do it without the GUI
`Set-ADForestMode -Identity <ForestName> -ForestMode Windows2016Forest`

# Follow-up Steps
Here too, you can either wait for automatic synchronization or trigger manual domain synchronization.

1. Check the forest level with PowerShell: `Get-ADForest | Select ForestMode`
2. Trigger synchronization > `repadmin /syncall /AdeP`
3. Check replication > `repadmin /showrepl`
4. Perform a general check, as with domains
