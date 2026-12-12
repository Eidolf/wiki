---
title: microsoft-cluster-fehler
description: 
published: true
date: 2023-12-31T14:31:12.566Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:31:09.477Z
---

# Microsoft Cluster Errors

# <span class="mw-headline" id="bkmrk-cluster-verbindungsf-1">Cluster Connection Error</span>

## <span class="mw-headline" id="bkmrk-beschreibung%3A-1">Description:</span>

Individual cluster nodes cannot establish a connection to the cluster  
  
Error in Event Viewer:

<div class="vector-body" id="bkmrk-microsoft-windows-fa"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">- microsoft-windows-failoverclustering 1572

</div></div></div>## <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://social.technet.microsoft.com/wiki/contents/articles/3829.failover-cluster-node-state-is-down-and-cluster-service-terminates-or-adding-a-new-failover-cluster-node-fails-with-time-out-error.aspx" rel="nofollow">http://social.technet.microsoft.com/wiki/contents/articles/3829.failover-cluster-node-state-is-down-and-cluster-service-terminates-or-adding-a-new-failover-cluster-node-fails-with-time-out-error.aspx</a>
<a class="external free" href="http://blogs.technet.com/b/askpfeplat/archive/2012/01/09/failover-cluster-communication-failures.aspx" rel="nofollow">http://blogs.technet.com/b/askpfeplat/archive/2012/01/09/failover-cluster-communication-failures.aspx</a>
```

# <span class="mw-headline" id="bkmrk-error-0x800703eb-whe-1">Error 0x800703eb when creating File Server role</span>

In a Tier0 model, it may be necessary to tediously create cluster objects for a new Microsoft Cluster.  
If the File Server role is subsequently installed and creating the network name fails, you must grant permissions to the parent OU.

On the OU where the cluster server object is located, perform the following steps:

<div class="vector-body" id="bkmrk-rechtsklick-auf-die-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. Right-click the OU &gt; Properties &gt; Security &gt; Advanced
2. Select Computer objects and then search for the cluster server object
3. Grant it the following permissions: "Create Computer objects" and "Read all properties"
4. After that, it should be possible to create the cluster role object

</div></div></div>English version in the source link

## <span class="mw-headline" id="bkmrk-quelle%3A-3">Source:</span>

```
<a class="external free" href="https://fearthepanda.com/failovercluster/2018/09/16/FailoverCluster-Error-0x800703eb-When-Creating-File-Server-Role/" rel="nofollow">https://fearthepanda.com/failovercluster/2018/09/16/FailoverCluster-Error-0x800703eb-When-Creating-File-Server-Role/</a>
```