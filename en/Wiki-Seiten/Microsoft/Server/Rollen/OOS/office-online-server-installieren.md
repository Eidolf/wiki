---
title: Install Office Online Server
description: 
published: true
date: 2025-05-04T11:43:03.617Z
tags: 
editor: markdown
dateCreated: 2023-12-31T11:55:44.885Z
---

# Install Office Online Server

# Installation

1. Install Server 2016 roles
	`Add-WindowsFeature Web-Server,Web-Mgmt-Tools,Web-Mgmt-Console,Web-WebServer,Web-Common-Http,Web-Default-Doc,Web-Static-Content,Web-Performance,Web-Stat-Compression,Web-Dyn-Compression,Web-Security,Web-Filtering,Web-Windows-Auth,Web-App-Dev,Web-Net-Ext45,Web-Asp-Net45,Web-ISAPI-Ext,Web-ISAPI-Filter,Web-Includes,NET-Framework-Features,NET-Framework-45-Features,NET-Framework-Core,NET-Framework-45-Core,NET-HTTP-Activation,NET-Non-HTTP-Activ,NET-WCF-HTTP-Activation45,Windows-Identity-Foundation,Server-Media-Foundation`
2. Install the following additional prerequisites:
    1. [MicrosoftIdentityExtensions-64](https://go.microsoft.com/fwlink/p/?LinkId=620072)
    2. [vc\_redist.x64-2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145)
    3. [vcredist\_x64-2013](https://www.microsoft.com/en-us/download/details.aspx?id=40784)
3. Run the Office Online Server installer (preferably the English version, since the German one {as of 09/2017} seems to have a bug)
4. Request a certificate in IIS and submit it to the certification authority
5. Complete the certificate request in IIS and make sure to specify a friendly name; see "CertificateName" in the PowerShell command below
6. Open PowerShell and enter the following command to create a farm:
	`New-OfficeWebAppsFarm -InternalURL "https://oos.domäne.de" -ExternalURL "https://oos.domäne.de" -CertificateName "oos.domäne.de"`
  6.1. With the following command, online editing is enabled (license required):
  `New-OfficeWebAppsFarm -InternalURL "https://oos.domäne.de" -ExternalURL "https://oos.domäne.de" -CertificateName "oos.domäne.de" -EditingEnabled`
7. Quick test: open **https://oos.domäne.de/hosting/discovery**; an XML file should be displayed.
8. From here on, Exchange settings must be configured.

## Source:
https://docs.microsoft.com/de-de/officeonlineserver/deploy-office-online-server
https://jaapwesselius.com/2016/12/08/install-office-online-server-2016/
https://cloudmoran.wordpress.com/2016/08/22/deploy-office-online-server-owa-aka-wac-with-skype-for-business-server-2015/
