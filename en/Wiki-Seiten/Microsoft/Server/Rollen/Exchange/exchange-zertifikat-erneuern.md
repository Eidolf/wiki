---
title: Renew Exchange Certificate
description: 
published: true
date: 2025-05-05T13:17:03.755Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:33:58.000Z
---

# Renew Exchange Certificate

## Exchange 2007

On Exchange 2007, certificate management only works via the Exchange Shell; here you must enter the following command to renew the default Exchange certificate.

```
Get-ExchangeCertificate | fl
Get-ExchangeCertificate -thumbprint “Hashwert SMTP zu finden im vorherigen Befehl” | New-ExchangeCertificate
```

With the second command, a prompt appears asking whether you want to replace the default existing certificate with the new one (copy the hash value right away); answer this with "YES".  
Now check whether the new certificate was bound properly.

`Get-ExchangeCertificate -thumbprint “neuer Hashwert” | fl`

If everything works properly, you can delete the old certificate

`Remove-ExchangeCertificate -Thumbprint “alter Hashwert”`

### Source:

http://exchangepedia.com/2008/01/exchange-server-2007-renewing-the-self-signed-certificate.html

## Exchange 2010

If you want to renew a certificate via the Management Console on Exchange 2010, it produces a .req file that cannot be read when submitted to the Certification Authority. The easiest way is to submit this file to an online converter to get a **Base64** file.

1. Go thru the EMC and create the .req file, which will be binary by default.
2. Navigate to the following site [http://www.motobit.com/util/base64-decoder-encoder.asp](http://www.motobit.com/util/base64-decoder-encoder.asp). Click the choose file button, upload your .req file, and click the convert to source data button to get the output.
3. Once you see the output, paste the contents in your favorite text editor
4. Sandwich the text above with certificate header and footer. Both should be on separate lines. So make sure the file starts off with this text:  
    -----BEGIN CERTIFICATE-----  
    Insert hash value from the Base64 file  
    -----END CERTIFICATE-----
5. Copy the entire value and submit it as an advanced certificate request to a Certification Authority.
6. Finally, complete the certificate renewal with the newly created .cer file

### Source:

http://social.technet.microsoft.com/Forums/en-US/exchangesvrsecuremessaging/thread/f570e4bd-7194-4cf5-92f4-c7ada2f5dc8a

## Exchange 2016 > CU23 and 2019 > CU12

> The guide below is for certificates not issued by Exchange itself; for e.g. a self-signed SMTP certificate you can still follow the Exchange 2007 instructions.
{.is-info}

Starting with the versions mentioned above, the option to renew certificates via the EAC was removed from Exchange Servers.

1. First, the currently used certificate must be identified. 
`Get-ExchangeCertificate | Where {$_.IsSelfSigned -eq $false} | Format-List FriendlyName, CertificateDomains, Thumbprint, NotAfter`
2. Copy the thumbprint of the certificate to be renewed and insert it in the next command
3. Insert the thumbprint here to populate the variable
`$certrequest = Get-ExchangeCertificate -Thumbprint 'Fingerabdruck' | New-ExchangeCertificate -GenerateRequest -PrivateKeyExportable:$true`
4. Create the request file with the following command, here under the c:\temp directory
`[System.IO.File]::WriteAllBytes('\\EX-NetBiosName\C$\temp\mailserver.beispieldomaene.de.csr', [System.Text.Encoding]::Unicode.GetBytes($certrequest))`
5. Submit the request to the Certification Authority
6. Import the issued certificate either via PowerShell on Exchange or directly via the Certificates MMC
`Import-ExchangeCertificate -FriendlyName mailserver.beispieldomaene.de -FileData ([System.IO.File]::ReadAllBytes('\\EX-NetBiosName\C$\temp\mailserver.beispieldomaene.de.cer')) -PrivateKeyExportable $true`
7. Finally, you can continue to assign the services via the EAC or, as linked, via PowerShell
[Assigning a Service to an Exchange Certificate](/en/Wiki-Seiten/Microsoft/Server/Rollen/Exchange/exchange-zertifikate)

### Source:
https://supertekboy.com/2023/07/08/renew-a-certificate-in-exchange-2016-2019/
