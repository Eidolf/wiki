---
title: raspberry-pi
description: 
published: true
date: 2024-01-01T15:49:30.896Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:27:35.311Z
---

# Raspberry Pi

# <span class="mw-headline" id="bkmrk-fehler-1">Error</span>

## <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-fqdn-aufl%C3%B6sen-1">Resolving FQDN</span>

As I have read, this problem also occurs on other Ubuntu distributions.  
No **xxx.local** host can be reached via FQDN.

### <span id="bkmrk--1"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung-1">Solution</span>

In the file **/etc/nsswitch.conf**, change the following entry from  
`hosts: files mdns4_minimal [NOTFOUND=return]`  
to  
`hosts: files mdns4_minimal dns mdns4`.

### <span class="mw-headline" id="bkmrk-quelle-1">Source</span>
https://andrewgdotcom.wordpress.com/2007/09/28/avahi-and-dot-local-addresses-on-ubuntu-gutsy/
