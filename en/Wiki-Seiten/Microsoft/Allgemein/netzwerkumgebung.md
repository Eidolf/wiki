---
title: Network Neighborhood
description: 
published: true
date: 2023-12-31T13:29:02.412Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:28:59.178Z
---

# Network Neighborhood

## <span class="mw-headline" id="bkmrk-nur-anzeige-von-rech-1">Only computers in the same subnet are displayed</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Netzwerkumgebung&action=edit&section=1 "Edit section: Only computers in the same subnet are displayed")<span class="mw-editsection-bracket">\]</span></span>

Problem description:  
After upgrading a Windows Server 2003 domain controller to Windows Server 2008 or joining a Windows Server 2008 computer to the network, you notice that the Computer Browser service does not work properly. The following symptoms may occur when browsing the network neighborhood:

<div class="vector-body" id="bkmrk-sie-k%C3%B6nnen-andere-co"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. You can no longer see other computers from a different subnet after the upgrade.
2. The computer list in the same subnet may show inconsistencies.

</div></div></div>Cause:  
This problem can occur because the Computer Browser service is disabled by default in Windows Server 2008.

  
Solution:  
To resolve the issue, set the Computer Browser service to Automatic and start the service on the desired Windows Server 2008 computer:

<div class="vector-body" id="bkmrk-stellen-sie-sicher%2C-"><div class="mw-body-content mw-content-ltr" dir="ltr" id="bkmrk-stellen-sie-sicher%2C--1" lang="en"><div class="mw-parser-output">1. Make sure that File and Printer Sharing is enabled.
2. Click Start – Run and open Services.msc.
3. Locate the Computer Browser service, right-click it, and select Properties.
4. Change the Startup type to Automatic.
5. Start the service.

</div></div></div>
