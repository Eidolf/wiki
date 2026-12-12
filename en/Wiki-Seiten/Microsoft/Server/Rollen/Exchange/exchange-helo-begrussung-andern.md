---
title: exchange-helo-begrussung-andern
description: 
published: true
date: 2023-12-31T13:33:16.215Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:33:13.123Z
---

# Change Exchange HELO Greeting

To change the server response, the following command must be entered in the Exchange Shell:

```
Set-ReceiveConnector –identity “ServerConnectorname” –Banner “220 mail.domainame.com”
```

The **Serverconnectorname** is usually **"Default Frontend ExchangeNetBiosName"**  
The number **"220"** is RFC compliant.
