---
title: Disconnect Exchange Mailbox
description: 
published: true
date: 2023-12-31T14:33:51.871Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:33:48.757Z
---

# Disconnect Exchange Mailbox

The mailbox must first be disabled, but does not immediately appear under disconnected mailboxes. So either wait or run the following command.

```
Clean-MailboxDatabase MyMailboxDatabase*

*MyMailboxDatabase: Muss durch den eigenen Postfachspeicher ersetzt werden
```

  
  
Source:

```
<a class="external free" href="http://blog.port389.de/?p=913" rel="nofollow">http://blog.port389.de/?p=913</a>
```