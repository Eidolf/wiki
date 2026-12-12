---
title: remote-app-log-off-instead-of-disconnect-on-close
description: 
published: true
date: 2023-12-31T14:35:25.828Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:35:22.687Z
---

# Log Off RemoteApp Instead of Disconnecting When Closing the Application

By default, when closing a RemoteApp, the connection is disconnected after approx. 15 - 20 sec rather than logged off. This can be changed with the following (local) Group Policy entry.

```
Computer Configuration\Administrative Templates\Windows Components\Remote Desktop Services\
Remote Desktop Session Host\Session Time Limits\Set time limit for logoff of RemoteApp sessions
```

The time entered here is added to the 15-20 sec and a logoff occurs.

# <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://support.microsoft.com/kb/2287493/en-us" rel="nofollow">http://support.microsoft.com/kb/2287493/en-us</a>
```
