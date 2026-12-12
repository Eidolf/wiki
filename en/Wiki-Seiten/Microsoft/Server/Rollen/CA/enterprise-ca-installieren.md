---
title: Install Enterprise CA
description: 
published: true
date: 2025-06-27T14:24:21.455Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:31:26.726Z
---

# Install Enterprise CA

1. Open Server Manager
2. Add Roles and Features
![install-enterprise-ca_001.png](/media/install-enterprise-ca_001.png)
3. Add role 
![install-enterprise-ca_002.png](/media/install-enterprise-ca_002.png)
4. Select server for Enterprise CA  
![install-enterprise-ca_003.png](/media/install-enterprise-ca_003.png)
5. Select Active Directory Certificate Services  
![install-enterprise-ca_004.png](/media/install-enterprise-ca_004.png)
6. Additionally select Certification Authority Web Enrollment as a role service 
![install-enterprise-ca_005.png](/media/install-enterprise-ca_005.png)
7. Overview of selected roles  
![install-enterprise-ca_006.png](/media/install-enterprise-ca_006.png)
8. Web Enrollment installs IIS  
![install-enterprise-ca_007.png](/media/install-enterprise-ca_007.png)
9. For IIS role services, everything needed should already be selected 
![install-enterprise-ca_008.png](/media/install-enterprise-ca_008.png)
10. As always, I check "Restart the destination server automatically if required" (it is not needed, though) 
![install-enterprise-ca_009.png](/media/install-enterprise-ca_009.png)
11. Once the installation finishes, configure AD Certificate Services  
![install-enterprise-ca_010.png](/media/install-enterprise-ca_010.png)
12. A Domain Administrator or a user with the specifically required permissions is used for the installation 
![install-enterprise-ca_011.png](/media/install-enterprise-ca_011.png)
13. Select both roles to configure  
![install-enterprise-ca_012.png](/media/install-enterprise-ca_012.png)
14. Select Enterprise CA
![install-enterprise-ca_013.png](/media/install-enterprise-ca_013.png)
15. Select Subordinate CA (Sub-CA)  
![install-enterprise-ca_014.png](/media/install-enterprise-ca_014.png)
16. Create a new private key  
![install-enterprise-ca_015.png](/media/install-enterprise-ca_015.png)
17. Select encryption strength 4096 / SHA256  
![install-enterprise-ca_016.png](/media/install-enterprise-ca_016.png)
18. Name the certification authority, otherwise the computer name will be included  
![install-enterprise-ca_017.png](/media/install-enterprise-ca_017.png)
19. Since the Root CA is not in a domain, a request must be created that can then be submitted 
![install-enterprise-ca_018.png](/media/install-enterprise-ca_018.png)
20. Leave the default settings for the databases 
![install-enterprise-ca_019.png](/media/install-enterprise-ca_019.png)
21. Configuration results  
![install-enterprise-ca_020.png](/media/install-enterprise-ca_020.png)
22. Open the Root CA  
![install-enterprise-ca_021.png](/media/install-enterprise-ca_021.png)
23. Submit a new request  
![install-enterprise-ca_022.png](/media/install-enterprise-ca_022.png)
24. Submit the request that was just created
![install-enterprise-ca_023.png](/media/install-enterprise-ca_023.png)
25. Pending request, issue it  
![install-enterprise-ca_024.png](/media/install-enterprise-ca_024.png)
26. Save the issued certificate as a file 
![install-enterprise-ca_025.png](/media/install-enterprise-ca_025.png)
27. The wizard opens  
![install-enterprise-ca_026.png](/media/install-enterprise-ca_026.png)
28. Save as a .p7b file including all required certificates 
![install-enterprise-ca_027.png](/media/install-enterprise-ca_027.png)
29. Select save path  
![install-enterprise-ca_028.png](/media/install-enterprise-ca_028.png)
30. Finish  
![install-enterprise-ca_029.png](/media/install-enterprise-ca_029.png)
31. Open MMC on the management workstation 
![install-enterprise-ca_030.png](/media/install-enterprise-ca_030.png)
32. Add snap-in  
![install-enterprise-ca_031.png](/media/install-enterprise-ca_031.png)
33. Select Certificates snap-in 
![install-enterprise-ca_032.png](/media/install-enterprise-ca_032.png)
34. Select Computer account  
![install-enterprise-ca_033.png](/media/install-enterprise-ca_033.png)
35. Enter the Enterprise CA server
![install-enterprise-ca_034.png](/media/install-enterprise-ca_034.png)
36. Expand and under Trusted Root Certification Authorities, select Import 
![install-enterprise-ca_035.png](/media/install-enterprise-ca_035.png)
37. The wizard opens  
![install-enterprise-ca_036.png](/media/install-enterprise-ca_036.png)
38. Select the Root CA certificate  
![install-enterprise-ca_037.png](/media/install-enterprise-ca_037.png)
39. Verify target certificate store 
![install-enterprise-ca_038.png](/media/install-enterprise-ca_038.png)
40. Next and Finish
41. Copy the .crt certificate and the CRL from the Root CA 
![install-enterprise-ca_039.png](/media/install-enterprise-ca_039.png)
42. Place the copied files on the Sub CA under inetpub\\wwwroot\\CertData 
![install-enterprise-ca_040.png](/media/install-enterprise-ca_040.png)
![install-enterprise-ca_041.png](/media/install-enterprise-ca_041.png)
43. On the Sub-CA, the .p7b certificate issued by the Root CA can now be installed 
![install-enterprise-ca_042.png](/media/install-enterprise-ca_042.png)
44. If errors occur in the previous step, you can also install the certificate with the following command 
![install-enterprise-ca_042-01.png](/media/install-enterprise-ca_042-01.png)
45. Continue with [enterprise-ca-konfigurieren](/en/Wiki-Seiten/Microsoft/Server/Rollen/CA/enterprise-ca-konfigurieren)
