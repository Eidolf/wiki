---
title: Exchange Errors
description: 
published: true
date: 2025-10-24T15:38:23.135Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:33:33.862Z
---

# Exchange General

## Web Services No Longer Work

When accessing an OWA page or the ActiveSync page, a "Error 500" is displayed in the browser. This can have several causes.

- Under ( Application Pool → Right-click → Set Application Pool Defaults ), 32-bit mode may have been enabled

Source:
http://www.administrator.de/index.php?content=139514

# Exchange 2010

## MMC

1. Error: 
```
When connecting to the remote server, the following error occurred: The WS-Management service cannot process the request.
The system load quota of 1000 requests per 2 seconds has been exceeded.
Send future requests at a slower rate, or raise the system quota.
The next request from this user will not be approved for at least -2147483648 milliseconds.
For more information, see the about_Remote_Troubleshooting Help topic.
   + CategoryInfo          : OpenError: (System.Manageme....RemoteRunspace:RemoteRunspace) [], PSRemotingTransportException
   + FullyQualifiedErrorId : PSSessionOpenFailed
``` 
    
Solution:  
Restart the server.

## Delivery Error

Error: External emails and emails from Outlook Web Access are delivered properly to the internal target address. Internally via Outlook, however, the following error message appears:

`
550 5.1.1 RESOLVER.ADR.ExRecipNotFound; not found 
`

Solution:  
Search drive C for " **\*.nk2** " and rename it; this clears the Outlook name cache. Old addresses will no longer be linked to the recipient address.  
A more detailed description can be found in the source link.

Source:

http://fawzi.wordpress.com/2008/04/11/exchange-2007-delivery-has-failed-to-these-recipients-or-distribution-lists/
