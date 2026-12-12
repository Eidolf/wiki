---
title: skype-for-business-2019
description: 
published: true
date: 2023-12-31T12:04:25.357Z
tags: 
editor: markdown
dateCreated: 2023-12-31T11:55:35.748Z
---

# Skype for Business 2019

## <span class="mw-headline" id="bkmrk-migration-1">Migration</span>

[Migration to Skype for Business 2019](https://wiki.eidolf.de/index.php/Migration_zu_Skype_for_Business_2019 "Migration to Skype for Business 2019")

## <span class="mw-headline" id="bkmrk-fehler-1">Errors</span>

### <span class="mw-headline" id="bkmrk-skype-adressbuch-kan-1">Skype address book cannot be searched</span>

#### <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>
https://ucsorted.com/2017/07/31/skype-federation-search-stops-working-event-id-62044/

### <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-festplatte-l%C3%A4uft-vol-1">Hard disk fills up</span>

Once again Microsoft has made things worse. Apparently since S4B 2019 there is no longer Windows Fabric, but now Microsoft Azure Service Fabric.  
Unfortunately, this does not fix one problem, which is a hard disk filling up with performance logs that do not overwrite themselves.  
From what I have read, there is also no way to enable it via a switch, so you simply have to delete the logs manually or via a script.  
  
The paths in which the logs grow unchecked are the following

- C:\\ProgramData\\Microsoft\\SF\\Log\\PerformanceCountersBinaryArchive
- C:\\ProgramData\\Microsoft\\SF\\Log\\PerformanceCounters\_WindowsFabricPerfCounter

A script for automatic deletion via a scheduled task can be found in the link. This is also where I got my information.  
One more note about the script: it is built exclusively as a function, so you have to add the call to the function yourself below it.

#### <span class="mw-headline" id="bkmrk-quelle%3A-3">Source:</span>
https://www.ucmadscientist.com/fabric-circular-logging-for-skype-for-business-2019/
