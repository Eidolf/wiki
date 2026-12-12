---
title: microsoft-deployment-toolkit
description: 
published: true
date: 2023-12-31T13:34:02.747Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:33:59.361Z
---

# Microsoft Deployment Toolkit

# <span class="mw-headline" id="bkmrk-fehler-1">Errors</span>

## <span class="mw-headline" id="bkmrk-arbeitsspeicher-zu-g-1">Insufficient Memory</span>

If the following error occurs immediately after the task sequence  
`-2147467259 0x800705af`  
it is most likely the memory of the virtual machine; in my opinion, at least **1024MB** is required as minimum dynamic memory for Server 2016.
