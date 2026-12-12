---
title: Exchange Edge Errors
description: 
published: true
date: 2023-12-31T14:33:27.566Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:33:24.383Z
---

# Exchange Edge Errors

# <span class="mw-headline" id="bkmrk-nachrichten-werden-n-1">Messages Are No Longer Received</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Edge_Fehler&action=edit&section=1 "Edit section: Messages Are No Longer Received")<span class="mw-editsection-bracket">\]</span></span>

## <span class="mw-headline" id="bkmrk-speicherplatz-proble-1">Disk Space Issues</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Edge_Fehler&action=edit&section=2 "Edit section: Disk Space Issues")<span class="mw-editsection-bracket">\]</span></span>

There is insufficient disk space; &lt;=4GB can cause problems.

## <span class="mw-headline" id="bkmrk-zertifikatsprobleme">Certificate Issues</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Edge_Fehler&action=edit&section=3 "Edit section: Certificate Issues")<span class="mw-editsection-bracket">\]</span></span>

The Exchange certificate was changed or has expired and the Edge server must be re-introduced to Exchange.  
Prerequisite: the Exchange certificate has been renewed --&gt; [Renew Exchange Certificate](https://wiki.eidolf.de/index.php/Exchange_Zertifikat_erneuern "Exchange Zertifikat erneuern")  
In the Edge server PowerShell

```
New-EdgeSubscription -Filename "c:\subscription.xml"
```

  
Then back on the Exchange server

<div class="vector-body" id="bkmrk-die-erstellte-%22subsc"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Copy the created "subscription.xml" locally
2. Open the Exchange Management Console and set up a new Edge subscription. Do not delete the existing one, so that all Send/Receive connectors remain intact.

</div></div></div>*Organization Configuration -&gt; Hub Transport -&gt; New Edge Subscription...* --&gt; select subscription.xml and select "Automatically create a Send Connector".

<div class="vector-body" id="bkmrk-wenn-eine-fehlermeld"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. If an error message appears stating that the time is not synchronized, adjust the clocks between Exchange and the Edge server
2. After that, a warning appears that a certain port needs to be opened

</div></div></div>Trigger a synchronization in the Edge server PowerShell

```
Start-EdgeSynchronization
```

  
Then let the queue drain, or trigger it manually if necessary  
  
Source:

```
<a class="external free" href="http://www.bunkerhollow.com/blogs/matt/archive/2009/06/11/exchange-2007-edge-queue-4-7-5-certificate-validation-failure.aspx" rel="nofollow">http://www.bunkerhollow.com/blogs/matt/archive/2009/06/11/exchange-2007-edge-queue-4-7-5-certificate-validation-failure.aspx</a>
```