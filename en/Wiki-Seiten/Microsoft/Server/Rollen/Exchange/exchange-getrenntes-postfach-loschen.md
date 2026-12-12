---
title: Delete Disconnected Mailbox in Exchange
description: 
published: true
date: 2023-12-31T14:33:42.570Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:33:39.476Z
---

# Delete Disconnected Mailbox in Exchange

<div class="vector-body" id="bkmrk-guid-der-mailbox-her"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. Find the GUID of the mailbox ```
    get-mailboxstatistics -database "Mailbox Database Name" | Where{ $_.DisconnectDate -ne $null } | fl dis*,leg*,Ident*
    ```
2. Query again with the GUID from step 1 ```
    $test=get-mailboxstatistics -database "Mailbox Database 123456778" | Where{ $_.DisconnectDate -ne $null -and ($_.Identity -like 'GUID') }
    ```
3. Delete the mailbox ```
    Remove-mailbox -database $test.database -storemailboxidentity $test.mailboxguidQuelle:
    ```

</div></div></div>Or with a single command if you have the user's GUID:

```
Remove-mailbox -database "Mailbox Database Name" -storemailboxidentity 'GUID'
```

  
  
Source

```
<a class="external free" href="http://www.roland-ehle.de/archives/939" rel="nofollow">http://www.roland-ehle.de/archives/939</a>
```
