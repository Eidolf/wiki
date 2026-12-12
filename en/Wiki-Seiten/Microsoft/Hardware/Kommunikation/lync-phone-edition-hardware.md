---
title: Lync Phone Edition Hardware
description: 
published: true
date: 2023-12-31T13:30:10.674Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:30:07.703Z
---

# Lync Phone Edition Hardware

# <span class="mw-headline" id="bkmrk-polycom-1">Polycom</span>

## <span class="mw-headline" id="bkmrk-remote-access-log-1">Remote Access Log</span>

<div class="vector-body" id="bkmrk-am-telefon-selbst-da"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. Enable the **Remote Access Log** on the phone itself.
2. Access the IP address via an FTP connection using IE `<a class="external free" href="ftp://xxx.xxx.xxx.xxx/" rel="nofollow">ftp://xxx.xxx.xxx.xxx</a>` or use an FTP client.
3. Download the file `system.clg1` (the name may vary).
4. To convert it into a readable format, use **ReadLog** &gt; [Download here](https://info.eidolf.de/speicher_eidolf/public/readlog)
5. Extract **ReadLog.zip** into a folder together with **system.clg1**.
6. Open a CMD window, change to the path containing both files, and run `readlog.exe "system1.clg1" "system1.txt"`.
7. The new **system1.txt** file can be read and analyzed with a text editor.

</div></div></div>### <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="https://jackstromberg.com/2013/09/how-do-i-analyze-log-files-off-polycom-phones/" rel="nofollow">https://jackstromberg.com/2013/09/how-do-i-analyze-log-files-off-polycom-phones/</a>
```