---
title: Link Aggregation
description: 
published: true
date: 2023-12-31T14:37:53.803Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:37:50.626Z
---

# Link Aggregation

# <span class="mw-headline" id="bkmrk-dell-switch-1">DELL Switch</span>

On a Dell switch, the following settings are required for Dynamic Link Aggregation

<div class="vector-body" id="bkmrk-am-switch-die-lag-gr"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- On the switch, set the LAG group to at least Trunk
- On the switch, assign the ports to be bonded to a LAG group
- On the switch, enable LACP on the ports to be bonded

</div></div></div>  
On a Dell switch, the following settings are required for Static Link Aggregation

<div class="vector-body" id="bkmrk-am-switch-reicht-ein"><div class="mw-body-content mw-content-ltr" dir="ltr" id="bkmrk-am-switch-reicht-ein-1" lang="en"><div class="mw-parser-output">- On the switch, an Access group is sufficient
- On the switch, assign the ports to be bonded to a LAG group

</div></div></div>