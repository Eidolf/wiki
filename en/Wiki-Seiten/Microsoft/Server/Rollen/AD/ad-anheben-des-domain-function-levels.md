---
title: AD Raising the Domain Functional Level
description: 
published: true
date: 2025-11-19T16:49:54.341Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:31:03.977Z
---

# Description

The forest and domain functional levels should ideally be kept at the highest possible level in order to be able to use all features.

# Note

If the forest level was raised previously, the domain functional level cannot be lower and must therefore have been raised at the same time.
![Forest-005.png](/media/Forest-005.png)
> Put better, raise the domain functional level first and then the forest functional level once all domains are at the desired version.
{.is-warning}


# Procedure

1. Open Active Directory Domains and Trusts 
![forest-001.png](/media/forest-001.png)
2. Right-click the domain > Raise Domain Functional Level 
![forest-004.png](/media/forest-004.png)
3. Select the desired level and confirm with OK
![forest-006.png](/media/forest-006.png)
4. Confirm a warning and hopefully see the following window
![forest-007.png](/media/forest-007.png)

## For those who prefer to do it without a GUI
`Set-ADDomainMode -Identity <DomainName> -DomainMode Windows2016Domain`

# Follow-up Tasks
I run the following commands after each domain and also wait some time.

1. Check the domain level with PowerShell `Get-ADDomain | Select DomainMode`
2. Trigger synchronization > `repadmin /syncall /AdeP`
3. Check replication > `repadmin /showrepl`
4. Check the ***"Directory Service Log"***
5. General functional check: ***login, Kerberos, GPOs, DNS.***
