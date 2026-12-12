---
title: no-access-to-executable-files
description: 
published: true
date: 2023-12-31T14:28:31.233Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:28:28.051Z
---

# No Access to Executable Files

If access to e.g. `.exe` files over the network is blocked with an error message, it may be due to the security settings in IE7 and IE8.  
Access is guaranteed when the Windows default settings are configured under Tools --&gt; Internet Options --&gt; Security.

<div class="vector-body" id="bkmrk-internet---%3E-mittelh"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Internet --&gt; Medium-high
- Local intranet --&gt; Low
- Trusted sites --&gt; Low

</div></div></div>In this case, only a prompt is displayed asking you to run the file.  
If you do not want this warning to appear either, add the server by name or IP address under Trusted sites.
