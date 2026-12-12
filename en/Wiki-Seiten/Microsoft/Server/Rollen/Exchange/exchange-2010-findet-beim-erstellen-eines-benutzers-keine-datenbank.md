---
title: exchange-2010-findet-beim-erstellen-eines-benutzers-keine-datenbank
description: 
published: true
date: 2023-12-31T14:32:52.638Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:32:49.417Z
---

# Exchange 2010 Cannot Find a Database When Creating a User

# <span class="mw-headline" id="bkmrk-fehlermeldung%3A">Error message:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Exchange_2010_Findet_beim_erstellen_eines_Benutzers_keine_Datenbank&action=edit&section=1 "Edit section: Error message:")<span class="mw-editsection-bracket">\]</span></span>

```
Error:
Load balancing failed to find a valid mailbox database.
```

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A">Solution:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Exchange_2010_Findet_beim_erstellen_eines_Benutzers_keine_Datenbank&action=edit&section=2 "Edit section: Solution:")<span class="mw-editsection-bracket">\]</span></span>

The database has been excluded from provisioning and should be made automatically available again.

## <span class="mw-headline" id="bkmrk-befehl-zum-testen%3A">Command to test:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Exchange_2010_Findet_beim_erstellen_eines_Benutzers_keine_Datenbank&action=edit&section=3 "Edit section: Command to test:")<span class="mw-editsection-bracket">\]</span></span>

```
Get-MailboxDatabase | fl isexcludedfromprovisioning,issuspendedfromprovisioning
```

If there are multiple databases, optionally specify the one to search for

```
Get-MailboxDatabase -identity "Datenbankname" | fl isexcludedfromprovisioning,issuspendedfromprovisioning 
```

## <span class="mw-headline" id="bkmrk-befehl-zum-aktiviere-1">Command to enable:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Exchange_2010_Findet_beim_erstellen_eines_Benutzers_keine_Datenbank&action=edit&section=4 "Edit section: Command to enable:")<span class="mw-editsection-bracket">\]</span></span>

```
Set-MailboxDatabase <database name> -IsExcludedFromProvisioning $False
```

# <span class="mw-headline" id="bkmrk-andere-ursachen%3A">Other causes:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Exchange_2010_Findet_beim_erstellen_eines_Benutzers_keine_Datenbank&action=edit&section=5 "Edit section: Other causes:")<span class="mw-editsection-bracket">\]</span></span>

<div class="vector-body" id="bkmrk-mailboxdatenbank-ist"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Mailbox database is not mounted
2. Exchange Mailbox role is not installed

</div></div></div># <span class="mw-headline" id="bkmrk-quelle%3A">Source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Exchange_2010_Findet_beim_erstellen_eines_Benutzers_keine_Datenbank&action=edit&section=6 "Edit section: Source:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="http://www.johnmen.com/index.php?id=55" rel="nofollow">http://www.johnmen.com/index.php?id=55</a>
```
