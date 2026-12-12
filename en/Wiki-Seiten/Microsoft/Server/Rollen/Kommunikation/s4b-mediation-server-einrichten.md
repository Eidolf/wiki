---
title: Set Up S4B Mediation Server
description: 
published: true
date: 2023-12-31T13:33:57.821Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:33:54.781Z
---

# Set Up S4B Mediation Server

<div class="vector-body" id="bkmrk-skype-for-business-s"><div class="mw-body-content mw-content-ltr" dir="ltr" id="bkmrk-skype-for-business-s-1" lang="de"><div class="mw-parser-output">1. Open Skype for Business Server Topology Builder and download the current topology
2. Right-click the existing mediation pool and edit its properties  
    [![S4BMediation01.png](https://wiki.eidolf.de/images/0/0f/S4BMediation01.png)](https://wiki.eidolf.de/index.php/Datei:S4BMediation01.png)
3. Change the TCP port to 5060  
    [![S4BMediation02.png](https://wiki.eidolf.de/images/b/bc/S4BMediation02.png)](https://wiki.eidolf.de/index.php/Datei:S4BMediation02.png)
4. Publish the topology  
    [![S4BMediation09.png](https://wiki.eidolf.de/images/9/90/S4BMediation09.png)](https://wiki.eidolf.de/index.php/Datei:S4BMediation09.png)
5. If the **"Skype for Business Server Mediation"** service does not already exist, the S4B Deployment Wizard must be run again at this point.
6. Create a new PSTN gateway  
    [![S4BMediation03.png](https://wiki.eidolf.de/images/c/cb/S4BMediation03.png)](https://wiki.eidolf.de/index.php/Datei:S4BMediation03.png)
7. Enter the FreePBX address as the FQDN (a DNS entry must exist; otherwise use a local hosts entry)  
    [![S4BMediation04.png](https://wiki.eidolf.de/images/9/9a/S4BMediation04.png)](https://wiki.eidolf.de/index.php/Datei:S4BMediation04.png)
8. Leave "Define IP address" at the default  
    [![S4BMediation05.png](https://wiki.eidolf.de/images/1/11/S4BMediation05.png)](https://wiki.eidolf.de/index.php/Datei:S4BMediation05.png)
9. Switch the SIP transport protocol to TCP and enter port 5061  
    [![S4BMediation06.png](https://wiki.eidolf.de/images/0/0b/S4BMediation06.png)](https://wiki.eidolf.de/index.php/Datei:S4BMediation06.png)
10. Verify that the PSTN gateway and the trunk are present  
    [![S4BMediation07.png](https://wiki.eidolf.de/images/8/85/S4BMediation07.png)](https://wiki.eidolf.de/index.php/Datei:S4BMediation07.png)
11. Again, as in step 2, open the properties of the mediation pool and set the now-available trunk as the default  
    [![S4BMediation08.png](https://wiki.eidolf.de/images/6/64/S4BMediation08.png)](https://wiki.eidolf.de/index.php/Datei:S4BMediation08.png)
12. Publish the topology  
    [![S4BMediation09.png](https://wiki.eidolf.de/images/9/90/S4BMediation09.png)](https://wiki.eidolf.de/index.php/Datei:S4BMediation09.png)

</div></div></div>
