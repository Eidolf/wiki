---
title: DPM Backup Network
description: 
published: true
date: 2023-12-31T14:31:42.088Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:31:38.873Z
---

# DPM Backup Network

# <span class="mw-headline" id="bkmrk-einrichten%3A-1">Setup:</span>

## <span class="mw-headline" id="bkmrk-dns%3A-1">DNS:</span>

### <span class="mw-headline" id="bkmrk-am-server%3A-1">On the Server:</span>

<div class="vector-body" id="bkmrk-neue-zone-am-dns-ser"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. Create a new zone on the DNS server
2. Select Primary zone and store the zone in Active Directory
3. Select Forward lookup zone
4. Name the zone, e.g., instead of **test.local**, use **testbackup.local** for the backup network

</div></div></div>### <span class="mw-headline" id="bkmrk-am-client%3A-1">On the Client:</span>

<div class="vector-body" id="bkmrk-tcp%2Fipv4-einstellung"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. Open the TCP/IPv4 settings of the backup network adapter
2. Add the DNS server on the backup network
3. Under Advanced settings on the **DNS tab**, specify the **testbackup.local suffix** and check **"Use this connection's DNS suffix in DNS registration"**

</div></div></div>## <span class="mw-headline" id="bkmrk-dpm-shell%3A-1">DPM Shell:</span>

Enter the following command for the example backup network `192.168.0.x`:

```
Add-BackupNetworkAddress -DpmServername DPM -Address 192.168.0.0/24 -SequenceNumber 1
```

Any fallback backup networks are specified with a higher sequence number.

# <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://technet.microsoft.com/en-us/library/cc964298.aspx" rel="nofollow">http://technet.microsoft.com/en-us/library/cc964298.aspx</a>
<a class="external free" href="http://technet.microsoft.com/fr-fr/gg241300.aspx" rel="nofollow">http://technet.microsoft.com/fr-fr/gg241300.aspx</a> (French)
```