---
title: Exchange Certificates
description: 
published: true
date: 2024-06-03T10:14:52.791Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:34:02.899Z
---

# Exchange Certificates

## Issue Exchange Certificates
[Renew Exchange Certificate](/en/Wiki-Seiten/Microsoft/Server/Rollen/Exchange/exchange-zertifikat-erneuern)
[New Exchange Certificate](/en/Wiki-Seiten/Microsoft/Server/Rollen/Exchange/neues-exchange-zertifikat)

## Assign a Service to an Exchange Certificate

To assign a specific service to an Exchange certificate, e.g. IIS for OWA and ActiveSync, enter the following command.

`Enable-ExchangeCertificate -Thumbprint <String> -Services "None, IMAP, POP, UM, IIS, SMTP"`

### Source:

http://technet.microsoft.com/de-de/library/aa997231.aspx

## Exchange Certificate with Multiple Included Hostnames

### Source:

http://technet.microsoft.com/en-us/library/aa995942.aspx