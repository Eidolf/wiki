---
title: change-exchange-client-throttling
description: 
published: true
date: 2023-12-31T14:33:18.272Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:33:15.109Z
---

# Change Exchange Client Throttling

# <span class="mw-headline" id="bkmrk-anzeigen-der-policys-1">Viewing Policies</span>

## <span class="mw-headline" id="bkmrk-anzeigen-aller-benut-1">View all users and their current Throttling Policy</span>

```
Get-Mailbox | fl throttlingpolicy, identity
```

## <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-anzeigen-der-throttl-1">View the Throttling Policy for a specific user</span>

```
Get-Mailbox -identity username | fl throttlingpolicy
```

# <span class="mw-headline" id="bkmrk-bearbeiten-von-polic-1">Editing Policies</span>

## <span id="bkmrk--1"></span><span class="mw-headline" id="bkmrk-hinzuf%C3%BCgen-einer-neu-1">Adding a new Throttling Policy</span>

```
New-ThrottlingPolicy -Name ClientThrottlingPolicy2 -Option1 80 -Option2 $null;
```

## <span id="bkmrk--2"></span><span class="mw-headline" id="bkmrk-l%C3%B6schen-einer-thrott-1">Deleting a Throttling Policy</span>

```
Remove-ThrottlingPolicy ClientThrttlingPolicy2
```

## <span class="mw-headline" id="bkmrk-neue-throttling-poli-1">Assigning a new Throttling Policy to a user</span>

```
$b = Get-ThrottlingPolicy ClientThrottlingPolicy2;
Set-Mailbox -Identity tonysmith -ThrottlingPolicy $b;
```

## <span class="mw-headline" id="bkmrk-standard-throttling--1">Assigning the default Throttling Policy to a user</span>

```
$policy = Get-ThrottlingPolicy | where-object {$_.IsDefault -eq $true}
Set-Mailbox -Identity tonysmith -ThrottlingPolicy $policy;
```

# <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://technet.microsoft.com/en-us/library/dd298094.aspx" rel="nofollow">http://technet.microsoft.com/en-us/library/dd298094.aspx</a>
<a class="external free" href="http://technet.microsoft.com/en-us/library/dd297964.aspx" rel="nofollow">http://technet.microsoft.com/en-us/library/dd297964.aspx</a>
<a class="external free" href="http://de.help.mailstore.com/E-Mail-Archivierung_von_Microsoft_Exchange_2010#Throttling_in_Exchange_2010_SP1" rel="nofollow">http://de.help.mailstore.com/E-Mail-Archivierung_von_Microsoft_Exchange_2010#Throttling_in_Exchange_2010_SP1</a>
```
