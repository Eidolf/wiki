---
title: query-password-age
description: 
published: true
date: 2023-12-31T14:28:35.694Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:28:32.692Z
---

# Query Password Age

# <span class="mw-headline" id="bkmrk-additional-account-i-1">Additional Account Info</span>

See link [Additional Account Info](https://wiki.eidolf.de/index.php/Additional_Account_Info "Additional Account Info")

# <span class="mw-headline" id="bkmrk-dsquery-1">dsquery</span>

Enter the following command to write all users who have not changed their password for more than 30 days into a text file. You can increase the limit; otherwise it outputs only 100 entries by default.

```
dsquery user -stalepwd 30 > Benutzer.txt -limit 200
```
