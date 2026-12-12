---
title: Configure Root CA
description: 
published: true
date: 2025-06-27T15:04:00.764Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:31:44.810Z
---

# Configure Root CA

1. Open Certification Authority.
2. Open the properties of the Certification Authority  
![settings-root-ca_001.png](/media/settings-root-ca_001.png)
3. Under Extensions, add a CRL Distribution Point  
![settings-root-ca_002.png](/media/settings-root-ca_002.png)
4. Specify the http path to the server (create DNS entry)  
![settings-root-ca_003.png](/media/settings-root-ca_003.png)
5. Insert **CaName**  
![settings-root-ca_004.png](/media/settings-root-ca_004.png)
6. Insert **CRLNameSuffix**  
![settings-root-ca_005.png](/media/settings-root-ca_005.png)
7. Insert **DeltaCRLAllowed** 
![settings-root-ca_006.png](/media/settings-root-ca_006.png)
8. Append **.crl** 
![settings-root-ca_007.png](/media/settings-root-ca_007.png)
9. Include the newly added path in the CRL and CDP extension 
![settings-root-ca_008.png](/media/settings-root-ca_008.png)
10. Do not perform the prompted restart of the service
11. Now add Authority Information Access 
![settings-root-ca_009.png](/media/settings-root-ca_009.png)
12. Specify the http path to the server 
![settings-root-ca_010.png](/media/settings-root-ca_010.png)
13. Insert **ServerDNSName**  
![settings-root-ca_011.png](/media/settings-root-ca_011.png)
14. Insert an underscore  
![settings-root-ca_012.png](/media/settings-root-ca_012.png)
15. Insert **CaName** 
![settings-root-ca_013.png](/media/settings-root-ca_013.png)
16. Insert **CertificateName**  
![settings-root-ca_014.png](/media/settings-root-ca_014.png)
17. Append **.crt** 
![settings-root-ca_015.png](/media/settings-root-ca_015.png)
18. Include the newly added path in the AIA extension  
![settings-root-ca_016.png](/media/settings-root-ca_016.png)
19. Now perform the prompted restart of the service
20. Open the properties of Revoked Certificates  
![settings-root-ca_017.png](/media/settings-root-ca_017.png)
21. Increase the publication interval to one year  
![settings-root-ca_018.png](/media/settings-root-ca_018.png)
22. Publish the CRL  
![settings-root-ca_019.png](/media/settings-root-ca_019.png)
![settings-root-ca_020.png](/media/settings-root-ca_020.png)
23. Open the settings of the Certification Authority again
![settings-root-ca_001.png](/media/settings-root-ca_001.png)
24. Under General, view the certificate 
![settings-root-ca_021.png](/media/settings-root-ca_021.png)
25. On the Details tab, copy the certificate to a file
![settings-root-ca_022.png](/media/settings-root-ca_022.png)
26. Skip the welcome page
![settings-root-ca_023.png](/media/settings-root-ca_023.png)
27. Select DER encoded and click Next
![settings-root-ca_024.png](/media/settings-root-ca_024.png)
28. Enter the **UNC** path to save the certificate and do not forget the **.cer** extension
![settings-root-ca_025.png](/media/settings-root-ca_025.png)
29. On the RootCA under `C:\Windows\System32\CertSrv\CertEnroll`, copy and back up the two files; these are needed for the intermediate certification authority
![settings-root-ca_026.png](/media/settings-root-ca_026.png)
30. The Root CA is set up and now it is time for the intermediate certification authority.
