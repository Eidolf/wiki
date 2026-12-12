---
title: Synchronize Exchange Address Book
description: 
published: true
date: 2023-12-31T13:33:02.171Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:32:59.009Z
---

# Synchronize Exchange Address Book

The address book synchronizes every time you sign in to your profile, and at intervals between 1 min and 60 min to distribute network load evenly. Since the server synchronizes its address book with AD by default at 1:30 AM, the same data is pulled throughout the day.

# <span class="mw-headline" id="bkmrk-fehler">Issue</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Adressbuch_synchronisieren&action=edit&section=1 "Edit section: Issue")<span class="mw-editsection-bracket">\]</span></span>

If you notice that the Communicator address book is not updating, delete the folder:

```
C:\Users\Benutzername\AppData\Local\Microsoft\Communicator\sip_Benutzername@domäne.de
```

After that, all data is downloaded fresh from the server and updates should work again.

To adjust the synchronization delay, you can set the registry value `GalDownloadInitialDelay` (DWORD) under:

<div class="vector-body" id="bkmrk-32bit-hkey_current_u"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">- 32-bit <dl><dd>**HKEY\_CURRENT\_USER\\Software\\Policies\\Microsoft\\Communicator**</dd></dl>
- 64-bit <dl><dd>**HKEY\_CURRENT\_USER\\Software\\Wow6432Node\\Policies\\Microsoft\\Communicator**</dd></dl>

</div></div></div>and enter a decimal value from 0 to 60 for the number of minutes.

Sources:

```
<a class="external free" href="http://www.tincupsandstring.com/2009/12/01/forcing-address-book-download/" rel="nofollow">http://www.tincupsandstring.com/2009/12/01/forcing-address-book-download/</a> 
<a class="external free" href="http://www.shudnow.net/2010/01/20/forcing-address-book-updates-in-communicator-2007-r2/" rel="nofollow">http://www.shudnow.net/2010/01/20/forcing-address-book-updates-in-communicator-2007-r2/</a>
<a class="external free" href="http://social.technet.microsoft.com/Forums/en/ocsplanningdeployment/thread/0765020d-86b6-48bd-a9d5-7a753b249f59" rel="nofollow">http://social.technet.microsoft.com/Forums/en/ocsplanningdeployment/thread/0765020d-86b6-48bd-a9d5-7a753b249f59</a>
```