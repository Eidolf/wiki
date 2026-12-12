---
title: Install SCOM Agent
description: 
published: true
date: 2023-12-31T13:35:09.409Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:35:06.432Z
---

# Install SCOM Agent

Follow these steps for a proper installation of the SCOM agent.

<div class="vector-body" id="bkmrk-zertifikat-f%C3%BCr-den-g"><div class="mw-body-content mw-content-ltr" dir="ltr" id="bkmrk-zertifikat-f%C3%BCr-den-g-1" lang="en"><div class="mw-parser-output">1. Create a certificate for the desired server and then export it with the private key to a file.
2. Create a complete package with the following contents. 
    - MOM Agent with updates 32/64 bit
    - MOMCERTIMPORT.exe 32/64 bit
    - Root certificate of the local certification authority
3. Copy the server certificate and the complete package to the target server.
4. Open the Certificates MMC and add Computer certificates
5. Import the server certificate into Personal computer certificates
6. Import the root certificate into Trusted Root Certification Authorities
7. Install the agent 
    - Specify the domain of the SCOM server
    - Specify the path to the SCOM or SCOM gateway server
8. In the Certificates MMC under Operations Manager, verify whether the correct certificate is present; otherwise change it to the new one.
9. Run MOMCERTIMPORT " MOMCERTIMPORT.exe ServerCertificateName "
10. Restart the System Center Management service
11. In the System Center Operations Manager Console, activate the added server (found under Administration --&gt; Pending Management)

</div></div></div>
