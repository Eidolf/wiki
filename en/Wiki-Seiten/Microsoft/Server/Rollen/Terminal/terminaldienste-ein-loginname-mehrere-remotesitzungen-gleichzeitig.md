---
title: Terminal Services One Login Name Multiple Simultaneous Remote Sessions
description: 
published: true
date: 2025-07-24T15:02:37.871Z
tags: rdp
editor: markdown
dateCreated: 2023-12-31T14:37:03.183Z
---

For a user who wants to run multiple simultaneous RDP sessions to a server, either the Local Group Policy must be changed or an option must be changed under Terminal Services Configuration on a terminal server.

  
Local Group Policy ( Local Group Policy Editor ):

`
Computer Configuration\Administrative Templates\Windows Components\Terminal Services\Terminal Server\Connections
`

Terminal Services Configuration:

`
General section > Edit Settings > Restict each user to a single session
`

## Source:

http://support.microsoft.com/kb/947723/en-us
