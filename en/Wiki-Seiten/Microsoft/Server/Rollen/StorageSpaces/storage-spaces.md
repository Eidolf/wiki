---
title: Storage Spaces
description: 
published: true
date: 2023-12-31T14:36:13.606Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:36:10.355Z
---

# Storage Spaces

# <span class="mw-headline" id="bkmrk-anlegen-von-virtual--1">Creating a Virtual Disk</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Storage_Spaces&action=edit&section=1 "Edit section: Creating a Virtual Disk")<span class="mw-editsection-bracket">\]</span></span>

Performance issues  
For a 4-disk parity array  
`New-VirtualDisk -FriendlyName "Your Disk Name" -StoragePoolFriendlyName "Your Pool Name" -NumberOfColumns 4 -ProvisioningType Thin -ResiliencySettingName Parity -Interleave 64KB -WriteCacheSize 0GB -size 5TB`

## <span class="mw-headline" id="bkmrk-quelle%3A">Source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Storage_Spaces&action=edit&section=2 "Edit section: Source:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="http://www.windowsnetworking.com/articles-tutorials/windows-server-2012/windows-server-2012-r2-storage-spaces-part1.html" rel="nofollow">http://www.windowsnetworking.com/articles-tutorials/windows-server-2012/windows-server-2012-r2-storage-spaces-part1.html</a>
<a class="external free" href="http://www.windowsnetworking.com/articles-tutorials/windows-server-2012/windows-server-2012-r2-storage-spaces-part2.html" rel="nofollow">http://www.windowsnetworking.com/articles-tutorials/windows-server-2012/windows-server-2012-r2-storage-spaces-part2.html</a>
<a class="external free" href="https://social.technet.microsoft.com/Forums/windowsserver/en-US/64aff15f-2e34-40c6-a873-2e0da5a355d2/parity-storage-space-so-slow-that-its-unusable?forum=winserver8gen" rel="nofollow">https://social.technet.microsoft.com/Forums/windowsserver/en-US/64aff15f-2e34-40c6-a873-2e0da5a355d2/parity-storage-space-so-slow-that-its-unusable?forum=winserver8gen</a>
```

# <span class="mw-headline" id="bkmrk-fehler">Errors</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Storage_Spaces&action=edit&section=3 "Edit section: Errors")<span class="mw-editsection-bracket">\]</span></span>

## <span class="mw-headline" id="bkmrk-speicher-wird-nicht--1">Storage is not recognized properly</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Storage_Spaces&action=edit&section=4 "Edit section: Storage is not recognized properly")<span class="mw-editsection-bracket">\]</span></span>

The problem is that expanded storage is displayed correctly in Windows Disk Management, but applications do not recognize the newly allocated storage and report an error stating that there is not enough free space available. As a second indicator, you also cannot start another expansion of the Storage Space, and this aborts with an error message in Server Manager.

### <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A">Solution:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Storage_Spaces&action=edit&section=5 "Edit section: Solution:")<span class="mw-editsection-bracket">\]</span></span>

With the following command, which only exists in PowerShell and not in the GUI, you can optimize the Storage Space to fix the values for Windows itself. Even more issues may be resolved by this, but in my specific case it helped Veeam backup software fully recognize its datastore.  
Start process:  
`Get-StoragePool "pool-name" | Optimize-StoragePool`  
Check process:  
`Get-StorageJob`

### <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Storage_Spaces&action=edit&section=6 "Edit section: Source:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="https://social.technet.microsoft.com/Forums/en-US/ebe2d0f3-27ac-4e7d-92e9-37fe4feaab52/cant-resize-storage-spaces-virtual-disk?forum=winserverfiles" rel="nofollow">https://social.technet.microsoft.com/Forums/en-US/ebe2d0f3-27ac-4e7d-92e9-37fe4feaab52/cant-resize-storage-spaces-virtual-disk?forum=winserverfiles</a>
```
