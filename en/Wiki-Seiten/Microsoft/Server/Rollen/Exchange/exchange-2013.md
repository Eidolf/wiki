---
title: Exchange 2013
description: 
published: true
date: 2025-10-24T15:43:51.023Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:32:49.402Z
---

# ECP

## Maximum Number of Displayed Organizational Units for a New Mailbox

Since ECP is displayed on the web starting with 2013, there is a web.config setting that limits displayed Organizational Units (OUs) to 500 objects by default.  
It is possible to increase this value to display larger environments in the ECP. The setting is applied per server.

### Solution:

1. Retrieve exact count: `(Get-OrganizationalUnit -ResultSize unlimited).count`
2. Open Exchange program path to the ECP folder, e.g.: `C:\Program Files\Microsoft\Exchange Server\V15\ClientAccess\ecp`
3. Open **web.config** and insert the value from **step 4** above **&lt;/appSettings&gt;**
4. `<!-- allows the OU picker when placing a new mailbox in its designated organizational unit to retrieve all OUs - default value is 500 -->`
5. Restart the IIS application pool **MSExchangeECPAppPool**

### Source:

https://support.microsoft.com/de-de/help/3038717/exchange-server-doesn-t-display-all-ous-when-it-creates-a-new-mailbox

# Outlook Web App

## S/MIME

Starting with Exchange 2013 SP1 (CU4), the ability to sign and encrypt emails is available again. Initial configuration is done via Exchange PowerShell commands:

1. Set-SmimeConfig -OWAAllowUserChoiceOfSigningCertificate $true -OWACRLRetrievalTimeout 10000 -OWAEncryptionAlgorithms 6602:128
2. Get-ChildItem –Path "Cert:\\LocalMachine\\CA\\RootZert-Thumprint/Fingerabdruck"| Export-Certificate -Type SST -FilePath C:\\Zertifikate\\Root.CA.sst
3. Set-SmimeConfig -SMIMECertificateIssuingCA (Get-Content C:\\Zertifikate\\Root.CA.sst -Encoding Byte)
4. Open an email in OWA and enable S/MIME under the advanced message options
5. Install the S/MIME MSI, which is prompted after enabling it for the first time

### Source:

https://technet.microsoft.com/de-de/library/dn554259(v=exchg.150).aspx