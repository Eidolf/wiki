---
title: threat-management-gateway
description: 
published: true
date: 2023-12-31T13:35:45.717Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:35:42.630Z
---

# Threat Management Gateway

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-forefront-tmg-2010-c-1">Forefront TMG 2010 Computer Certificate Request or Renewal Fails</span>

<div class="vector-body" id="bkmrk-neue-regel-erstellen"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Create a new rule <dl><dd>TMG (localhost) &gt; CA | Ports: TCP 49152-65535 | All Users</dd></dl>
2. Under the system policies, disable strict RPC for Active Directory

</div></div></div>The detailed description by Richard Hicks is in the source link.

## <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="https://tmgblog.richardhicks.com/2014/04/21/forefront-tmg-2010-computer-certificate-request-or-renewal-fails/" rel="nofollow">https://tmgblog.richardhicks.com/2014/04/21/forefront-tmg-2010-computer-certificate-request-or-renewal-fails/</a>
```

# <span id="bkmrk--1"></span><span class="mw-headline" id="bkmrk-multicast-f%C3%BCr-regele-1">Enable Multicast for Rule Creation</span>

<div class="vector-body" id="bkmrk-routing-ras-mmc-%C3%B6ffn"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Open the Routing and Remote Access MMC
2. Expand everything down to IPv4 and right-click General; here click **New Routing Protocol**  
    [![TMG-IGMP-001.png](https://wiki.eidolf.de/images/f/fd/TMG-IGMP-001.png)](https://wiki.eidolf.de/index.php/Datei:TMG-IGMP-001.png)
3. Select IGMP
4. Right-click the newly created IGMP protocol and select **New Interface**  
    [![TMG-IGMP-002.png](https://wiki.eidolf.de/images/c/c8/TMG-IGMP-002.png)](https://wiki.eidolf.de/index.php/Datei:TMG-IGMP-002.png)
5. Add each required interface.
6. Create a new protocol on TMG  
    [![TMG-IGMP-003.png](https://wiki.eidolf.de/images/thumb/d/df/TMG-IGMP-003.png/700px-TMG-IGMP-003.png)](https://wiki.eidolf.de/index.php/Datei:TMG-IGMP-003.png)
7. Use the following settings (IP level | 2 | Send Receive)  
    [![TMG-IGMP-004.png](https://wiki.eidolf.de/images/0/05/TMG-IGMP-004.png)](https://wiki.eidolf.de/index.php/Datei:TMG-IGMP-004.png)

</div></div></div>## <span class="mw-headline" id="bkmrk-quelle%3A-3">Source:</span>

```
<a class="external free" href="https://blogs.technet.microsoft.com/isablog/2009/02/04/how-to-enable-multicast-routing-with-isa-server/" rel="nofollow">https://blogs.technet.microsoft.com/isablog/2009/02/04/how-to-enable-multicast-routing-with-isa-server/</a>
```

# <span class="mw-headline" id="bkmrk-tls-1.2-aktivieren-1">Enable TLS 1.2</span>

Activation is best done with Nartac Software [IIS Crypto](https://www.nartac.com/Products/IISCrypto).  
Here simply apply Best Practice.

However, if problems occur with "supplied sspi channel bindings were incorrect 0x80090346" on individual rules, it is apparently due to the following entries, which must be deleted.  
  
Path: `HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\SecurityProviders\SCHANNEL`

```
AllowInsecureRenegoClients
AllowInsecureRenegoServers
UseScsvForTls
```

## <span class="mw-headline" id="bkmrk-quelle%3A-5">Source:</span>

```
<a class="external free" href="https://gnawgnu.blogspot.de/2011/09/tmg-2010-and-enabling-tls-12.html" rel="nofollow">https://gnawgnu.blogspot.de/2011/09/tmg-2010-and-enabling-tls-12.html</a>
```
