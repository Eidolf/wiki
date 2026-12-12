---
title: Temporary Profile Is Constantly Loaded
description: 
published: true
date: 2023-12-31T14:29:16.829Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:29:13.830Z
---

# Temporary Profile Is Constantly Loaded

If no user folder exists anymore, the security settings of the server folder have been checked, and no system files (temp files) are present in the roaming profile stored on the server, delete the profile from the registry on the client.

```
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\WindowsNT\CurrentVersion\ProfileList\S-1-5-21....
```

  
  
Source:

```
<a class="external free" href="http://blog.tech4him.com/2009/09/windows-7-and-the-dreaded-temp-profile/" rel="nofollow">http://blog.tech4him.com/2009/09/windows-7-and-the-dreaded-temp-profile/</a>
```
