---
title: Letsencrypt
description: 
published: true
date: 2024-04-04T15:18:41.607Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:37:08.917Z
---

# Letsencrypt

## Certbot Windows Installation

The most modern and simplest way on current Windows versions is installation with winget:

1. Open PowerShell
2. `winget install certbot`

## Create Certificate with CSR

Actually, submitting a CSR to Let's Encrypt is not intended, but for testing purposes it is sometimes a viable approach.

1. Create and save the CSR
2. Open PowerShell
3. On Windows, change to the Certbot folder; default path: `C:\Program Files\Certbot\bin`
4. Submit the request with the following command: `./certbot certonly --manual --csr /path/to/file.csr --preferred-challenges dns`
5. Because of the **"--preferred-challenges dns"** flag, the wizard will ask at the end to set a DNS TXT record on **"\_acme-challenge.&lt;YOUR\_DOMAIN&gt;"** for authorization, so you should have access to a public DNS.
6. If everything ran successfully, the certificates will be placed in the "Certbot\\bin" folder. A description of the individual files is visible at the end in the wizard.

## Renew Certificates

The process is relatively simple, since basically only the `certbot` command is used.  
However, keep the following in mind if a reverse proxy is used and **certbot** / **letsencrypt** therefore sees the wrong certificate on port 443.  
The command to force a challenge over port 80 is as follows:  
`certbot --preferred-challenges http`

### Source:

https://certbot.eff.org/docs/using.html

## Create SAN Certificates

`certbot -d wiki.eidolf.de -d www.eidolf.de --cert-name Zertifikatsnamen`

### Source:

https://community.letsencrypt.org/t/adding-san-to-a-certificate/103954/2

## PowerShell

### Source:

https://mssec.wordpress.com/2019/10/25/using-powershell-to-get-wildcard-certificate-from-lets-encrypt/
