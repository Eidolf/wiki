---
title: SCCM Client Errors
description: 
published: true
date: 2023-12-31T13:34:45.309Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:34:42.107Z
---

# SCCM Client Errors

# <span class="mw-headline" id="bkmrk-sccm-client-findet-k-1">SCCM client cannot find a boot file</span>

When the client is started, the PXE copyright message appears, then DHCP, and then **PXE-E53: No Boot File Recived**

## <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://www.bootix.de/support/problems_solutions/pxe_e53_no_boot_filename_received.html" rel="nofollow">http://www.bootix.de/support/problems_solutions/pxe_e53_no_boot_filename_received.html</a>
```

# <span class="mw-headline" id="bkmrk-sccm-client-findet-t-1">SCCM client can no longer find TFTP</span>

When the client is started, the error message **PXE-T01: File not found** appears immediately.  
If everything else is configured correctly (the advertisement also has a task sequence that includes an installation package), the following link in the source may help.

## <span class="mw-headline" id="bkmrk-quelle%3A-3">Source:</span>

```
http://social.technet.microsoft.com/Forums/en-CA/configmgrosd/thread/90308be3-81bc-462b-a014-a10e48452354
```

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-sccm-client-l%C3%A4uft-in-1">SCCM client enters recovery, aborts, and reboots</span>

The SCCM client enters recovery, but aborts after a short time and restarts. Afterwards, the message appears stating that no boot image is available. During the brief recovery phase, the following message is displayed in the SCCM log.

```
OSD Deployment : 
TSMBOOTSTRAP.exe – Corrupt FILE : 
The file or directory C:\_SMSTaskSequence is corrupt ad unreadable. Please run the CHKDSK utility.
```

## <span id="bkmrk--1"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A-1">Solution:</span>

Use **Diskpart** to delete all existing partitions and create a small new one.

## <span class="mw-headline" id="bkmrk-weitere-info%3A-1">More info:</span>

The folder **C:\\\_SMSTaskSequence** has already been written to the partition, but it is corrupted, e.g. due to powering off during startup. Permissions are now missing to overwrite this folder on the partition.

## <span class="mw-headline" id="bkmrk-quelle%3A-5">Source:</span>

```
<a class="external free" href="http://scug.be/blogs/sccm/archive/2010/12/14/osd-deployment-tsmbootstrap-exe-corrupt-file-the-file-or-directory-c-smstasksequence-is-corrupt-ad-unreadable-please-run-the-chkdsk-utility.aspx" rel="nofollow">http://scug.be/blogs/sccm/archive/2010/12/14/osd-deployment-tsmbootstrap-exe-corrupt-file-the-file-or-directory-c-smstasksequence-is-corrupt-ad-unreadable-please-run-the-chkdsk-utility.aspx</a>
```
