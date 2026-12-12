---
title: lync-client
description: 
published: true
date: 2023-12-31T13:30:15.429Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:30:12.118Z
---

# Lync Client

# <span class="mw-headline" id="bkmrk-webkonferenz-1">Web Conference</span>

If no Lync client is available, you can either use the Lync web service yourself or provide a contact with the web address to start a conference with them.

## <span class="mw-headline" id="bkmrk-sofortkonferenz-1">Meet Now</span>

Meet Now creates a link that you must manually provide to a conference partner, or you add the conference partners directly in Lync. I will limit the instructions to a web invitation, since adding a user to a Lync conference is self-explanatory.

### <span class="mw-headline" id="bkmrk-sofortkonferenz-erst-1">Create a Meet Now Conference:</span>

[![LyncClient01.jpg](https://wiki.eidolf.de/images/b/b8/LyncClient01.jpg)](https://wiki.eidolf.de/index.php/Datei:LyncClient01.jpg)

[![LyncClient02.jpg](https://wiki.eidolf.de/images/9/9c/LyncClient02.jpg)](https://wiki.eidolf.de/index.php/Datei:LyncClient02.jpg)

A new window opens, meaning the Meet Now conference has been created.

### <span class="mw-headline" id="bkmrk-link-abrufen%3A-1">Retrieve Link:</span>

[![LyncClient03.jpg](https://wiki.eidolf.de/images/b/bf/LyncClient03.jpg)](https://wiki.eidolf.de/index.php/Datei:LyncClient03.jpg)

[![LyncClient04.jpg](https://wiki.eidolf.de/images/4/4f/LyncClient04.jpg)](https://wiki.eidolf.de/index.php/Datei:LyncClient04.jpg)

[![LyncClient05.jpg](https://wiki.eidolf.de/images/c/c6/LyncClient05.jpg)](https://wiki.eidolf.de/index.php/Datei:LyncClient05.jpg)

The yellow-highlighted text is the link that must be sent to the other party.

### <span class="mw-headline" id="bkmrk-gegenseite-ruft-den--1">The Other Party Opens the Link:</span>

If the other party has a Lync client installed, it will open the conference. If no client is installed, an attempt is made to open the web page. The web page displays a certificate warning for all users who do not have the root certificate of my domain. Simply confirm a security exception.

[![LyncClient06.jpg](https://wiki.eidolf.de/images/thumb/b/b3/LyncClient06.jpg/500px-LyncClient06.jpg)](https://wiki.eidolf.de/index.php/Datei:LyncClient06.jpg)

Afterwards, two types of windows may appear; in both cases, "force" joining via the browser.

[![LyncClient07.jpg](https://wiki.eidolf.de/images/thumb/8/8a/LyncClient07.jpg/500px-LyncClient07.jpg)](https://wiki.eidolf.de/index.php/Datei:LyncClient07.jpg)

[![LyncClient08.jpg](https://wiki.eidolf.de/images/thumb/1/13/LyncClient08.jpg/500px-LyncClient08.jpg)](https://wiki.eidolf.de/index.php/Datei:LyncClient08.jpg)

### <span class="mw-headline" id="bkmrk-plugin-installieren%3A-1">Install Plugin:</span>

After the link is opened by the guest, another security warning appears because the page switches to another one to install a plugin. Allow and install this plugin.

[![LyncClient09.jpg](https://wiki.eidolf.de/images/thumb/6/6f/LyncClient09.jpg/500px-LyncClient09.jpg)](https://wiki.eidolf.de/index.php/Datei:LyncClient09.jpg)

### <span class="mw-headline" id="bkmrk-gast-anmeldung-1">Guest Sign-In</span>

The guest simply enters any alias and confirms with "Join the meeting"

[![LyncClient10.jpg](https://wiki.eidolf.de/images/thumb/9/9e/LyncClient10.jpg/500px-LyncClient10.jpg)](https://wiki.eidolf.de/index.php/Datei:LyncClient10.jpg)

Afterwards the guest is connected and sees the following window (the chat window was opened separately)

[![LyncClient11.jpg](https://wiki.eidolf.de/images/thumb/8/84/LyncClient11.jpg/500px-LyncClient11.jpg)](https://wiki.eidolf.de/index.php/Datei:LyncClient11.jpg)

From the Lync side it looks as follows

[![LyncClient12.jpg](https://wiki.eidolf.de/images/thumb/b/b6/LyncClient12.jpg/500px-LyncClient12.jpg)](https://wiki.eidolf.de/index.php/Datei:LyncClient12.jpg)

You can now chat, conduct audio communication, and present with the guest.

## <span id="bkmrk--12"></span><span class="mw-headline" id="bkmrk-erzwungener-beitritt-1">Forced Join via Web Browser</span>

If the URL is e.g. **https://meet.contoso.com/Vorname.Nachname/6H89DRE**  
Then you can use **?=sl1** to force joining via the web even if S4B/Lync is installed  
The URL would look as follows **https://meet.contoso.com/Vorname.Nachname/6H89DRE?=sl1**
