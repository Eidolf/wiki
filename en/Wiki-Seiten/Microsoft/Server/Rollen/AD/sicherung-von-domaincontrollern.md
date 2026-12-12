---
title: backing-up-domain-controllers
description: 
published: true
date: 2023-12-31T14:30:42.996Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:30:39.797Z
---

# Backing Up Domain Controllers

When running multiple domain controllers, it is not recommended to back up only the virtual hard disk, because the backup status is not communicated to AD and a USN (Update Sequence Number) rollback situation can therefore occur during a restore, meaning old/incorrect data gets synchronized.

# <span class="mw-headline" id="bkmrk-quellen%3A">Sources:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Sicherung_von_Domaincontrollern&action=edit&section=1 "Edit section: Sources:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="http://www.altaro.com/hyper-v/how-to-back-up-and-restore-domain-controllers-virtualized-on-hyper-v/" rel="nofollow">http://www.altaro.com/hyper-v/how-to-back-up-and-restore-domain-controllers-virtualized-on-hyper-v/</a>
<a class="external free" href="http://social.technet.microsoft.com/Forums/en-US/dpmhypervbackup/thread/ae13f97d-4ffe-4210-b29c-7f2aa85cd022" rel="nofollow">http://social.technet.microsoft.com/Forums/en-US/dpmhypervbackup/thread/ae13f97d-4ffe-4210-b29c-7f2aa85cd022</a>
<a class="external free" href="http://blogs.technet.com/b/askds/archive/2011/04/21/disk-image-backups-and-multi-master-databases-or-how-to-avoid-early-retirement.aspx" rel="nofollow">http://blogs.technet.com/b/askds/archive/2011/04/21/disk-image-backups-and-multi-master-databases-or-how-to-avoid-early-retirement.aspx</a>
```
