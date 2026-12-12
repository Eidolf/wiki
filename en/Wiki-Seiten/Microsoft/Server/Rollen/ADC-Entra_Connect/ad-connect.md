---
title: ad-connect
description: 
published: true
date: 2023-12-31T13:31:25.180Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:31:22.132Z
---

# AD Connect

# <span class="mw-headline" id="bkmrk-fehler-1">Error</span>

## <span class="mw-headline" id="bkmrk-indexoutofrangeexcep-1">IndexOutOfRangeException</span>

When installing AAD Connect version 1.1.819, the following error occurred.  
[![IndexOutofRange.png](https://wiki.eidolf.de/images/thumb/d/d0/IndexOutofRange.png/700px-IndexOutofRange.png)](https://wiki.eidolf.de/index.php/Datei:IndexOutofRange.png)  
German: **Der Index lag außerhalb des Bereichs. Er darf nicht negativ und kleiner als die Auflistung sein.** (English: *Index was out of range. Must be non-negative and less than the size of the collection.*)  
The server had been freshly installed beforehand because I previously had problems with leftover entries in the registry.

### <span id="bkmrk-"></span><span class="mw-headline" id="bkmrk-l%C3%B6sung%3A-1">Solution:</span>

I found the solution in the source, where an update process led to the same problem.  
Under the path **C:\\ProgramData\\AADConnect**, find **PersistedState.xml**.  
I did not have write permissions on the file, so I first had to grant them to the administrator account I was using.  
**The AAD Connect Wizard must be closed for the following steps!**  
Then open the file with a text editor and insert or replace the following (replace `lokale.domäne` with your own domain):

```
    <PersistedStateElement>
      <Key>IAdfsContext.TargetForestDomainName</Key>
      <Value>lokale.domäne,lokale.domäne</Value>
    </PersistedStateElement>
```

At the end, my file looked like this:

```
<?xml version="1.0" encoding="utf-8"?>
<PersistedStateContainer xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <StateVersion>2</StateVersion>
  <Elements>
    <PersistedStateElement>
      <Key>IAdfsContext.TargetForestDomainName</Key>
      <Value>lokale.domäne,lokale.domäne</Value>
    </PersistedStateElement>
    <PersistedStateElement>
      <Key>IAzureActiveDirectoryContext.TenantId</Key>
      <Value>{00000000-0000-0000-0000-000000000000}</Value>
    </PersistedStateElement>
  </Elements>
</PersistedStateContainer>
```

Of course, it is also possible that simply granting permissions to the administrator was already enough, but it definitely worked with the version above.

### <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="https://social.msdn.microsoft.com/Forums/en-US/6b94b062-9888-4c15-b9ed-5a9c71c718d7/error-after-update-111050-azure-ad-connect?forum=WindowsAzureAD" rel="nofollow">https://social.msdn.microsoft.com/Forums/en-US/6b94b062-9888-4c15-b9ed-5a9c71c718d7/error-after-update-111050-azure-ad-connect?forum=WindowsAzureAD</a>
```
