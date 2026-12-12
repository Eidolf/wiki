---
title: hyper-v-clusterlaufwerk-verkleinern
description: 
published: true
date: 2023-12-31T14:34:30.382Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:34:27.347Z
---

# Shrink Hyper-V Cluster Disk

<div class="vector-body" id="bkmrk-vm-herunterfahren-%28-"><div class="mw-body-content mw-content-ltr" dir="ltr" id="bkmrk-vm-herunterfahren-%28--1" lang="en"><div class="mw-parser-output">1. Shut down VM (OFF)
2. Cluster Management: Take cluster disk offline
3. Cluster Management: Delete disk (this detaches the disk in Hyper-V Manager)
4. Disk Management: Bring disk online with a drive letter
5. Back up VHD
6. Attach machine to new LUN

</div></div></div>
