---
title: TMG Errors
description: 
published: true
date: 2023-12-31T14:36:24.035Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:36:20.991Z
---

# TMG Errors

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-tmg-konsole-zeigt-na-1">TMG Console Shows a Script Error After Opening</span>

After installing IE9, the following error is displayed after opening the TMG console:

<div class="vector-body" id="bkmrk-%E2%80%9Cin-dem-skript-auf-d"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">- “An error has occurred in the script on this page – Invalid argument ……” (German: “In dem Skript auf dieser Seite ist ein Fehler aufgetreten – Ungültiges Argutment ……”)

</div></div></div>## <span class="mw-headline" id="bkmrk-fehlerbehebung-1">Resolution</span>

<div class="vector-body" id="bkmrk-folgende-datei-im-ed"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. Open the following file in an editor: <dl><dd>C:\\Program Files\\Microsoft Forefront Threat Management Gateway\\UI\_HTMLs\\TabsHandler\\TabsHandler.htc</dd></dl>
2. Comment out the 3 lines containing "paddingTop" by adding `//` at the beginning of each line

</div></div></div>## <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://www.windows-faq.de/2011/07/08/fehlermeldung-tmg-2010-ie9-installation/" rel="nofollow">http://www.windows-faq.de/2011/07/08/fehlermeldung-tmg-2010-ie9-installation/</a>
```