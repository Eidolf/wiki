---
title: Migration of a Certificate Authority
description: Describes the general migration process for a Microsoft CA
published: true
date: 2026-09-06T11:59:41.008Z
tags: ca, pki, certificates, migration, zertifikate
editor: markdown
dateCreated: 2023-12-31T14:30:54.360Z
---

# 1. Goal and Scope

The following items are migrated during this procedure:

1. Name of the Certificate Authority
2. CA certificate
3. Private key of the SubCA
4. Database of issued and revoked certificates
5. Pending certificate requests
6. CA registry configuration
7. CDP and AIA configuration
8. Audit and security configuration (insofar as stored in the registry)
9. Issued certificate templates for an Enterprise CA

The Root CA normally does **not need to issue a new SubCA certificate**, because the certificate and key of the existing SubCA are migrated unchanged.

> **Important:** The source and target CA must never be active at the same time. Both would operate with the same CA identity and the same private key.
{.is-warning}


---

# 2. Server Name Decision

The **CA name must remain unchanged**. The Windows server name can generally stay the same or be changed.

## 2.1 Same Server Name

**Example**

- Old server: `PKI-SUBCA01`
- New server: `PKI-SUBCA01`
- CA name: `Firma Issuing CA 01`

This is the simplest variant, especially when CDP or AIA addresses contain the server name.

For this:

1. Remove the old server from the domain or permanently disconnect it from the network.
2. Clean up the old computer account.
3. Give the new server the previous name.
4. Subsequently join the new server to the domain.

## 2.2 New Server Name

**Example**

- Old server: `PKI-SUBCA01`
- New server: `PKI-SUBCA02`
- CA name: `Firma Issuing CA 01`

In that case, the following points in particular must be checked:

- `CAServerName` in the exported registry configuration
- CDP paths
- AIA paths
- File shares for CRL and CA certificate publication
- DNS names in already issued certificates
- Access permissions on publication directories

Already issued certificates retain their previous CDP and AIA addresses. If these contain the old server name, that name or the previous HTTP path must remain reachable.

### Recommendation

Unless organizational reasons speak against it, the **previous server name should be reused** for a pure server migration. This reduces the risk of having to adjust old CDP, AIA, UNC, or LDAP references.

---

# 3. Placeholders in This Guide

The following placeholders must be adapted to your own environment:

| Placeholder | Meaning |
|------------|------------|
| `<ALTER-SERVER>` | Old server name |
| `<NEUER-SERVER>` | New server name |
| `<CA-NAME>` | Full name of the SubCA |
| `<BACKUP-PFAD>` | Backup directory |
| `<CA-BACKUP-KENNWORT>` | Strong password for the exported private key |

## Example

Local backup path:

```
D:\CA-Migration
```

Directory structure:

```
D:\CA-Migration
├── CA-Backup
│   ├── CA-Name.p12
│   └── Database
├── CA-Configuration.reg
├── CA-Templates.txt
├── CA-Config.txt
├── CAPolicy.inf
└── CertEnroll
```

> The backup folder contains the private key of the SubCA and must be protected accordingly.

---

# 4. Phase 1: Inventory on the Old SubCA

Do not make any changes yet.

## 4.1 Record Server and CA Information

Open an administrative command prompt:

```powershell
hostname
whoami
certutil.exe -getreg CA\CommonName
certutil.exe -getreg CA\CAType
certutil.exe -getreg CA\CAServerName
certutil.exe -getreg CA\DBDirectory
certutil.exe -getreg CA\DBLogDirectory
certutil.exe -getreg CA\DBSystemDirectory
certutil.exe -getreg CA\DBTempDirectory
```

Document the complete CA configuration:

```powershell
certutil.exe -getreg CA > D:\CA-Migration\CA-Config.txt
```

Check service status:

```powershell
Get-Service -Name CertSvc
```

Document installed AD CS role services:

```powershell
Get-WindowsFeature ADCS*
```

Examples of additional AD CS role services:

- Certification Authority Web Enrollment
- Online Responder
- Network Device Enrollment Service
- Certificate Enrollment Web Service
- Certificate Enrollment Policy Web Service

---

## 4.2 Verify the CA Certificate

```powershell
certutil.exe -ca.cert D:\CA-Migration\SubCA.cer
certutil.exe -dump D:\CA-Migration\SubCA.cer
```

Document the following values:

1. Subject
2. Issuer
3. Serial number
4. Valid from
5. Valid to
6. Signature algorithm
7. Public key
8. Key size
9. CDP
10. AIA

Additionally:

```powershell
certutil.exe -store My
```

The serial number and thumbprint of the CA certificate will later be compared with the target server.

---

## 4.3 Check Cryptographic Provider and Keys

```powershell
certutil.exe -getreg CA\CSP
```

Or more detailed:

```powershell
certutil.exe -getreg CA\CSP > D:\CA-Migration\CA-CSP.txt
```

Record in particular:

- Provider
- ProviderType
- CNG or Legacy CSP
- Hash algorithm
- Key container
- Key Storage Provider
- HSM usage

> If an HSM is used, a normal P12 export may not be sufficient. In that case, the HSM vendor's migration procedure is authoritative.

---

## 4.4 Document Certificate Templates

```powershell
certutil.exe -catemplates > D:\CA-Migration\CA-Templates.txt
```

Check the file:

```powershell
Get-Content D:\CA-Migration\CA-Templates.txt
```

Additionally, a screenshot of the following node is recommended:

```
Zertifizierungsstelle
└── <CA-NAME>
    └── Zertifikatvorlagen
```

---

## 4.5 Back Up CDP and AIA Configuration

```powershell
certutil.exe -getreg CA\CRLPublicationURLs > D:\CA-Migration\CRLPublicationURLs.txt
certutil.exe -getreg CA\CACertPublicationURLs > D:\CA-Migration\CACertPublicationURLs.txt
```

Start Enterprise PKI view:

```powershell
pkiview.msc
```

Check:

- CA certificates reachable
- Base CRL reachable
- Delta CRL reachable (if used)
- AIA paths reachable
- CDP paths reachable
- No expired CRLs
- No `Unable to Download` status

---

## 4.6 Back Up CAPolicy.inf

Check:

```powershell
Test-Path C:\Windows\CAPolicy.inf
```

If present:

```powershell
Copy-Item C:\Windows\CAPolicy.inf D:\CA-Migration\CAPolicy.inf
```

---

## 4.7 Back Up the CertEnroll Directory

```powershell
Copy-Item C:\Windows\System32\CertSrv\CertEnroll D:\CA-Migration\CertEnroll -Recurse
```

If CRLs or CA certificates are published via other directories, shares, or web servers, back up and document those as well.

---

## 4.8 Back Up Registry Configuration

```powershell
reg.exe export "HKLM\SYSTEM\CurrentControlSet\Services\CertSvc\Configuration" "D:\CA-Migration\CA-Configuration.reg" /y
```

Verify the backup:

```powershell
Test-Path D:\CA-Migration\CA-Configuration.reg
```

Optional:

```powershell
reg.exe export "HKLM\SYSTEM\CurrentControlSet\Services\CertSvc" "D:\CA-Migration\CertSvc-Complete.reg" /y
```

---

# 5. Phase 2: Prepare CRL for the Migration Window

## 5.1 Document Current Values

```powershell
certutil.exe -getreg CA\CRLPeriod
certutil.exe -getreg CA\CRLPeriodUnits
certutil.exe -getreg CA\CRLDeltaPeriod
certutil.exe -getreg CA\CRLDeltaPeriodUnits
```

Example:

```
CRLPeriod = Days
CRLPeriodUnits = 7
```

## 5.2 Temporarily Extend the Period

```powershell
certutil.exe -setreg CA\CRLPeriodUnits 14
certutil.exe -setreg CA\CRLPeriod Days

Restart-Service CertSvc

certutil.exe -crl
```

## 5.3 Verify Publication

```powershell
pkiview.msc
```

Additionally:

```powershell
certutil.exe -dump C:\Windows\System32\CertSrv\CertEnroll\<CRL-DATEI>.crl
```

Check:

- `ThisUpdate`
- `NextUpdate`
- CRL number
- Delta CRL status
- Reachability via HTTP or LDAP

---

# 6. Phase 3: Final Backup of the Old SubCA

## 6.1 Stop Certificate Services

```powershell
Stop-Service CertSvc
Set-Service CertSvc -StartupType Disabled
Get-Service CertSvc
```

## 6.2 Back Up CA Database and Private Key

GUI method:

1. Open `certsrv.msc`
2. Right-click the CA
3. **All Tasks**
4. **Back up CA**
5. Select both options:
   - Private key and CA certificate
   - Certificate database and certificate database log
6. Specify the backup path
7. Assign a strong password

Expected structure:

```
D:\CA-Migration\CA-Backup\<CA-NAME>.p12
D:\CA-Migration\CA-Backup\Database\certbkxp.dat
D:\CA-Migration\CA-Backup\Database\<CA-NAME>.edb
```

## 6.3 Verify the Backup

```powershell
Get-ChildItem D:\CA-Migration\CA-Backup -Recurse
```

```powershell
certutil.exe -dump D:\CA-Migration\CA-Backup\<CA-NAME>.p12
```

## 6.4 Re-export the Registry

```powershell
reg.exe export "HKLM\SYSTEM\CurrentControlSet\Services\CertSvc\Configuration" "D:\CA-Migration\CA-Configuration-Final.reg" /y
```

---

# 7. Phase 4: Decommission the Old Server

Remove the role:

```powershell
Uninstall-WindowsFeature ADCS-Cert-Authority
```

Alternatively:

- Disable the service
- Shut down the server
- Never start the server in parallel with the new CA

---

# 8. Phase 5: Prepare the Target Server

## 8.1 Prepare the Operating System

- Install the current patch level
- Configure a static IP
- Verify time synchronization
- Verify DNS
- Harden the server
- Check antivirus exclusions
- Prepare database and log drives

## 8.2 Set the Server Name

```powershell
Rename-Computer -NewName "<ALTER-SERVER>" -Restart
```

```powershell
Add-Computer -DomainName "<DOMAENE>" -Restart
```

## 8.3 Stage the Backup

```powershell
Copy-Item \\DATEISERVER\CA-Migration D:\CA-Migration -Recurse
```

---

# 9. Phase 6: Install the AD CS Role

```powershell
Install-WindowsFeature ADCS-Cert-Authority -IncludeManagementTools
```

```powershell
Get-WindowsFeature ADCS-Cert-Authority
```

---

# 10. Phase 7: Configure Target CA with Existing Key

In the wizard:

- Select Subordinate Certification Authority
- Use existing private key
- Import the P12 file
- Select the existing CA certificate
- Verify the CA name
- Specify database paths

> Do not generate a new key and do not send a new request to the Root CA.

---

# 11. Phase 8: Import Registry Configuration

## Identical Server Name

```powershell
Stop-Service CertSvc
reg.exe import D:\CA-Migration\CA-Configuration-Final.reg
```

## Changed Server Name

Adjust:

```text
"CAServerName"="<NEUER-SERVER>"
```

Then:

```powershell
reg.exe import D:\CA-Migration\CA-Configuration-Final.reg
```

---

# 12. Phase 9: Restore the CA Database

Via:

```
certsrv.msc
→ All Tasks
→ Restore CA
```

Restore:

- Certificate database
- Certificate database log

---

# 13. Phase 10: Check Certificate Templates

```powershell
certutil.exe -catemplates
```

Comparison:

```powershell
Compare-Object (Get-Content D:\CA-Migration\CA-Templates.txt) (certutil.exe -catemplates)
```

---

# 14. Phase 11: Start CertSvc

```powershell
Set-Service CertSvc -StartupType Automatic
Start-Service CertSvc
```

```powershell
Get-Service CertSvc
```

```powershell
certutil.exe -getreg CA\CommonName
certutil.exe -getreg CA\CAServerName
certutil.exe -getreg CA\CAType

certutil.exe -ping
certutil.exe -config - -ping
```

---

# 15. Phase 12: Compare CA Identity

Compare:

- Subject
- Issuer
- Serial number
- Thumbprint
- Validity
- Public key

---

# 16. Phase 13: Test CRL and AIA

```powershell
certutil.exe -crl
```

```powershell
pkiview.msc
```

Additionally:

```powershell
certutil.exe -url <BESTEHENDES-ZERTIFIKAT>.cer
```

---

# 17. Phase 14: Issue a Test Certificate

```powershell
gpupdate.exe /force
certutil.exe -pulse
```

Check:

- Serial number
- Template
- Requester
- Event logs

---

# 18. Phase 15: Check Event Logs

```powershell
Get-WinEvent -LogName Application
```

Watch for the following errors:

- Private key unavailable
- Database path unreachable
- Publication directory unreachable
- CRL publication failed
- LDAP publication failed
- Certificate template error
- RPC/DCOM error

---

# 19. Phase 16: Reset the CRL Period

```powershell
certutil.exe -setreg CA\CRLPeriodUnits 7
certutil.exe -setreg CA\CRLPeriod Days

Restart-Service CertSvc

certutil.exe -crl
```

---

# 20. Post-Migration Tasks

## Backup of the Migrated CA

- CA certificate and private key
- CA database and logs
- Registry configuration
- `CAPolicy.inf`
- Certificate template list
- CertEnroll directory
- Documentation of CDP and AIA paths

## Protect Backup Files

- Do not store unencrypted
- Log access
- Archive offline
- Store password separately
- Remove temporary copies

---

# 21. Rollback Plan

1. Shut down the target server
2. Disconnect network connection
3. Reactivate or restore the old server
4. Start CertSvc
5. Check CRL functionality
6. No parallel certificate issuance

> A VM snapshot is not a substitute for a complete CA backup.

---

# 22. Final Checklist

## Before Migration

- [ ] CA type documented
- [ ] CA name documented
- [ ] CA certificate documented
- [ ] Thumbprint documented
- [ ] Cryptographic provider documented
- [ ] HSM usage clarified
- [ ] Database paths documented
- [ ] CDP/AIA documented
- [ ] PKIView error-free
- [ ] Certificate templates exported
- [ ] `CAPolicy.inf` backed up
- [ ] Registry exported
- [ ] Extended CRL published
- [ ] CA database backed up
- [ ] Backup verified
- [ ] Rollback plan available

## During Migration

- [ ] CertSvc stopped on source
- [ ] Source no longer active
- [ ] Old CA role removed or isolated
- [ ] New server prepared
- [ ] AD CS role installed
- [ ] Existing key imported
- [ ] Existing CA certificate adopted
- [ ] CA name unchanged
- [ ] Registry imported
- [ ] `CAServerName` adjusted (if required)
- [ ] Database restored
- [ ] Certificate templates verified

## After Migration

- [ ] CA certificate identical
- [ ] Private key available
- [ ] CA service running
- [ ] Database available
- [ ] CRL publication working
- [ ] AIA/CDP reachable
- [ ] Certificate validation successful
- [ ] Test certificate issued
- [ ] Autoenrollment tested
- [ ] Revocation tested
- [ ] Event logs checked
- [ ] CRL period reset
- [ ] Final backup created
- [ ] Old CA remains powered off and isolated


# Source:
Here is an old source from TechNet; the guide above is only loosely based on it and should be regarded more as an archive.
http://technet.microsoft.com/en-us/library/ee126170(v=ws.10).aspx