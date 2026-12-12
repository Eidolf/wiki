---
title: Outlook Does Not Display the Current Global Address List (GAL)
description: 
published: true
date: 2023-12-31T13:30:43.226Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:30:40.061Z
---

# Outlook Does Not Display the Current Global Address List (GAL)

The following points apply:

<div class="vector-body" id="bkmrk-im-outlook-adressbuc"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. In the Outlook Address Book, no new users or changes to existing users appear under the Global Address List.
2. The mailbox profile is configured in Cached Mode.
3. This problem does not occur in Outlook Web App.
4. In the Outlook Address Book, the local path is displayed under the properties of the Global Address List (right-click the GAL in the Address Book → Properties).
5. If you delete the address book folder at the following path (note that if multiple Exchange accounts are connected, there will also be multiple folders) "**C:\\Users\\Benutzername\\AppData\\Local\\Microsoft\\Outlook\\Offline Address Books**" and then restart Outlook, the current address book appears when fetched.

</div></div></div>  
If most of these points apply, the Offline Address Book on the server is corrupted and the client cannot download the current version. Of course, it could also be that the path to the Offline Address Book from the client is incorrect; you can check this as follows:

<div class="vector-body" id="bkmrk-im-infobereich-mit-s"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. In the notification area, Ctrl + click the Outlook icon
2. Click "Test E-mail AutoConfiguration"
3. Enter the profile password
4. Uncheck "Use Guessmart" and "Secure Guessmart Authentication"
5. Click "Test"

</div></div></div>In the Results tab, under "OAB URL" (Offline Address Book URL), the same cryptic folder name should appear at the end of the URL as on the Exchange Server under **C:\\Program Files\\Microsoft\\Exchange Server\\V14\\ClientAccess\\OAB**.  
In either case, the Offline Address Book must be relinked. Either try to fix each error individually, or recreate the default Offline Address Book.  
  
See → [Exchange Offline Address Book](https://wiki.eidolf.de/index.php/Exchange_Offlineadressbuch "Exchange Offlineadressbuch")