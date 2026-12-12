---
title: Disable Incorrectly Detected TMG Management Pack
description: 
published: true
date: 2023-12-31T14:36:19.389Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:36:15.198Z
---

# Disable Incorrectly Detected TMG Management Pack

When, for example, a new Forefront TMG Management Pack is installed, new scripts are also pushed to ISA servers, which cannot handle them. Here we decouple the ISA servers from the new Management Pack.

<div class="vector-body" id="bkmrk-zum-erkennen-welche-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. To identify which computers are bound to a management pack, do the following. 
    - Monitoring tab --&gt; Discovered Inventory --&gt; Action Pane --&gt; Change target type --&gt; search for e.g. TMG --&gt; select TMG Server
    
    <dl><dd>All servers listed under the "TMG" management pack are now displayed.</dd></dl>
2. Since not all computers should be deleted individually, you need to create a group; however, an "ISA" group already exists by default, so we will use it. Configure the following settings with this group. 
    - Authoring tab --&gt; Object Discoveries --&gt; Search for "TMG" --&gt; select TMG Server Discovery
    - Right-click --&gt; Overrides --&gt; Override the Object Discovery --&gt; For a group --&gt; select ISA Server Computers
    - Under Overrides, check "Enable" --&gt; set Override Value to "False" --&gt; select a destination management pack other than "Default" (best to create one that applies to the entire environment) --&gt; save with "OK"
3. Finally, open the "Operations Manager Command Shell" and run the following command: ```
     Remove-DisabledMonitoringObject
    ```
4. Since nothing happens visibly right after this command, you can verify the result as described in step 1.

</div></div></div>  
**Source**

```
<a class="external free" href="http://blogs.technet.com/jonathanalmquist/archive/2008/09/14/remove-disabledmonitoringobject.aspx" rel="nofollow">http://blogs.technet.com/jonathanalmquist/archive/2008/09/14/remove-disabledmonitoringobject.aspx</a>
```
