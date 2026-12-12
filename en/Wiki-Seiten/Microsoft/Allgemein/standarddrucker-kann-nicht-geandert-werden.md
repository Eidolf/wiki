---
title: Default Printer Cannot Be Changed
description: 
published: true
date: 2023-12-31T14:29:07.718Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:29:04.725Z
---

# Default Printer Cannot Be Changed

Under the following registry entries, check the permission level of the logged-in user; they need "Full Control" on the `Windows` key.

```
HKEY_CURRENT_USER\Software\Microsoft\Windows NT\CurrentVersion\Devices
"%printername%"="winspool,Ne00:"
"%printername%"="winspool,Ne01:"

HKEY_CURRENT_USER\Software\Microsoft\Windows NT\CurrentVersion\Windows
"Device"="%printername%,winspool,Ne01:"
```

Otherwise, all available printers must be listed under the `Devices` key, for example:

```
Canon Drucker 1 = winspool,Ne00:
Canon Drucker 2 = winspool,Ne01:
Samsung Drucker 1 = winspool,Ne02:
```

# <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://forums.citrix.com/message.jspa?messageID=1432761" rel="nofollow">http://forums.citrix.com/message.jspa?messageID=1432761</a>
```