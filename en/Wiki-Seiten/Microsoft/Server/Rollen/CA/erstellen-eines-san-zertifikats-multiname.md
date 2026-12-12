---
title: Creating a SAN Certificate (Multiname)
description: 
published: true
date: 2023-12-31T14:30:52.569Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:30:49.226Z
---

# Creating a SAN Certificate (Multiname)

# <span class="mw-headline" id="bkmrk-beschreibung%3A">Description:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Erstellen_eines_SAN_Zertifikats_(_Multiname_)&action=edit&section=1 "Edit section: Description:")<span class="mw-editsection-bracket">\]</span></span>

To create a SAN certificate on a Microsoft Certification Authority, first a new template must be provided and second the permission for the Management Console must be set for easy issuance.

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A">Solution:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Erstellen_eines_SAN_Zertifikats_(_Multiname_)&action=edit&section=2 "Edit section: Solution:")<span class="mw-editsection-bracket">\]</span></span>

<div class="vector-body" id="bkmrk-zertifizierungsstell"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Open Certification Authority management
2. Edit Certificate Templates
3. Create a duplicate template from the Web Server certificate
4. Under the Security tab, add a management computer on which the certificate is to be issued
5. Publish/Issue the certificate template

</div></div></div># <span class="mw-headline" id="bkmrk-hinweis%3A">Note:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Erstellen_eines_SAN_Zertifikats_(_Multiname_)&action=edit&section=3 "Edit section: Note:")<span class="mw-editsection-bracket">\]</span></span>

Now the SAN certificate can be created via the MMC on the specified computer.

# <span class="mw-headline" id="bkmrk-quelle%3A">Source:</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Erstellen_eines_SAN_Zertifikats_(_Multiname_)&action=edit&section=4 "Edit section: Source:")<span class="mw-editsection-bracket">\]</span></span>

```
<a class="external free" href="http://www.carbonwind.net/blog/post/Quick-Dirty-Trick-e28093-Enroll-a-web-server-certificate-from-an-Enterprise-CA(installed-on-Windows-Server-2008-SP2)-using-the-mmc-on-a-Windows-Server-2008-SP2-or-Windows-7-RC-domain-member-machine.aspx" rel="nofollow">http://www.carbonwind.net/blog/post/Quick-Dirty-Trick-e28093-Enroll-a-web-server-certificate-from-an-Enterprise-CA(installed-on-Windows-Server-2008-SP2)-using-the-mmc-on-a-Windows-Server-2008-SP2-or-Windows-7-RC-domain-member-machine.aspx</a>
```
