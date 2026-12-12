---
title: tmg-fehlermeldungen
description: 
published: true
date: 2023-12-31T14:36:28.738Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:36:25.607Z
---

# TMG Error Messages

# <span class="mw-headline" id="bkmrk-wfp-filter-conflict--1">WFP Filter Conflict Detected</span>

Detailed error message:

<div class="vector-body" id="bkmrk-forefront-tmg-detect"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Forefront TMG detected Windows Filtering Platform filters that may cause policy conflicts on the server. The following providers may define filters that conflict with Forefront TMG firewall policy: Microsoft Corporation

</div></div></div>  
This error can be ignored or even completely disabled; see source.

## <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://blogs.technet.com/b/yuridiogenes/archive/2010/02/16/wfp-filter-conflict-detected-alert-after-installing-forefront-tmg-2010.aspx" rel="nofollow">http://blogs.technet.com/b/yuridiogenes/archive/2010/02/16/wfp-filter-conflict-detected-alert-after-installing-forefront-tmg-2010.aspx</a>
```

# <span class="mw-headline" id="bkmrk-there-is-not-enough--1">There is not enough memory to complete the Operation</span>

When attempting to create a new network and select a network interface, this error is displayed.

## <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A-1">Solution:</span>

The network adapter does not have an address assigned, so an IP address and subnet mask should be assigned first.
