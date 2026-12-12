---
title: neues-exchange-zertifikat
description: 
published: true
date: 2025-05-05T13:26:11.455Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:33:36.155Z
---

# New Exchange Certificate

# Create:

Command for a new request to be submitted to a certificate authority (all on one line):

```
New-ExchangeCertificate -generaterequest `
-subjectname "dc=com,dc=contoso,c=DE,o=Contoso-Corporation,cn=exchange.contoso.com" `
-IncludeAcceptedDomains `
-IncludeAutoDiscover `
-privatekeyexportable $true `
-domainname CAS01,CAS01.exchange.corp.constoso.com,exchange.contoso.com, autodiscover.contoso.com `
-path c:\certrequest_cas01.txt
```

# Import:

`
Import-ExchangeCertificate -path c:\<certificate_file_name>.cer -friendlyname "Contoso CAS01"
`

The **friendlyname** does not have to be specified.

# Source:

http://msexchangefaq.de/howto/e2k7ssl.htm
http://technet.microsoft.com/en-us/library/aa995942.aspx
