---
title: AD Additional Account Info
description: 
published: true
date: 2023-12-31T13:30:57.653Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:30:54.254Z
---

# AD Additional Account Info

When this `.dll` file is registered on a client that has Active Directory Users and Computers installed, you can view additional information for individual users in AD.  
**Installation:**

<div class="vector-body" id="bkmrk-die-acctinfo2.dll-mu"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. Acctinfo2.dll must first be moved to the %windir% directory. In the next step, register this DLL either under Start - Run or in a command prompt using the command regsvr32 acctinfo2.dll.
2. Next, open ADSIEdit (from the Windows Support Tools) and navigate in the Configuration partition to the following path: CN=user-Display,CN=407,CN=DisplaySpecifiers,CN=Configuration,DC=Domäne,DC=TLD  
    Note: If the Windows Server is running an English OS version, the locale ID is not CN=407 but CN=409.
3. Once there, open the properties of CN=user-Display. Then add the following entry to the adminPropertyPages attribute:  
    2,{5969F63F-CACF-40bf-8891-CA580EB589E9}
4. At the beginning of the entry (2,..) choose an unused or the next higher value, followed by a comma and the GUID of Acctinfo2.dll (in curly braces).
5. After that, the new tab is immediately available in the user properties. Furthermore, both versions (1.x and 2.x) can exist side by side.

</div></div></div>  
  
64-bit version download [ACCTINFO2 64bit](https://wiki.eidolf.de/index.php?title=Spezial:Hochladen&wpDestFile=ACCTINFO2_64bit.zip.rar "ACCTINFO2 64bit.zip.rar") (rename to ACCTINFO2\_64bit.zip)

  
Sources:

```
<a class="external free" href="http://blog.dikmenoglu.de/PermaLink,guid,203db19c-bd2e-4e66-8510-986432a34cad.aspx" rel="nofollow">http://blog.dikmenoglu.de/PermaLink,guid,203db19c-bd2e-4e66-8510-986432a34cad.aspx</a>
```
