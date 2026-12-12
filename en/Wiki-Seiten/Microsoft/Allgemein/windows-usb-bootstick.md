---
title: Windows USB Bootable Stick
description: 
published: true
date: 2023-12-31T13:29:39.481Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:29:36.410Z
---

# Windows USB Bootable Stick

<div class="vector-body" id="bkmrk-usb-stick-mit-8gb-ei"><div class="mw-body-content mw-content-ltr" dir="ltr" id="bkmrk-usb-stick-mit-8gb-ei-1" lang="en"><div class="mw-parser-output">1. Plug in an 8GB USB stick
2. Open CMD as Administrator
3. Enter `diskpart`
4. Enter `list disk`
5. Select the USB stick with `select disk <strong>Number-of-USB-Stick</strong>`
6. Clean the USB stick with `clean`
7. Create a bootable partition with `create Partition Primary`
8. Select the created partition `select Partition 1`
9. Set it active `active`
10. Format the partition `Format fs=fat32 quick`
11. Assign a drive letter to the USB stick with `assign`
12. Finally, simply copy all files from the desired Windows ISO over to the USB stick
13. Since FAT32 has a maximum file size of 4GB which prevents creating large Install.wim files, the problem can be worked around in the following two ways. 
    1. The easy way is to create the bootable media with the following tool [Rufus](https://rufus.akeo.ie/)
    2. Follow Option 2 at the following [link](http://blogs.technet.com/b/askcore/archive/2013/03/20/creating-bootable-usb-drive-for-uefi-computers.aspx).

</div></div></div>
