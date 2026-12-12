---
title: root-ca-installieren
description: 
published: true
date: 2025-06-27T14:56:14.281Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:31:40.319Z
---

# Install Root CA

1. Open Server Manager
2. Add roles and features  
![install-root-ca_001.png](/media/install-root-ca_001.png)
3. Add role 
![install-root-ca_002.png](/media/install-root-ca_002.png)
4. Select server  
![install-root-ca_003.png](/media/install-root-ca_003.png)
5. Select only Active Directory Certificate Services 
![install-root-ca_004.png](/media/install-root-ca_004.png)
6. Skip features
7. Skip information
8. Check only Certification Authority 
![install-root-ca_005.png](/media/install-root-ca_005.png)
9. I always check automatic restart (optional)  
![install-root-ca_006.png](/media/install-root-ca_006.png)
10. Click the flag and continue to "Configure AD Certificate Service..."  
![install-root-ca_007.png](/media/install-root-ca_007.png)
11. Specify local administrator credentials, since we are not creating an Enterprise CA 
![install-root-ca_008.png](/media/install-root-ca_008.png)
12. Select Certification Authority  
![install-root-ca_009.png](/media/install-root-ca_009.png)
13. Select Standalone CA  
![install-root-ca_010.png](/media/install-root-ca_010.png)
14. Select Root CA  
![install-root-ca_011.png](/media/install-root-ca_011.png)
15. Create a new private key 
![install-root-ca_012.png](/media/install-root-ca_012.png)
16. Select SHA256 with RSA4096 (RSA2048 is also still sufficient)
![install-root-ca_013.png](/media/install-root-ca_013.png)
17. Assign CA name  
    \*CN=Any  
    \*O=Company name  
    \*C=Country  
    ![install-root-ca_014.png](/media/install-root-ca_014.png)
18. Enter validity period, 20 years is a good standard 
![install-root-ca_015.png](/media/install-root-ca_015.png)
19. Database paths can be left at default 
![install-root-ca_016.png](/media/install-root-ca_016.png)
20. Overview of settings  
![install-root-ca_017.png](/media/install-root-ca_017.png)
21. Finish with "Close"  
![install-root-ca_018.png](/media/install-root-ca_018.png)
22. Continue with [root-ca-konfigurieren](/en/Wiki-Seiten/Microsoft/Server/Rollen/CA/root-ca-konfigurieren)
