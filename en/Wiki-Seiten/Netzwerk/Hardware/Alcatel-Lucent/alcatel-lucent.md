---
title: Alcatel Lucent
description: 
published: true
date: 2025-07-24T15:17:17.124Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:35:56.378Z
---

# Console Cable

Alcatel uses its own pinout for its RJ45 to DB9 cable; below is the pinout 
![alcatel-6xxx-console.png](/media/alcatel-6xxx-console.png)

# Authentication

## Default Credentials

Username: admin  
Password: switch

## Enable HTTP

`aaa authentication http local`

# Manage IP Interface

## Show

`show ip interface`

## Create

`ip interface "Interface Name" vlan 1 address 192.168.0.254 mask 255.255.255.0`

## Delete

`no ip interface "Interface Name"`

# Manage Port Mirroring

## Show

`show port mirroring status`

## Create

`port mirroring 1 source 1/2 destination 1/5`

## Delete

`no port mirroring 1`

# Configuration Storage

## Show Which Mode Is Used

There is Certified (read-only mode) and Working  
`show running-directory`

## Save Options

### Running > Working

`write memory`

### Working > Certified

`copy working certified [flash-synchro]`  
**flash-synchro** synchronizes the configuration to all slots

### Running > Working, in Certified Mode

`configuration snapshot all <file>`  
The file must be moved to **working/boot.cfg**.

## View Configuration

`show configuration snapshot [all|vlan|ip|...]`

## Switch from Certified to Working Mode

`reload working no rollback-timeout`

# Reset Switch

Source:
http://www.alcatelunleashed.com/viewtopic.php?t=23244
