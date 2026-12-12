---
title: repair-dpm-agent
description: 
published: true
date: 2023-12-31T14:31:27.687Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:31:23.740Z
---

# Repair DPM Agent

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-1-m%C3%B6glichkeit-1">Option 1</span>

<div class="vector-body" id="bkmrk-den-dpm-server-dem-l"><div class="mw-body-content mw-content-ltr" dir="ltr" id="bkmrk-den-dpm-server-dem-l-1" lang="en"><div class="mw-parser-output">1. Make the DPM server known to the local agent again; simply follow the final steps of the manual installation here.
2. Run the following command on the client 
    - &lt;DriveLetter&gt;:\\Programme\\Microsoft Data Protection Manager\\DPM\\bin\\SetDpmServer.exe -dpmServerName &lt;DPM Server Name&gt;
    
      
    Example: ```
    SetDpmServer.exe -dpmServerName DPM01
    ```
3. If an error still occurs after an update on the server, enter the following command in the DPM Shell on the server 
    - Attach-ProductionServer.ps1 &lt;DPM server name&gt; &lt;production server name&gt; &lt;user name&gt; &lt;password&gt; &lt;domain&gt;
    
    The password does not necessarily have to be provided, since it starts a prompt.

</div></div></div>
