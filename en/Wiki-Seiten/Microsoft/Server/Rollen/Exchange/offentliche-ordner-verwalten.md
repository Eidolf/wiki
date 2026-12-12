---
title: Manage Public Folders
description: 
published: true
date: 2023-12-31T14:34:10.691Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:34:07.485Z
---

# Manage Public Folders

# <span class="mw-headline" id="bkmrk-ordner-anlegen-1">Create Folders</span>

Creating folders works via the Exchange Management Console under Tools --&gt; Public Folder Management Console.

# <span class="mw-headline" id="bkmrk-ordner-berechtigunge-1">Folder Permissions</span>

In Exchange 2007/10, permissions for individual folders can only be set retroactively via the Exchange Shell.

<div class="vector-body" id="bkmrk-abfrage-und-ausgabe-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">- Query and output the permissions of a specific public folder to a text file

</div></div></div>```
Get-PublicFolderClientPermission -Identity "\öffentlicherOrdnername\BeispielUnterordner" |fl > c:\PFAccess.txt
```

<div class="vector-body" id="bkmrk-hinzuf%C3%BCgen-von-einem"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">- Add a user with Editor permissions

</div></div></div>```
add-PublicFolderClientPermission -Identity "\öffentlicherOrdnername\BeispielUnterordner" -AccessRights Editor -user Benutzername
```

The access rights are as follows: Owner | Editor | Reviewer

## <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://technet.microsoft.com/en-us/library/bb310789.aspx" rel="nofollow">http://technet.microsoft.com/en-us/library/bb310789.aspx</a>
```

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-verwalten-%C3%BCber-shell-1">Manage via Shell</span>

## <span class="mw-headline" id="bkmrk-quelle%3A-3">Source:</span>

```
<a class="external free" href="http://www.msxfaq.de/howto/e2k7pfmanagement.htm" rel="nofollow">http://www.msxfaq.de/howto/e2k7pfmanagement.htm</a>
```
