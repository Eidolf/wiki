---
title: RemoteApp with Adobe Reader 10
description: 
published: true
date: 2023-12-31T14:35:30.552Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:35:27.404Z
---

# RemoteApp with Adobe Reader 10

# <span class="mw-headline" id="bkmrk-fehlerbeschreibung%3A">Issue Description:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Remote_App_mit_Adobe_Reader_10&action=edit&section=1 "Edit section: Issue Description:")<span class="mw-editsection-bracket">\]</span></span>

Adobe Reader 10 cannot open documents as a RemoteApp; only a gray page or the loading bar is displayed.

# <span class="mw-headline" id="bkmrk-fehlerbehebung%3A">Resolution:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Remote_App_mit_Adobe_Reader_10&action=edit&section=2 "Edit section: Resolution:")<span class="mw-editsection-bracket">\]</span></span>

In Adobe Reader, under Edit &gt; Preferences &gt; General, uncheck "Enable Protected Mode at startup".  
A global disable method can be found at the source link.

# <span class="mw-headline" id="bkmrk-quelle%3A">Source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Remote_App_mit_Adobe_Reader_10&action=edit&section=3 "Edit section: Source:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="http://www.faq-o-matic.net/2010/11/23/terminalserver-den-protected-mode-des-adobe-reader-x-abschalten/" rel="nofollow">http://www.faq-o-matic.net/2010/11/23/terminalserver-den-protected-mode-des-adobe-reader-x-abschalten/</a>
```