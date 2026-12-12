---
title: issue-web-server-certificate-with-windows-ca-and-openssl
description: 
published: true
date: 2023-12-31T13:37:22.137Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:37:18.791Z
---

# Issue Web Server Certificate with Windows CA and OpenSSL

1\. Submit request via [http://WindowsCA/certsrv](http://windowsca/certsrv) and save as "Webserver.req"

2\. Uncheck save request and install the certificate locally.

3\. Export the certificate with the private key as "Webserver.pfx"

4\. Convert the PKCS12 certificate "Webserver.pfx" into a PEM file using OpenSSL

```
openssl pkcs12 -in Webserver.pfx -out Webserver.pem -nodes
```

5\. Open the "Webserver.pem" file with a text editor and copy the hash values of the key and certificate, creating a "Webserver.key" and "Webserver.cer" file respectively.
