---
title: dhcp-relay
description: 
published: true
date: 2023-12-31T13:32:12.084Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:32:08.749Z
---

# DHCP Relay

# <span class="mw-headline" id="bkmrk-aufbau-1">Setup</span>

To set up a DHCP Relay, three basic things are required.

<div class="vector-body" id="bkmrk-ein-zweiter-dhcp-ber"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">- A second DHCP scope or second DHCP server
- Two different networks
- Routing and Remote Access enabled

</div></div></div>**How to configure the IPv4 DHCP Relay Agent**

<div class="vector-body" id="bkmrk-%C3%96ffnen-des-rras-mmc-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. Open the RRAS MMC snap-in.
2. In the Routing and Remote Access MMC snap-in, expand IPv4, and then click DHCP Relay Agent.
3. Add the network interfaces on which the server may receive DHCP requests that you want to forward to the DHCP server. Right-click DHCP Relay Agent, click New Interface, select the appropriate network interface, and then click OK.
4. In the DHCP Relay dialog box, select Relay DHCP packets, and then click OK.
5. In the navigation pane, right-click DHCP Relay Agent, and then click Properties.
6. On the General tab, enter the IPv4 address of the DHCP server for which you want to provide DHCP services to the RRAS server's clients, click Add, and then click OK.

</div></div></div>Source:

```
<a class="external free" href="http://technet.microsoft.com/de-de/library/dd469685.aspx" rel="nofollow">http://technet.microsoft.com/de-de/library/dd469685.aspx</a>
```

# <span class="mw-headline" id="bkmrk-firewall-1">Firewall</span>

Source:

```
<a class="external free" href="http://www.isaserver.org/tutorials/2004dhcprelay.html" rel="nofollow">http://www.isaserver.org/tutorials/2004dhcprelay.html</a>
```