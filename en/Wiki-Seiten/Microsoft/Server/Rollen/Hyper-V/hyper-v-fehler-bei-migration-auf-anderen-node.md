---
title: Hyper-V Error When Migrating to Another Node
description: 
published: true
date: 2026-12-11T16:59:08.542Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:34:36.594Z
---

# Check Disk Dependency

1. Open Failover Cluster Manager
2. Under Cluster Name > Services and Applications > Virtual Machine Name, right-click on:
    1. Virtual Machine.
    Here, check under the Dependencies tab whether the Virtual Machine Configuration and the disk are specified.
    2. Virtual Machine Configuration.
    Here, check under the Dependencies tab whether the disk is specified.
