---
title: dell-san
description: 
published: true
date: 2024-01-01T15:50:51.275Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:27:39.835Z
---

# DELL SAN

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-dell-md3000-%2F-md3000-1">DELL MD3000 / MD3000i</span>

Expand virtual disks; this only works via the command console.  
**CMD &gt; C:\\Programme(x86)\\DELL\\MD storage manager\\client**

  
Enter the following command:

```
smcli -n arrayname -p Passwort -c "set virtualdisk [\"virtualdisknametoresize\"] addCapacity=Kapazität_in_Byte";
```

With newer firmware versions, the capacity does not necessarily have to be specified in bytes; you can also use the following values (TB, GB, MB), for example:  
**addCapacity=50 GB";**

Source:
http://en.community.dell.com/support-forums/storage/f/1216/t/19307462.aspx
http://support.dell.com/support/edocs/systems/md3000/en/2ndGen/CLI/PDF/CLIMR2g.pdf (SMCLI documentation)