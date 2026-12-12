---
title: PowerShell Queries
description: 
published: true
date: 2023-12-31T13:29:06.961Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:29:03.873Z
---

# PowerShell Queries

# <span class="mw-headline" id="bkmrk-ad%3A-1">AD:</span>

A user does not belong to the primary group "Domain Users"  
The following PowerShell query requires the [AD CMDlets](http://www.quest.com/powershell/activeroles-server.aspx%7CQuest) to be installed.

```
 # PrimaryGroupID for 'Domain Users' = 513
$users = Get-QADUser
foreach ($user in $users) 
{
    if ($user.PrimaryGroupId -ne 513) 
    {
        Write-Host $user.DisplayName " : " $user.DN
    }
}
```

The same in short form

```
# As a one-liner
Get-QADUser | %{if($_.PrimaryGroupId -ne 513){$_.DN}}
```

## <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://grinding-it-out.blogspot.com/2008/09/memberof-does-not-list-primary-group.html" rel="nofollow">http://grinding-it-out.blogspot.com/2008/09/memberof-does-not-list-primary-group.html</a>
```

# <span class="mw-headline" id="bkmrk-exchange">Exchange</span><span class="mw-editsection"><span class="mw-editsection-bracket">\[</span>[Edit](https://wiki.eidolf.de/index.php?title=Abfragen&action=edit&section=3 "Edit section: Exchange")<span class="mw-editsection-bracket">\]</span></span>

The following queries are run via the Exchange PowerShell.

  
**All e-mail addresses of an organization sorted by users, written to mail.txt file**

```
get-mailbox |fl displayname, emailaddresses > C:\Pfad\mail.txt
```

**All user mailboxes that contain Postmaster in one of their sender addresses**

```
get-mailbox |where-object {$_.EmailAddresses -like '*postmaster*'}
```