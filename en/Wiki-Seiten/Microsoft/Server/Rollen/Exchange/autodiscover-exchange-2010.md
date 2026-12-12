---
title: autodiscover-exchange-2010
description: 
published: true
date: 2023-12-31T13:32:38.030Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:32:34.821Z
---

# Autodiscover Exchange 2010

# <span class="mw-headline" id="bkmrk-zertifikat-auf-exter-1">Issue Certificate for External Address</span>

# <span class="mw-headline" id="bkmrk-webservices-virtual--1">Webservices Virtual Directory</span>

To check the "Webservices Virtual Directory":

```
get-webservicesvirtualdirectory |fl
```

To configure the "Webservices Virtual Directory" for an external address:

```
Set-WebServicesVirtualDirectory -Identity "EWS*" -ExternalUrl "https://extern.adresse.de/EWS/Exchange.asmx"
```

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-iis-authentifizierun-1">Change IIS Authentication</span>

Add Basic Authentication to the "EWS" and "OAB" folders. **Only in case there is no dedicated listener on the firewall and the existing one listens on Basic.**

# <span class="mw-headline" id="bkmrk-firewallregel-erstel-1">Create Firewall Rule</span>