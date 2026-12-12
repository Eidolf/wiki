---
title: windows-server-2012-r2
description: 
published: true
date: 2023-12-31T11:55:56.863Z
tags: 
editor: markdown
dateCreated: 2023-12-31T11:55:53.927Z
---

# Windows Server 2012 R2

# <span class="mw-headline" id="bkmrk-fehler-1">Errors</span>

## <span class="mw-headline" id="bkmrk-windows-update-1">Windows Update</span>

### <span class="mw-headline" id="bkmrk-kb4054566-1">KB4054566</span>

The update cannot be installed because of another update (**KB4338419**).  
The download for **KB4338419** is the following: [KB4340558](https://www.catalog.update.microsoft.com/Search.aspx?q=KB4340558).  
When you click Download, the correct one is available for selection.  
The procedure is to first try to install the update, then uninstall it, and then install it again.

```
expand -f:* “C:\Masters\windows8.1-kb4338419-x64_4d257a38e38b6b8e3d9e4763dba2ae7506b2754d.msu” C:\Masters\expanded\

dism /online /add-package /packagepath:C:\Masters\expanded\Windows8.1-KB4338419-x64.cab

dism /online /remove-package /packagepath:C:\masters\expanded\Windows8.1-KB4338419-x64.cab

dism /online /add-package /packagepath:C:\Masters\expanded\Windows8.1-KB4338419-x64.cab
```

Afterwards, perform a restart.

#### <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="https://www.borncity.com/blog/2018/07/20/net-framework-update-kb4340558-revidiert/#comment-60825" rel="nofollow">https://www.borncity.com/blog/2018/07/20/net-framework-update-kb4340558-revidiert/#comment-60825</a>
```
