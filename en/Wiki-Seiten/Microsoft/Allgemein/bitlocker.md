---
title: bitlocker
description: 
published: true
date: 2023-12-31T13:28:38.530Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:28:35.326Z
---

# BitLocker

# <span class="mw-headline" id="bkmrk-pin-abfrage-aktivier-1">Enable PIN Prompt:</span>

<div class="vector-body" id="bkmrk-die-lokale-gruppenri"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Open the Local Group Policy Editor `gpedit.msc`
2. Navigate to the following path `Computer Configuration / Administrative Templates / Windows Components / BitLocker Drive Encryption / Operating System Drives`
3. Change the following entry `Require additional authentication at startup`
4. Uncheck "Allow BitLocker without a compatible TPM"
5. Set the option `Allow startup PIN with TPM`
6. Restart the computer
7. Open BitLocker Management
8. Set the PIN

</div></div></div>## <span class="mw-headline" id="bkmrk-hinweise-1">Notes</span>

The default length is 4 characters, but can be increased via the policy "Configure minimum PIN length for startup". If an option is set to required, it may cause a conflict and prevent you from setting options.

## <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="https://www.tecchannel.de/a/zusaetzliche-pin-abfrage-fuer-bitlocker-beim-windows-start-einrichten,3277851" rel="nofollow">https://www.tecchannel.de/a/zusaetzliche-pin-abfrage-fuer-bitlocker-beim-windows-start-einrichten,3277851</a>
```

# <span class="mw-headline" id="bkmrk-abfrage-des-aktuelle-1">Querying the Current Identifier</span>

Sometimes a drive has been re-encrypted multiple times and in the end you no longer know which recovery key is current.  
With the following **CMD/PowerShell** command you can display the ID and the associated recovery password (if unlocked).  
`manage-bde -protectors -get c:` (per drive)

## <span class="mw-headline" id="bkmrk-quelle%3A-3">Source:</span>

```
<a class="external free" href="https://answers.microsoft.com/en-us/windows/forum/all/where-to-find-the-identifier-value-displayed-on-my/78cb5f06-aa73-463e-8f61-a21330f3df3f" rel="nofollow">https://answers.microsoft.com/en-us/windows/forum/all/where-to-find-the-identifier-value-displayed-on-my/78cb5f06-aa73-463e-8f61-a21330f3df3f</a>
```
