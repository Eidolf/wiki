---
title: E-Mail
description: 
published: true
date: 2026-04-29T10:24:31.269Z
tags: spf, dkim, dmarc
editor: markdown
dateCreated: 2023-12-31T13:27:07.358Z
---

# SPF (Sender Policy Framework)

Sender Policy Framework is a mechanism designed to prevent spoofing of the sender address of an e-mail—specifically, it prevents sending e-mails via unauthorized mail transfer agents. It was created as a method to combat spam.

## Setup

A TXT record must be set at the domain level in DNS, e.g., with the following value:  
`v=spf1 mx ip4:99.99.99.99 -all`  
In this example:
1. Version **SPF1** is used
2. All **MX** records are allowed to send
3. Additionally, the server with IP **99.99.99.99** is allowed to send
4. Due to **-all**, all other IPs are unauthorized to send under this domain name.

For quick creation or more information, you can also use a generator:  
[SPF Generator](https://mxtoolbox.com/SPFRecordGenerator.aspx)

### Source:

https://www.spf-record.de/syntax

# DKIM (DomainKeys Identified Mail)

DomainKeys Identified Mail is an e-mail authentication method used to detect spoofed sender addresses in e-mails. This method is frequently used in phishing and e-mail spam prevention.

## Setup

1. Create a private and a public key using OpenSSL
2. The free text is the DKIM selector; it is important for verification and should be chosen uniquely if possible (examples include **mail**, **email**, or freely chosen like **mail-dkim-domain**).
`openssl genrsa -out freitext.private.key 1024`
`openssl rsa -in freitext.private.key -pubout -out freitext.public.key`
3. Store or configure the private key on your outgoing e-mail server.
4. Create a DNS record for the domain with the following values:
4.1. Name = `freitext._domainkey`
4.2. Type = `TXT`
4.3. Value = `v=DKIM1; k=rsa; p=Wert-des-Public-Key-ohne-Begin/End-Public-Key`

### Source:

https://www.checkdomain.de/support/nameserver-dns/nutzung-einrichtung-dns/dkim-domainkey-schluessel-erstellen-und-nutzen/

# DMARC (Domain-based Message Authentication, Reporting and Conformance)

Domain-based Message Authentication, Reporting and Conformance is a specification developed to reduce e-mail abuse.

## Setup

1. Create a DNS record with the following values:
1.1. Name = `_dmarc`
1.2. Type = `TXT`
1.3. Value = `v=DMARC1; p=none; rua=e-mail@adresse.de; ruf=e-mail@adresse.de; fo=1`
2. The values in the example correspond to the following settings:
2.1. **v=DMARC1** = Version of DMARC
2.2. **p=none** = Policy instruction on how to handle mails from the main domain; with **none**, the recipient should receive the mails directly.
2.3. **rua=E-Mail** = Aggregate report is sent to:
2.4. **ruf=E-Mail** = Forensic report is sent to:

For quick creation or more information, you can also use a generator:  
[DMARC Generator](https://mxtoolbox.com/DMARCRecordGenerator.aspx)

Additionally, the recipient of the reports may be in a different domain.  
In the following example, we want to send the report for **subdomain.de** to **postmaster@hauptdomain.de**.

1. The following DNS record must be set in the main domain:
1.1. Name = `subdomain.de._report._dmarc`
1.2. Type = `TXT`
1.3. Value = `v=DMARC1`

### Source:
https://www.msxfaq.de/spam/dmarc.htm
https://de.wikipedia.org/wiki/DMARC


# Guide: Sending E-Mail with Telnet
This guide shows how to send an e-mail via **Telnet** to an SMTP server. Telnet is a simple protocol used to communicate with servers.

If Telnet is not installed, you can also send e-mails with PowerShell > [PowerShell](/en/Wiki-Seiten/Microsoft/Allgemein/powershell)

## Prerequisites
- A working SMTP server (e.g., `mail.example.com`)
- Telnet installed on your system
- Credentials for the SMTP server (if required)

## Steps to Send an E-Mail with Telnet

1. **Establish a Telnet connection to the SMTP server**
`telnet mail.example.com 25`
	- `mail.example.com` is the hostname of the SMTP server.
	- `25` is the default port for SMTP.
2. **Send greeting (HELO or EHLO)**
`HELO meinserver.example.com`
	- `meinserver.example.com` is the name of your computer.
3. **Specify sender address**
`MAIL FROM:<absender@example.com>`
4. **Specify recipient address**
`RCPT TO:<empfaenger@example.com>`
5. **Start data transfer**
`DATA`
Then enter the content of the e-mail:
   ```bash
   Subject: Testmail
   From: absender@example.com (Optional)
   To: empfaenger@example.com (Optional)

   Dies ist eine Testnachricht, die über Telnet gesendet wurde. (Optional)
   ```
   End the message with a period (`.`) on its own line:
   ```
   .
   ```
6. **Close the connection**
`QUIT`

## Notes

- Some SMTP servers require authentication. In this case, you must use the `AUTH LOGIN` command and send the credentials Base64-encoded.
- Telnet is not encrypted. For secure connections, **STARTTLS** or another encrypted protocol is recommended.

### Example of a Complete Session:

```bash
telnet mail.example.com 25
220 mail.example.com ESMTP Postfix
HELO meinserver.example.com
250 mail.example.com
MAIL FROM:<absender@example.com>
250 2.1.0 Ok
RCPT TO:<empfaenger@example.com>
250 2.1.5 Ok
DATA
354 End data with <CR><LF>.<CR><LF>
Subject: Testmail
From: absender@example.com
To: empfaenger@example.com

Dies ist eine Testnachricht.
.
250 2.0.0 Ok: queued as 12345
QUIT
221 2.0.0 Bye
```
