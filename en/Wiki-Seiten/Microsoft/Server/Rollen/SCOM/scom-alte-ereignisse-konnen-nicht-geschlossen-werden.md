---
title: SCOM Old Events Cannot Be Closed
description: 
published: true
date: 2023-12-31T13:35:13.916Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:35:10.947Z
---

# SCOM Old Events Cannot Be Closed

Old entries are displayed in the SCOM console; when clicking on them, an error message "Object not found" appears.  
  
Solution:  
Change the shortcut path to the exe to \[ "C:\\Program Files\\System Center Operations Manager 2007\\Microsoft.MOM.UI.Console.exe" /clearcache \]  
This clears the local cache on every restart. Once the old entries are cleared, you can set it back to the default.