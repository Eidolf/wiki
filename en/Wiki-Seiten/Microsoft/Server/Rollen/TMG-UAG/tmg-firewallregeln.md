---
title: TMG Firewall Rules
description: 
published: true
date: 2026-06-24T16:16:44.004Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:36:30.243Z
---

# TMG Firewall Rules

# WebDAV with SSL in DMZ

1. Create a publishing rule with the following settings
2. To tab: Specify target server with IP address, check "Forward the original host header instead of the actual one", origin is the original client
3. Link translation: Apply link translation for this rule
4. Authentication delegation: No delegation, but client may authenticate directly
5. Public name: Specify the name accessed from outside here.
6. Paths: Same as internal and specify the virtual directory, e.g. `" /VirtuellesVerzeichnis "`
7. Bridging: Redirect requests to SSL port with default port (443)
8. Users: Add All Users
9. Listener:
	9.1. Networks: Specify either External or a direct IP
  9.2. Connections: SSL connection 443
  9.3. Certificates: Assign a certificate to each IP (issued server certificate for the external address)
  9.4. Authentication: No authentication
