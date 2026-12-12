---
title: Move Hyper-V Cluster Disk
description: 
published: true
date: 2023-12-31T14:34:35.054Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:34:31.958Z
---

# Move Hyper-V Cluster Disk

# <span class="mw-headline" id="bkmrk-server-2008-1">Server 2008</span>

On a Server 2008 Hyper-V cluster, it is not possible to move an unassigned LUN to another Hyper-V node via **Failover Cluster Management**. It only works using the following console command:

  
**" cluster group "Clusterlaufwerksname" /move "**

  
Example: Move Available Storage

```
cluster group "available storage" /move
```

## <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://social.technet.microsoft.com/Forums/en-US/winserverClustering/thread/77b5514f-5514-4be6-a5ce-f5ecb0463542/" rel="nofollow">http://social.technet.microsoft.com/Forums/en-US/winserverClustering/thread/77b5514f-5514-4be6-a5ce-f5ecb0463542/</a>
```

# <span class="mw-headline" id="bkmrk-server-2008r2-1">Server 2008R2</span>

On Server 2008R2, you can move the cluster disk using both the Server 2008 console command and **Failover Cluster Management**