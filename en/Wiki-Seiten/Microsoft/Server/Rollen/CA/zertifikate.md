---
title: zertifikate
description: 
published: true
date: 2023-12-31T13:31:58.021Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:31:55.001Z
---

# Certificates

# <span class="mw-headline" id="bkmrk-erweiterte-vorg%C3%A4nge-1">Advanced Operations</span>

## <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-privaten-schl%C3%BCssel-w-1">Restore Private Key</span>

Problem:

A CSR (Certificate Signing Request) was created with Exchange or IIS. Checking the option to make the private key exportable was forgotten, so there is no ".key" file.

The CSR is submitted to a public certificate authority, which subsequently sends back the certificate.

To create a certificate including the private key, you need the issued certificate, a key file, and possibly an intermediate CA (see OpenSSL above).

The problem is that there is no key file to create it with.

Even if you import the certificate on the original server that created the CSR, the private key is not recognized/linked.

  
Solution:

1. Import the certificate on the original server where the CSR was created.
2. Open the certificate and copy the serial number.
3. Open a CMD and enter this command ```
    certutil -repairstore my "SerialNumber"
    ```
