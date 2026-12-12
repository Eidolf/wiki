---
title: Hyper-V Hypervisor Service No Longer Runs After Changing Boot Configuration
description: 
published: true
date: 2023-12-31T14:34:44.571Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:34:41.385Z
---

# Hyper-V Hypervisor Service No Longer Runs After Changing Boot Configuration

This problem occurs because there is no Sysprep provider for Hyper-V. Therefore, the HypervisorLaunchType BCD entry is removed from the Boot Configuration Data (BCD) file when you run Sysprep.

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A-1">Solution:</span>

<div class="vector-body" id="bkmrk-%C3%96ffnen-sie-auf-dem-c"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. On the computer where the image is deployed, open a command prompt.
2. At the command prompt, change to the following directory: %Windir%\\System32
3. Enter the following command and press \[ENTER\]:  
    ```
    Bcdedit /set {current} hypervisorlaunchtype auto
    ```
4. Restart the computer.

</div></div></div># <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://support.microsoft.com/kb/954356" rel="nofollow">http://support.microsoft.com/kb/954356</a>
```