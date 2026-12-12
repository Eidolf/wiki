---
title: OpenSSL
description: 
published: true
date: 2025-08-05T14:21:48.033Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:37:13.727Z
---

# Standard Tasks

## Generate X509 CSR

`c:\\OpenSSL-Win64\\bin\\openssl.exe req -config c:\\OpenSSL-Win64\\bin\\openssl.cfg -new -newkey rsa:2048 -nodes -keyout domaenenname.de.key -out domaenenname.de.csr`

## PKCS12 Export

`c:\\OpenSSL-Win64\\bin\\openssl.exe pkcs12 -config c:\\OpenSSL-Win64\\bin\\openssl.cfg -export -out certificate(PKCS12).pfx -inkey domaenenname.de.key -in domaenenname.de.crt -certfile CACert(Intermediate).crt`

## Display Certificates in a Chain

`c:\\OpenSSL-Win64\\bin\\openssl.exe storeutl -noout -text -certs Zertifikatskette.crt`

# Advanced Tasks

## Generate SAN Certificate

1.  Copy the `openssl.cfg` file and rename it to `openssl-san.cfg`.  
    If no config file is available, I have roughly put one together here including a SAN entry.

	Expand for code: >>>
<details>
  <summary>Expand</summary>
  Make the following changes in the `.cfg` file

```
[req] req_extensions = v3_req

[ v3_req ]

# Extensions to add to a certificate request

basicConstraints = CA:FALSE
keyUsage = nonRepudiation, digitalSignature, keyEncipherment
subjectAltName = @alt_names

[alt_names]
DNS.1 = server1.yourdomain.tld
DNS.2 = mail.yourdomain.tld
DNS.3 = www.yourdomain.tld
DNS.4 = www.sub.yourdomain.tld
DNS.5 = mx.yourdomain.tld
DNS.6 = support.yourdomain.tld
```
</details>
  
2.  Generate key
2.1 without password
`openssl genrsa -out srvr1-yourdomain-tld-2048.key 2048`
2.2. with password
`openssl genrsa -aes256 -passout pass:Passwort -out srvr1-yourdomain-tld-2048-with-PW.key 2048`

3.  Create request

`openssl req -new -out srvr1-yourdomain-tld-2048.csr -key srvr1-yourdomain-tld-2048.key -config openssl-san.cfg`

4.  Verify that the request is correct

`openssl req -text -noout -in san_domain_com.csr`

### Source:

http://apetec.com/support/GenerateSAN-CSR.htm
http://wiki.cacert.org/FAQ/subjectAltName

## Generate SAN Certificate LINUX

1.  Create `san.cnf`
	1.1 Content 
  ```
  [ req ]
  default_bits       = 4096
  distinguished_name = req_distinguished_name
  req_extensions     = req_ext
  [ req_distinguished_name ]
  countryName                 = Country Name (2 letter code)
  stateOrProvinceName         = State or Province Name (full name)
  localityName               = Locality Name (eg, city)
  organizationName           = Organization Name (eg, company)
  commonName                 = Common Name (e.g. server FQDN or YOUR name)
  [ req_ext ]
  subjectAltName = @alt_names
  [alt_names]
  DNS.1   = FQDN 1
  DNS.2   = FQDN 2
  DNS.3   = usw. FQDN
  ```

2.  Create CSR and key file
	2.1 Run command
  `openssl req -out sslcert.csr -newkey rsa:2048 -nodes -keyout private.key -config san.cnf`

3.  Optionally convert to a PEM file
	3.1 Run command
  `openssl x509 -in sslcert.csr -outform PEM -out sslcert.pem`

### Source:

https://geekflare.com/san-ssl-certificate/

## Extract Key File from PFX/P12 File

The first command exports only the key file from the PFX file; you must enter a PEM passphrase longer than 4 characters here  
`openssl pkcs12 -in certname.pfx -nocerts -out certname.key -password pass:"Passwort"`  
If the target server cannot handle a PEM passphrase, you can remove it with the following command  
`openssl rsa -in private.key -out NewKeyFile.key -passin pass:PEMPassphrase`

### Source:

https://www.ibm.com/support/knowledgecenter/en/SSVP8U_9.7.0/com.ibm.drlive.doc/topics/r_extratsslcert.html  
https://serverfault.com/questions/515833/how-to-remove-private-key-password-from-pkcs12-container

## Compare Private Key with Certificate and Request

If you have a certificate and no longer know whether the private key matches it, you can run a comparison with the following commands.  
All output MD5 hash values must match.

-   Certificate: `openssl x509 -noout -modulus -in Zertifikat.crt | openssl md5`
-   Key file: `openssl rsa -noout -modulus -in Schlüsseldatei.key | openssl md5`
-   Request file: `openssl req -noout -modulus -in Anforderungsdatei.csr | openssl md5`

### Source:

https://www.ssl247.de/kb/ssl-certificates/troubleshooting/certificate-matches-private-key

## Check Private Key with Password

Every now and then you have a key file lying around and do not know whether a password was used or not.
This can be found out easily via the header using a text editor of your choice.
If **Encrypted** is present here, a password was set.
![openssl-001.png](/media/openssl-001.png)

To check whether the password matches the file, you can use the following command

`openssl rsa -in srvr1-yourdomain-tld-2048-with-PW.key`

![openssl-002.png](/media/openssl-002.png)

# Errors

## Error Creating a v3 Certificate on Windows Systems

**WARNING: can’t open config file: /usr/local/ssl/openssl.cnf**  
Here the wrong path to a `.cnf` file is being searched. Solution:

1.  Open CMD window
2.  `set OPENSSL_CONF=c:\[PATH TO YOUR OPENSSL DIRECTORY]\bin\openssl.cfg`

### Source:

http://jaspreetchahal.org/warning-cant-open-config-file-usrlocalsslopenssl-cnf/

# Download Link Windows

[OpenSSL Windows](http://slproweb.com/products/Win32OpenSSL.html)

# Sources for Commands

http://shib.kuleuven.be/docs/ssl_commands.shtml 
https://www.sslshopper.com/article-most-common-openssl-commands.html

# Linux

## Convert cer to pem (DER to x509)

`openssl x509 -inform DER -in certificate.cer -out certificate.pem`  
Required for Linux Apache servers to make certificates issued by a Windows CA readable.
