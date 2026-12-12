---
title: cloudmark-antispam-keine-aktualisierung
description: 
published: true
date: 2023-12-31T13:35:41.130Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:35:38.027Z
---

# Cloudmark Antispam No Update

All modules update properly, only the antispam module (Cloudmark) does not.

<div class="vector-body" id="bkmrk-%C3%9Cberpr%C3%BCfen-ob-ein-pr"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Check whether a proxy server is configured and does not require authentication.
2. If this is the case --&gt; Policy Management --&gt; Global Settings --&gt; Module Options --&gt; Disable proxy server
3. As a test, also disable authentication

</div></div></div>Since the Cloudmark module apparently requires authentication, a proxy cannot pass an anonymous user to the update site  
If necessary, also restart these services:

<div class="vector-body" id="bkmrk-%22-forefront-protecti"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. "Forefront Protection Controller" should also restart the next services, otherwise do it manually
2. "Exchange Transport"
3. "Exchange Information Store"

</div></div></div>Link:

```
<a class="external free" href="http://social.technet.microsoft.com/Forums/en/forefrontexchange/thread/b35414f4-e80b-42ff-92d6-b996af6913a0" rel="nofollow">http://social.technet.microsoft.com/Forums/en/forefrontexchange/thread/b35414f4-e80b-42ff-92d6-b996af6913a0</a>
```
