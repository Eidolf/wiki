---
title: Windows 11
description: 
published: true
date: 2024-08-01T15:37:45.759Z
tags: 
editor: markdown
dateCreated: 2024-08-01T15:18:21.388Z
---

# Installation
## Installation on old systems
1. Create the registry file **BypassCheck.reg** with the following content
```
Windows Registry Editor Version 5.00

[HKEY_CURRENT_USER\SOFTWARE\Microsoft\PCHC]
"UpgradeEligibility"=dword:00000001

[HKEY_LOCAL_MACHINE\SYSTEM\Setup\LabConfig]
"BypassTPMCheck"=dword:00000001
"BypassSecureBootCheck"=dword:00000001
"BypassRAMCheck"=dword:00000001
"BypassStorageCheck"=dword:00000001
"BypassCPUCheck"=dword:00000001
"BypassDiskCheck"=dword:00000001
```
2. This file will be made available to the installation later, so put it on a USB drive or mount it otherwise
3. Start the Windows 11 installation
4. Click through the wizard until the message appears stating that the computer is not compatible,<br>at this point go back one step to where you select the Windows edition.
5. Press `Shift + F10` to open a CMD window
6. Enter Notepad.exe to open Notepad
7. In Notepad, click File > Open and in the file selection menu, first locate the file and second, after right-clicking,<br>confirm the file with **"Merge"** and install the registry values.
8. Then switch back to the installation window and continue with the installation.

A detailed description is available in the source.
### Source:
https://www.deskmodder.de/wiki/index.php?title=Windows_11_auch_ohne_TPM_und_Secure_Boot_installieren

## In-place upgrade on old systems
1. Download the Windows ISO and mount it on the target system
2. Open a CMD and change to the path of the installation media.
3. Start the setup with the following command<br>`setup.exe /product server`
4. This starts the installation wizard without the compatibility check
### Source:
https://www.deskmodder.de/wiki/index.php?title=Windows_11_auch_ohne_TPM_und_Secure_Boot_installieren
