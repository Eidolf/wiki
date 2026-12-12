---
title: SharePoint Increase Maximum Upload Size
description: 
published: true
date: 2023-12-31T14:35:49.471Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:35:46.386Z
---

# SharePoint Increase Maximum Upload Size

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-server-2008-und-shar-1">Server 2008 and SharePoint 3.0 Issue with Uploads Over 28 MB</span>

When attempting to upload files larger than 28 MB to SharePoint, a 404 error page is displayed with "Page not found". The same happens when trying via the folder structure (error: file not found).  
To fix this error, open the " **web.config** " file under " **\\inetpub\\wwwroot\\wss\\VirtualDirectories\\** " with an editor and insert the code below under the " **&lt;configurations&gt;** " section (preferably at the very bottom of the file, otherwise a server error occurs).

```
<system.webServer>
    <security>
        <requestFiltering>
            <requestLimits maxAllowedContentLength="52428800"/>
        </requestFiltering>
    </security>
</system.webServer>
```

Note: With the configured value, files up to 50 MB can be uploaded.  
  
  
Source:

```
<a class="external free" href="http://support.microsoft.com/kb/925083/EN-US/" rel="nofollow">http://support.microsoft.com/kb/925083/EN-US/</a>
```
