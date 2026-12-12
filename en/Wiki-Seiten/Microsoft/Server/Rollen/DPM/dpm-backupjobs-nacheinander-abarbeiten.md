---
title: dpm-backupjobs-nacheinander-abarbeiten
description: 
published: true
date: 2023-12-31T14:31:37.393Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:31:34.332Z
---

# Processing DPM Backup Jobs Sequentially

If the SAN does not support a hardware VSS provider, you can configure a policy for DPM to use the MS VSS Software Provider and thereby process backup jobs one after another instead of attempting to write simultaneously.  
  
Source:

```
<a class="external free" href="http://technet.microsoft.com/en-us/library/ff634192.aspx" rel="nofollow">http://technet.microsoft.com/en-us/library/ff634192.aspx</a> (DPM 2010)
<a class="external free" href="http://technet.microsoft.com/de-de/library/hh757922.aspx" rel="nofollow">http://technet.microsoft.com/de-de/library/hh757922.aspx</a> (DPM 2012)
```