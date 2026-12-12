---
title: Cloudflare
description: 
published: true
date: 2025-01-24T16:12:20.753Z
tags: cdn, dns, authentication, hosting, proxy, vpn
editor: markdown
dateCreated: 2025-01-24T16:10:29.447Z
---

# Entra ID Authentication
## Setup
The setup of Zero Trust Entra ID authentication is very well described here:
https://developers.cloudflare.com/cloudflare-one/identity/idp-integration/entra-id/

## Updating the Trust Relationship
Below is a description in case the client secret for the trust relationship has expired.
1. In the Cloudflare Zero Trust settings > Authentication, click Edit on Azure AD under Login methods.
![cloudflare-entraid_001.png](/media/cloudflare-entraid_001.png)
2. In Entra ID under App registrations, find the Cloudflare authentication app and click ***Certificates & secrets***.
![cloudflare-entraid_002.png](/media/cloudflare-entraid_002.png)
3. Issue a new client secret.
![cloudflare-entraid_002.png](/media/cloudflare-entraid_003.png)
4. Copy the secret.
![cloudflare-entraid_002.png](/media/cloudflare-entraid_004.png)
5. Replace the ***App-Secret*** key in the Cloudflare portal.
![cloudflare-entraid_002.png](/media/cloudflare-entraid_005.png)
6. Finally, run a connection test using the Test button.