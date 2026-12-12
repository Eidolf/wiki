---
title: Automatic Admin Login
description: 
published: true
date: 2025-06-27T16:06:04.454Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:28:25.658Z
---

# Automatic Admin Login

To perform an automatic login, which only makes sense if a single user (administrator) exists on this computer, set the key **Admin Auto Login** to **1** in the registry under

- Hkey\_lokal\_machine -> Software -> Microsoft -> Windows NT -> CurrentVersion -> winlogon

or

- Start > Run > enter **control userpasswords2**

this opens User Accounts. In User Accounts, uncheck **Users must enter a user name and password to use this computer**. This opens the Automatic Logon window, where you can enter the corresponding user name and password that should be logged in automatically at startup.

Source:

http://www.administrator.de/index.php?content=27545
