---
title: exchange-2010
description: 
published: true
date: 2023-12-31T13:32:47.898Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:32:44.581Z
---

# Exchange 2010

## <span class="mw-headline" id="bkmrk-autodiscover-1">Autodiscover</span>

[Autodiscover Exchange 2010](https://wiki.eidolf.de/index.php/Autodiscover_Exchange_2010 "Autodiscover Exchange 2010")

## <span class="mw-headline" id="bkmrk-forfront-protection--1">Forfront Protection for Exchange</span>

[Cloudmark Antispam no update](https://wiki.eidolf.de/index.php/Cloudmark_Antispam_keine_Aktualisierung "Cloudmark Antispam keine Aktualisierung")

## <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-exchange-de%2Faktivier-1">Exchange Disabling/Enabling Mailboxes</span>

### <span class="mw-headline" id="bkmrk-schnelles-wiederverb-1">Quick Reconnection of a Disabled Mailbox</span>

#### <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://russburden.wordpress.com/2012/08/21/exchange-2010-disable-and-connect-mailboxes/" rel="nofollow">http://russburden.wordpress.com/2012/08/21/exchange-2010-disable-and-connect-mailboxes/</a>
```

## <span class="mw-headline" id="bkmrk-exchange-deinstallat-1">Exchange Uninstallation</span>

### <span id="bkmrk--1"></span><span class="mw-headline" id="bkmrk-deinstallation-des-l-1">Uninstalling the Last Server in a Domain</span>

In case an Exchange Server is the last one in the domain and the discovery/arbitration mailboxes are no longer needed, the following commands must be run to ensure a smooth uninstallation.

```
Get-Mailbox -Arbitration | Disable-Mailbox -Arbitration
```

The first command only removes the mailboxes, not the associated accounts; afterwards, the following command is used to delete the AD accounts.

```
Get-Mailbox -Arbitration | Remove-Mailbox -Arbitration -RemoveLastArbitrationMailboxAllowed
```

#### <span class="mw-headline" id="bkmrk-quelle%3A-3">Source:</span>

```
<a class="external free" href="http://therealshrimp.blogspot.de/2010/03/clean-removal-of-first-exchange-2010.html" rel="nofollow">http://therealshrimp.blogspot.de/2010/03/clean-removal-of-first-exchange-2010.html</a>
```