---
title: Windows 10
description: 
published: true
date: 2023-12-31T13:29:44.229Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:29:40.987Z
---

# Windows 10

# <span class="mw-headline" id="bkmrk-benutzer-automatisch-1">Sign in user automatically</span>

As far as I have seen so far, it only works on computers that are not joined to a domain; for domain-joined computers, see the source link.

<div class="vector-body" id="bkmrk-netplwiz%C2%A0unter-ausf%C3%BC"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Enter `netplwiz` in Run
2. Uncheck "Users must enter a user name and password to use this computer"
3. Enter username and password and save
4. After a restart, the login will be performed automatically.

</div></div></div>## <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="https://www.tenforums.com/tutorials/3539-sign-user-account-automatically-windows-10-startup.html" rel="nofollow">https://www.tenforums.com/tutorials/3539-sign-user-account-automatically-windows-10-startup.html</a>
```

# <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-tempor%C3%A4res-profil-wi-1">Temporary profile is loaded</span>

<div class="vector-body" id="bkmrk-melden-sie-sich-mit-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Log on to the system with an administrator account, but do not use the user account experiencing the issue.
2. Back up all data in the current user's profile folder if that profile folder still exists, and then delete the profile folder. By default, the profile is located at: %SystemDrive%\\Users\\Username
3. Click Start, type regedit in the Start Search box, and then press ENTER. <dl><dd>If you are prompted for an administrator password or for confirmation, type your password, or click Continue.</dd></dl>
4. Locate the following registry subkey: <dl><dd>`HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\ProfileList`</dd></dl>
5. Under the "ProfileList" subkey, delete the subkey named "SID.bak". <dl><dd>Note: SID is a placeholder for the security ID (SID) of the user account experiencing the issue. The "SID.bak" subkey should contain a "ProfileImagePath" registry entry that points to the original profile folder experiencing the issue.</dd></dl>
6. Exit Registry Editor.
7. Log off from the system.
8. Log on to the system again.

</div></div></div>## <span class="mw-headline" id="bkmrk-quelle%3A-3">Source:</span>

```
<a class="external free" href="https://support.microsoft.com/de-de/help/947242/a-temporary-profile-is-loaded-after-you-log-on-to-a-windows-vista-base" rel="nofollow">https://support.microsoft.com/de-de/help/947242/a-temporary-profile-is-loaded-after-you-log-on-to-a-windows-vista-base</a>
```
