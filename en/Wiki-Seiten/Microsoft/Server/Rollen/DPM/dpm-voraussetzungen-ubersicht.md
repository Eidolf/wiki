---
title: DPM Requirements Overview
description: 
published: true
date: 2023-12-31T14:32:33.941Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:32:30.522Z
---

# DPM Requirements Overview

The RTM of DPM 2010 has been finished since mid-April and is also available as an evaluation version for free download. There is quite a bit to know about DPM — here is an attempt at a quick overview of the most important system requirements and additional information about DPM 2010!

DPM 2010 Download:

<div class="vector-body" id="bkmrk-verf%C3%BCgbar-nur-als-x6"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Available only as x64
- In the "Main Languages"; i.e. English, German, etc.
- Download Microsoft System Center Data Protection Manager 2010 today
- Soon on TechNet and MSDN (for availability, see also The Right Tools for the Job = SCE 2010 + DPM 2010 and DPM 2010 on MVLS)

</div></div></div>DPM 2010 Requirements and Planning:

<div class="vector-body" id="bkmrk-hardware%3A-cpu-%3E-1ghz"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Hardware: CPU &gt; 1GHz, &gt; 2GB RAM (recommended: 2GHz, 4GB RAM – that makes sense solely because of SQL Reporting Services…)
- DPM installation: 410MB Program Files, 900 MB DB, 2.7GB system drive. Hardware requirements
- Storage pool: 1.5x (recommended: 2–3x) the protected files, see also Planning the Storage Pool.
- In addition to local hard drives, the following storage systems can be used as a storage pool: <dl><dd>Direct attached storage (DAS)</dd><dd>Fibre Channel storage area network (SAN)</dd><dd>iSCSI storage device</dd></dl>

</div></div></div>(as usual under Windows: max. 2TB for MBR disks, max. 17TB for GPT dynamic disks)

<div class="vector-body" id="bkmrk-dpm-muss-auf-einem-d"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- DPM must run on a dedicated server that serves a single purpose and must not be a domain controller or an application server. Operating system requirements for DPM servers
- Permanent connectivity with the protected servers and desktop computers is required for the DPM server – probably obvious… Network requirements
- The DPM server must not be the management server for Microsoft Operations Manager (MOM) or Microsoft System Center Operations Manager.
- DPM can also run as a virtual machine and use VHDs (sure, mentioned here again for completeness, however:)
- A practical tip: so that DPM 2010 can "look inside" virtual machines (VHD files) and restore files from them, Microsoft recommends installing DPM on a Windows Server with the Hyper-V role enabled. Then this capability of DPM 2010 can be used.

</div></div></div>DPM 2010 Installation:

<div class="vector-body" id="bkmrk-ev.-m%C3%BCssen-sie-vor-d"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- You may need to install KB940349 before installation: Software requirements for DPM servers – this note was for DPM 2007. We will see whether that is actually required for DPM 2010…
- DPM installs the required software packages WDS, .NET 2.0, IIS, etc. In general, it is recommended to install the "Application Server" role beforehand. If no dedicated SQL Server is used, DPM includes the Standard Edition of SQL Server 2008 and SQL Reporting Services.
- Before installing DPM, you must log on to the computer as a domain user who is a member of the local Administrators group.
- After installing DPM, you must be logged on as a domain user with administrative access to use the DPM Administrator Console. Security requirements

</div></div></div># <span class="mw-headline" id="bkmrk-quelle%3A">Source:</span>

```
<a class="external free" href="http://blogs.technet.com/b/austria/archive/2010/05/22/system_2d00_center_2d00_data_2d00_protection_2d00_manager_2d00_2010_2d00_uberblick.aspx" rel="nofollow">http://blogs.technet.com/b/austria/archive/2010/05/22/system_2d00_center_2d00_data_2d00_protection_2d00_manager_2d00_2010_2d00_uberblick.aspx</a>
```