---
title: Windows CA
description: 
published: true
date: 2025-10-20T14:30:48.057Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:31:50.407Z
---

# Setup

## Server Core

> **A warning!** After working with a Server Core Root CA for an extended period, I would advise against such an installation; the Root CA should at least include the GUI, and preferably the Sub CA as well.
{.is-warning}


1. Basic installation and settings of a Server Core installation  
[Windows-Server-Core](/en/Wiki-Seiten/Microsoft/Server/windows-server-core)
2. Install and set up the Root Certification Authority
[root-ca-installieren](/en/Wiki-Seiten/Microsoft/Server/Rollen/CA/root-ca-installieren)
3. Further configurations and settings  
[root-ca-konfigurieren](/en/Wiki-Seiten/Microsoft/Server/Rollen/CA/root-ca-konfigurieren)
4. Install and configure the Enterprise CA (Sub CA)
[enterprise-ca-installieren](/en/Wiki-Seiten/Microsoft/Server/Rollen/CA/enterprise-ca-installieren)
[enterprise-ca-konfigurieren](/en/Wiki-Seiten/Microsoft/Server/Rollen/CA/enterprise-ca-konfigurieren)

# Standard Tasks

## Renew Sub CA Certificate

### In a Server Core Environment

One of the reasons I added a warning for Server Core installations is the cumbersome way of renewing the Sub CA certificate.  
Unfortunately, important options are hidden in the remote MMC, and furthermore it is not easy to pass permissions.  
Permissions are the next important point: to easily establish a remote connection to the Root CA with certsrv.msc (required for issuing), the password of the local admin on the Root CA should be the same as the local admin on the remote client.

1. Establish a shell connection to the Sub CA
2. Run the command `certutil.exe -renewcert`; this also rotates the private key. If an error appears here, an attempt may already have been started. In that case, you can overwrite the existing request with `certutil.exe -renewcert -f`.
![SubCARenewCert001.png](/media/SubCARenewCert001.png)
3. Since no connection to the Root CA can be established, you will have to click Cancel at the end and submit the request file manually to the Root CA. The request file is located on the Sub CA directly under C:\\
4. Connect to the Root CA using certsrv.msc (as mentioned, pay attention to the local administrator password).
5. Right-click the Root CA connection point &gt; All Tasks &gt; Submit new request
![SubCARenewCert002.png](/media/SubCARenewCert002.png)
6. Select the request file
![SubCARenewCert003.png](/media/SubCARenewCert003.png)
7. Under Pending Requests, right-click the request > All Tasks > Issue
![SubCARenewCert004.png](/media/SubCARenewCert004.png)
8. Under Issued Certificates, export the new certificate by double-clicking the certificate > Details > Copy to File > .p7b export including all certificates
![install-enterprise-ca_027.png](/media/install-enterprise-ca_027.png)
9. Establish a shell connection to the Sub CA
10. Install the certificate using the command `certutil -installcert c:\CertDateiName.p7b`.
![install-enterprise-ca_042-01.png](/media/install-enterprise-ca_042-01.png)
11. Restart the Certsrv service

# Advanced Task

## Create SAN Certificate

### IIS Wizard (certsrv)

Under the Attributes field, enter SAN:DNS=SAN.FQDN.  
Each additional entry is separated by an ampersand "&amp;"

Example:

`
SAN:DNS=eins.domain.de & DNS=zwei.domain.de
`

# Settings

## Upgrade Existing SHA1 CA to SHA256

1. Open CMD
2. `certutil -setreg ca\csp\CNGHashAlgorithm SHA256`
3. Restart the CA service
4. Verify the properties of the CA
5. Renew the CA certificate

### Source:

https://www.frankysweb.de/migration-stammzertifizierungsstelle-sha1-zu-sha256-hashalgorithmus/

## Certificate Cannot Be Selected Under "Certificate Template to Issue"

Solution:

1. Open ADSI Edit
2. Navigate to `CN=Configuration | CN=Services | CN=Public Key Services | CN=Enrollment Services`
3. Open the properties of the certification authority where the templates cannot be selected
4. Change the **flag** attribute from **2** to **10**
5. Restart the service of the affected CA

### Source:

https://serverfault.com/questions/320565/certificate-template-missing-from-certificate-template-to-issue
