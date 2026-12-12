---
title: View Exchange Mailbox Size
description: 
published: true
date: 2023-12-31T14:33:56.438Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:33:53.414Z
---

# View Exchange Mailbox Size

Enter command

```
Get-MailboxStatistics -server "servername" | sort $_.TotalItemSize | FT DisplayName,TotalItemSize
```
