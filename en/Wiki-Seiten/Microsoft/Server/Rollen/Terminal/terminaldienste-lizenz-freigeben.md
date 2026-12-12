---
title: Release Terminal Services License
description: 
published: true
date: 2023-12-31T14:37:11.349Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:37:07.911Z
---

# Release Terminal Services License

If a client needs to release a Terminal Server license, follow the procedure below.

  
How to back up and delete the MSLicensing registry key

<div class="vector-body" id="bkmrk-navigieren-sie-auf-d"><div class="mw-body-content mw-content-ltr" dir="ltr" id="bkmrk-navigieren-sie-auf-d-1" lang="de"><div class="mw-parser-output">1. On the client, navigate to the following registry subkey: HKEY\_LOCAL\_MACHINE\\SOFTWARE\\Microsoft\\MSLicensing.
2. Click MSLicensing.
3. On the Registry menu, click Export Registry File.
4. In the File name box, type mslicensingbackup, and then click Save.
5. If you need to restore this registry key later, double-click mslicensingbackup.reg.
6. On the Edit menu, click Delete, and then click Yes to confirm deleting the MSLicensing registry subkey.
7. Close Registry Editor, and then restart the client.
8. You must call the MS Clearinghouse to have the license released.

</div></div></div>
