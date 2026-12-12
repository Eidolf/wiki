---
title: time-synchronization
description: 
published: true
date: 2023-12-31T14:29:50.010Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:29:46.757Z
---

# Time Synchronization

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-regeintrag-f%C3%BCr-w32ti-1">Registry Entry for w32time</span>

```
HKEY_LOCAL_MACHINE\ SYSTEM\ CurrentControlSet\ Services\ W32Time\ Parameters
```

<div class="vector-body" id="bkmrk-parameter-wertname-%C2%A0"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output"><table border="1" class="wikitable"><caption>Parameters</caption><tbody><tr><th>Value Name</th><th> </th><th>Data Type</th><th> </th><th>Description !</th></tr><tr><td>Type</td><td> </td><td>REG\_SZ</td><td> </td><td>Used to control how a computer synchronizes. Nt5DS = Synchronization according to domain hierarchy (default)

NTP = Synchronization from a manually configured source

NoSync = No time synchronization

With the value "Nt5DS", a manually configured source cannot be used.

</td></tr></tbody></table>

</div></div></div>## <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://www.winfaq.de/faq_html/Content/tip1500/onlinefaq.php?h=tip1749.htm" rel="nofollow">http://www.winfaq.de/faq_html/Content/tip1500/onlinefaq.php?h=tip1749.htm</a>
```

# <span class="mw-headline" id="bkmrk-pdc-zeitgeber-manuel-1">Manually Configure PDC Time Source</span>

To manually assign a time source to a PDC, enter the following:

```
w32tm /config /manualpeerlist:peers /syncfromflags:manual /reliable:yes /update
```

## <span class="mw-headline" id="bkmrk-quelle%3A-3">Source:</span>

```
<a class="external free" href="http://technet.microsoft.com/en-us/library/cc786897(WS.10).aspx" rel="nofollow">http://technet.microsoft.com/en-us/library/cc786897(WS.10).aspx</a>
<a class="external free" href="http://technet.microsoft.com/en-us/library/cc773013(WS.10).aspx" rel="nofollow">http://technet.microsoft.com/en-us/library/cc773013(WS.10).aspx</a>
```
