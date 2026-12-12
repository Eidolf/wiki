---
title: AD Functional Level
description: 
published: true
date: 2025-11-19T13:55:44.968Z
tags: domain, ad, active directory, forest
editor: markdown
dateCreated: 2025-11-19T12:54:56.687Z
---

# Raising the Functional Level
## Preparation
1. Check all DCs
Each Domain Controller must support at least the target version of the functional level.
Example: For Windows Server 2016 Functional Level, all DCs must be at least Windows Server 2016.
2. Health check of the AD environment
`dcdiag /v` → Diagnostics of all DCs.
`repadmin /replsummary` → Check replication status.
`dcdiag /test:dns /v` → Ensure DNS integrity.
3. Create a backup
System State backup of all DCs.
Optional: VM snapshots for quick recovery.
4. Check current functional levels
```
Get-ADForest | Select ForestMode
Get-ADDomain | Select DomainMode
```

## Upgrade Steps
Raise Domain Functional Level >
[Raising the Domain Functional Level](/en/Wiki-Seiten/Microsoft/Server/Rollen/AD/ad-anheben-des-domain-function-levels)

Raise Forest Functional Level >
[Raising the Forest Functional Level](/en/Wiki-Seiten/Microsoft/Server/Rollen/AD/ad-anheben-des-forest-function-levels)
