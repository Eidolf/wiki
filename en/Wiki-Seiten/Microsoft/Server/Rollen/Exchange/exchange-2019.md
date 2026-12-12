---
title: Exchange 2019
description: Everything about Exchange Server 2019
published: true
date: 2026-05-13T13:48:23.649Z
tags: microsoft, exchange, office365, e-mail
editor: markdown
dateCreated: 2025-07-18T16:21:56.178Z
---

# Installation
> This Exchange 2019 installation guide also includes an upgrade from an Exchange 2016 environment and is therefore somewhat mixed in structure.
> At the time of writing, it is actually outdated since support for 2019 also ends in October 2025.
> Really, this guide is only being written as preparation for the upgrade to Exchange SE, which I will no longer use privately though.
> I do cover the correct prerequisites, but in the end I will not use the recommended values. Just provide plenty of resources for Exchange — Microsoft products are getting extremely hungry again.
{.is-info}

## Prerequisites

### Hard Drives
Separate drives should exist for the following areas
- Operating system (C:) 80GB - NTFS
- Exchange application (E:) 130GB - NTFS
- Exchange databases and database logs (F:) 130GB - ReFS 
- Exchange application / web logs (G:) 30GB - ReFS
- Exchange queue (H:) 20GB - ReFS
> In my view, this is the minimum split to achieve reasonably good performance.
> For business use, I would split it even further, e.g. one drive per database and separate out the corresponding logs.
> Furthermore, separate the logs between application and web services.
> Details can be found at Microsoft https://learn.microsoft.com/de-de/exchange/plan-and-deploy/deployment-ref/storage-configuration
{.is-warning}

![ex2019-install-001.png](/media/ex2019-install-001.png)

### Pagefile
On Exchange 2019, the pagefile should be set manually and not automatically managed by the system.
The pagefile should be 25% of RAM.
With **64GB** of RAM, that is **16GB**

#### Source:
https://www.alitajran.com/configure-pagefile-exchange-server/

### Software and Roles
Microsoft itself suggests using a Server Core installation for Exchange, but I find it too risky or cumbersome not to have all tools directly on the server in case of an error.

**.Net Framework 4.8** is installed and supported by default.
<sub>see MS supportability matrix > https://learn.microsoft.com/de-de/exchange/plan-and-deploy/supportability-matrix#net-framework</sub>

For role installation, I have a script that checks whether the required roles are already present or need to be installed, so it is also suitable for installing missing roles afterwards.

[Exchange-2019-Roles-Features.ps1](https://github.com/Eidolf/Public-Scripts/blob/main/Exchange/Exchange-2019-Roles-Features.ps1){target=_blank}
> Takes some time and may stay at a single percentage for a very long time — just let it run since there is no individual check of each role.
{.is-info}

The following software must also be installed.
- [Unified Communications Managed API 4.0 Runtime](https://www.microsoft.com/en-us/download/details.aspx?id=34992){target=_blank}
- [Visual C++ Redistributable Packages for Visual Studio 2013](https://www.microsoft.com/en-us/download/details.aspx?id=40784){target=_blank}
- [URL Rewrite in 64bit](https://www.iis.net/downloads/microsoft/url-rewrite){target=_blank} (The web server should be installed for this, so install the roles first)

### Active Directory

Active Directory typically needs to be prepared for a new Exchange server, which I will cover in the next section.
My existing AD 2022 environment is supported.
<sub> see MS supportability matrix > https://learn.microsoft.com/de-de/exchange/plan-and-deploy/supportability-matrix#supported-active-directory-environments </sub>

> A forest functional level lower than 2012 R2 is not supported and must first be brought up to date.
{.is-warning}

## AD Preparation
Exchange installations require an AD schema extension, which I have described under Exchange 2016 > Update > Step 2.
I am linking it here since the procedure is the same.
[Exchange-2016#update](/en/Wiki-Seiten/Microsoft/Server/Rollen/Exchange/exchange-2016#update)

## Installation
1. Stop Defender / installed antivirus real-time protection.<span style="color:red">
This is not a recommendation from me and everyone should decide for themselves whether to take the risk.
Personally, during many Exchange installations I experienced severe time delays due to active antivirus programs,
and I want to eliminate this source of errors.</span>
2. Start the Exchange Installation Wizard and accept the license terms (I disable diagnostic data)
![exchange2019-001.png](/media/exchange2019-001.png)
![exchange2019-002.png](/media/exchange2019-002.png)
3. Under "Recommended Settings" I personally also choose not to send data to MS.
![exchange2019-003.png](/media/exchange2019-003.png)
4. The following roles are enabled
- Mailbox role
- Management tools <sup>(automatically selected by the Mailbox role)</sup>
- Automatically install roles and features
![exchange2019-004.png](/media/exchange2019-004.png)
5. Choose the installation path; for me it is **drive "E:"**, <br> I do not shorten the path so that for any scripts I only need to change the drive letter.
![exchange2019-005.png](/media/exchange2019-005.png)
6. Antivirus remains enabled.
![exchange2019-006.png](/media/exchange2019-006.png)
7. Now the prerequisites are checked and installed.
![exchange2019-007.png](/media/exchange2019-007.png)
8. After the check, click Install
![exchange2019-008.png](/media/exchange2019-008.png)
9. Complete the installation, re-enable antivirus real-time protection, and reboot.
![exchange2019-009.png](/media/exchange2019-009.png)

# Setup
## Time Zone and License
1. Configure basic settings of the Exchange Admin Center
![exchange2019-010.png](/media/exchange2019-010.png)
2. The installation detects existing installations and is immediately integrated afterwards as an additional Exchange without any function.
![exchange2019-011.png](/media/exchange2019-011.png)
3. First of all, I enter the license key
![exchange2019-025.png](/media/exchange2019-025.png)
> During the Exchange SE installation, this step could not be completed with the setup key.
> Here the following command had to be run with PowerShell
> `Set-ExchangeServer NeuerEXServername -ProductKey SetupKeyausAdminLizenzPortal`
> Then, as indicated, restart the **Microsoft Exchange Information Store**
{.is-info}

## Certificate
1. In my case, I am creating a new certificate for the web server because it is about to expire; otherwise import the previous one on the new server. How to create a certificate on Exchange is documented everywhere, but here I captured it once with screenshots.
1.1. Click the plus sign under Certificates
![exchange2019-012.png](/media/exchange2019-012.png)
1.2. Create a request for a certification authority
![exchange2019-013.png](/media/exchange2019-013.png)
1.3. Set the friendly name; I choose the existing one.
![exchange2019-014.png](/media/exchange2019-014.png)
1.4. In my case it is not a wildcard certificate, so click Next.
![exchange2019-015.png](/media/exchange2019-015.png)
1.5. Select storage location on the server; the CSR is stored directly on the Exchange server and not necessarily where the console was opened. In the example, I clicked Browse and selected the new Exchange server **EIDEX02**.
Addendum: Recently, downloading the request file is no longer done exclusively on the server, but is instead initiated in the open browser session at the end. 
![exchange2019-016.png](/media/exchange2019-016.png)
1.6. When editing the Subject Alternative Names, I configured them like the previous one — in my case, due to split-DNS, all set only to the external names.
![exchange2019-017.png](/media/exchange2019-017.png)
![exchange2019-018.png](/media/exchange2019-018.png)
1.7. Specify organization data for the certificate.
![exchange2019-019.png](/media/exchange2019-019.png)
1.8. Final notice that this is only a CSR and must be submitted to a CA. Clicking **Finish** starts the browser download of the **.req** file
![exchange2019-020.png](/media/exchange2019-020.png)
2. Submit the request file to the CA and issue the necessary certificates (I will skip the description of this)
3. Complete the pending request with the issued certificate.
![exchange2019-021.png](/media/exchange2019-021.png)
![exchange2019-022.png](/media/exchange2019-022.png)
4. Then you can assign the IIS service to the certificate.
![exchange2019-023.png](/media/exchange2019-023.png)
![exchange2019-024.png](/media/exchange2019-024.png)

### If unsure which SMTP certificate is used, I have an entry here
During migration it can happen that you are unsure which default SMTP certificate is used on the previous
Exchange server, because the self-signed one is usually kept, yet it is possible that a
custom one was configured.
[exchange-allgemein#exchange-standard-default-zertifikat-herausfinden](/en/Wiki-Seiten/Microsoft/Server/Rollen/Exchange/exchange-allgemein){target=_blank}

## Log Paths
1. Under Server settings (Servers > Servers > ExchangeNameNeu > edit)
2. Under **Transport logs**, change the paths to the log drive
![exchange2019-026.png](/media/exchange2019-026.png)
3. For additional central log paths (e.g. IMAP and POP3), there is a script on my GitHub
[Exchange-MoveLogs.ps1](https://github.com/Eidolf/Public-Scripts/blob/main/Exchange/Exchange-MoveLogs.ps1){target=_blank}

## Send Connector / Outbound Connector
The new server must be added to the Send Connectors, in my example for the O365 connection.

1. Edit Send Connector
2. Under Scoping > Source server, click Add.
![exchange2019-027.png](/media/exchange2019-027.png)
3. Add the new server
4. From now on, two servers should be present.
![exchange2019-028.png](/media/exchange2019-028.png)
> Do not forget the new server on the firewall for incoming and outgoing SMTP traffic!
{.is-warning}
## Create and Reconcile
For the following items, I created a migration script which can be found below. (Errors may be present, but it worked for me)
### Databases
Databases should exist on the new server before moving mailboxes so that the mailboxes can be moved to the right place. In the script, they are read from the source server and created on the new server with a 1 appended to each name.
### CAS URLs
In my case, as already mentioned, the URLs — both internal and external — match the external name.
The script writes this name to the new server if the server name is not contained in the FQDN (for me OAB was still set to the server name, since it is actually not necessary to set it to an external URL)
### Script Download
[Exchange-Migration-Script.ps1](https://github.com/Eidolf/Public-Scripts/blob/main/Exchange/Exchange_Migration_Script.ps1){target=_blank}

### Most Important Commands in Brief 
- Help overview
`Get-Help .\Exchange_Migration_Script.ps1`
- Overview of databases and whether they exist on the second server
`.\Exchange_Migration_Script.ps1`
- Create folders and databases
`.\Exchange_Migration_Script.ps1 -PrepareFolders -CreateDatabases -Approve`
- Compare database settings
`.\Exchange_Migration_Script.ps1 -CompareSettings`
- Transfer source database settings to target databases and write the previous differences to a CSV file.
`.\Exchange_Migration_Script.ps1 -CompareSettings -ApplySettings -Approve -ExportDiffs C:\Temp\DbDiffs.csv` 
- Compare CAS URLs
`.\Exchange_Migration_Script.ps1 -CompareCasUrls -CasShowAll`
- Write CAS URLs from source server to target server
`.\Exchange_Migration_Script.ps1 -CompareCasUrls -ApplyCasUrls -Approve`

## DNS
Update the DNS A / AAAA / CNAME records to point to the new server.
- Autodiscover.domain
- Main address.domain (example mail.domainname.de)
> In a hybrid environment, Autodiscover will most likely point to the cloud and does not need to be changed.
{.is-info}

## Migrate Mailboxes
For this task, you can also use my [Exchange-Migration-Script.ps1](https://github.com/Eidolf/Public-Scripts/blob/main/Exchange/Exchange_Migration_Script.ps1){target=_blank} script.

Rough procedure:
1. Move system mailboxes
`.\Exchange_Migration_Script.ps1 -QueueSystemMailboxBatch -IncludeDiscoverySystemMailbox -SystemMailboxTargetDb TargetDB -BadItemLimit 10 -NotifyEmail admin@domain.com -Approve`

2. Move remaining mailboxes
`.\Exchange_Migration_Script.ps1 -QueueMoves -BatchNamePrefix "mailboxmove" -BadItemLimit 10 -NotifyEmail admin@domain.com -Approve`

These two commands only create migration batches and do not start them immediately. Furthermore, the remaining mailboxes are split into individual batches (mailbox type per database). Further information can be found directly in the script.

Then check whether any mailboxes remain on the old server.
- `Get-Mailbox -Server AlterServerName -PublicFolder`
- `Get-Mailbox -Server AlterServerName -Arbitration`
- `Get-Mailbox -Server AlterServerName -RecipientTypeDetails Shared, Roommailbox, EquipmentMailbox`
- `Get-Mailbox -Server AlterServerName -RecipientTypeDetails UserMailbox`
- `Get-Mailbox -Server AlterServerName -RecipientTypeDetails DiscoveryMailbox`
- `Get-Mailbox -Server AlterServerName -AuditLog | select Name,ServerName,Database`

For an Exchange server in another domain, you must specify the corresponding domain controller; here is an example for the Audit Log
`Get-Mailbox -Server AlterServerName -AuditLog -DomainController DC.top.domain | select Name,ServerName,Database`

## Delete MoveRequests
If any completed MoveRequests still exist, delete them
Check
`Get-MoveRequest`
or **optionally** with DomainController
`Get-MoveRequest -DomainController DC.top.domain`

Delete with
`Get-MoveRequest | Remove-MoveRequest`
also **optionally** with DomainController
`Get-MoveRequest -DomainController DC.top.domain | Remove-MoveRequest -DomainController DC.top.domain`

## Remove Old Server from Send Connector
On the ECP page under
*Send connectors*
open every potential connector containing the old server and under
*Scoping* > *Source server*
remove the old server.

## Shut Down Services as a Transition (Optional)
Run the following commands to
Stop: `Get-Service | Where-Object {$_.DisplayName -like "Microsoft Exchange*"} | Stop-Service -Force`
Disable: `Get-Service | Where-Object {$_.DisplayName -like "Microsoft Exchange*"} | Set-Service -StartupType Disabled
`