---
title: Remove a Failed Domain Controller from AD
description: Guide for removing a failed domain controller from Active Directory
published: true
date: 2026-09-04T14:06:35.037Z
tags: ad, dc, domain controller, korrupt, defekt
editor: markdown
dateCreated: 2026-09-03T15:23:16.739Z
---

# Removing an Unavailable Domain Controller from Active Directory

This guide describes how to safely remove a domain controller that has permanently failed, can no longer be started, or no longer exists physically or virtually. This process is known as **forced removal with metadata cleanup**.

> **Important:** Only perform these steps if the failed domain controller can definitely no longer be started and demoted normally. After cleanup, the old domain controller installation must not be reconnected to the network.
{.is-warning}


# 1. Prerequisites and Important Safety Check

To perform these tasks, you typically need:

- An account with membership in **Domain Admins**
- For changes to forest-wide FSMO roles, **Enterprise Admins** if applicable
- Access to at least one functioning, writable domain controller
- The Active Directory administration tools / RSAT
- An elevated PowerShell or Command Prompt

## Crucial: Does a Functioning Domain Controller Still Exist?

Only perform metadata cleanup if at least one other domain controller in the domain is functioning properly.

If the failed server was the **only domain controller** in the domain, it must not simply be removed from Active Directory. In that case, you need to restore the domain controller or the forest from a suitable system state backup.

## View Existing Domain Controllers

On a functioning domain controller or a management workstation with the Active Directory module installed:

```powershell
Get-ADDomainController -Filter * |
    Select-Object HostName, Site, IPv4Address, IsGlobalCatalog, OperationMasterRoles
```

Additionally, verify that the remaining domain controller can read from and write to the domain:

```powershell
Get-ADDomain
Get-ADForest
```

# 2. Check Replication Status

Open a Command Prompt or PowerShell as Administrator:

```cmd
repadmin /replsummary
```

Then:

```cmd
repadmin /showrepl *
```

The failed domain controller will likely appear with replication errors. What matters is that the remaining domain controllers replicate successfully with each other.

A more detailed overview can be generated with the following command:

```cmd
repadmin /showrepl * /csv
```

Also verify the availability of domain services:

```cmd
dcdiag /e /c /v
```

For a targeted check of the DNS service:

```cmd
dcdiag /test:dns /e /v
```

> It is not necessary for all tests related to the already failed domain controller to succeed. However, errors between the remaining domain controllers must be investigated before or immediately after the cleanup.

# 3. Check FSMO Roles

Determine which domain controllers currently hold the FSMO roles:

```cmd
netdom query fsmo
```

Alternatively, with PowerShell:

```powershell
Get-ADDomain | Select-Object PDCEmulator, RIDMaster, InfrastructureMaster
Get-ADForest | Select-Object SchemaMaster, DomainNamingMaster
```

The five FSMO roles are:

- Schema Master
- Domain Naming Master
- PDC Emulator
- RID Master
- Infrastructure Master

## If the Failed Domain Controller Holds FSMO Roles

If the old domain controller will definitely not return, the affected roles must be **forcibly transferred** (seized) to a functioning domain controller.

Replace `DC02` with the name of the functioning target domain controller.

Example for seizing all roles:

```powershell
Move-ADDirectoryServerOperationMasterRole `
    -Identity "DC02" `
    -OperationMasterRole SchemaMaster,DomainNamingMaster,PDCEmulator,RIDMaster,InfrastructureMaster `
    -Force
```

If possible, only seize the roles that actually resided on the failed server. Example for PDC Emulator and RID Master:

```powershell
Move-ADDirectoryServerOperationMasterRole `
    -Identity "DC02" `
    -OperationMasterRole PDCEmulator,RIDMaster `
    -Force
```

Then check again:

```cmd
netdom query fsmo
```

> An FSMO role seized with `-Force` must never be offered simultaneously by the old domain controller again. The old domain controller must remain permanently offline or be completely reinstalled before being used again.

# 4. Check Whether the Failed Server Had Additional Roles

Before removal, you should determine whether the server performed other important tasks in addition to Active Directory:

- DNS server
- Global Catalog
- DHCP server
- Certificate Authority
- NPS / RADIUS
- File server or DFS Namespace
- DFS Replication outside of SYSVOL
- Windows time source
- ADFS or Web Application Proxy
- Entra Connect synchronization
- Applications with a hardcoded LDAP server
- Backup, monitoring, or management server

## Check Global Catalog

```powershell
Get-ADDomainController -Filter * |
    Select-Object HostName, IsGlobalCatalog, Site
```

If possible, a reachable Global Catalog should be available for every site. However, it does not necessarily have to be located in the same site. A domain controller always belongs to exactly the site in which its server object resides, and should not be moved or multiply assigned to cover another site.

If necessary, a remaining domain controller can be configured as a Global Catalog:

1. Open `dssite.msc`.
2. Navigate to **Sites**.
3. Open the site and then **Servers**.
4. Open the functioning domain controller.
5. Right-click **NTDS Settings**.
6. Select **Properties**.
7. Enable **Global Catalog**.

If a site does not have its own domain controller or Global Catalog, clients automatically use a reachable server from another site. In this case, verify:

- The client IP subnet is assigned to the correct site under **Subnets**.
- The site is connected via a suitable **Site Link**.
- The site link costs prefer the desired site.
- The reachable domain controller is configured as a Global Catalog.

The selection can be checked on a client in the affected site:

```cmd
nltest /dsgetsite
nltest /dsgetdc:deinedomaene.local /force
nltest /dsgetdc:deinedomaene.local /GC /force
```

The following command is for checking the forest root domain, which may be different.
```cmd
nltest /dsgetdc:deinerootdomaene.local /GC /force
```

**In short:** Do not move or duplicate the domain controller; instead, configure subnets, site links, and their costs correctly.


# 5. Remove Metadata via Active Directory Users and Computers

This is the preferred method on current Windows Server versions.

1. Log on to a functioning domain controller or management workstation.
2. Open **Active Directory Users and Computers**:

```cmd
dsa.msc
```

3. Under **View**, enable **Advanced Features**.
4. Open the **Domain Controllers** organizational unit.
5. Locate the computer account of the failed domain controller.
6. Right-click it and select **Delete**.
7. Confirm the warning.
8. If displayed, check the option corresponding to:

   **This Domain Controller is permanently offline and can no longer be demoted using the Active Directory Installation Wizard.**

9. Confirm the removal.

With supported management tools, this process normally also removes the associated domain controller metadata, including the NTDS Settings object.

# 6. Check Entries in Active Directory Sites and Services

Open:

```cmd
dssite.msc
```

Navigate to:

```text
Standorte
  <Name des Standorts>
    Servers
      <Name des ausgefallenen Domänencontrollers>
```

Check whether the old server is still present.

## If an NTDS Settings Object Still Exists

1. Right-click **NTDS Settings**.
2. Select **Delete**.
3. If prompted, check the confirmation that the domain controller is permanently offline.
4. Then delete the now-empty server object.

> Do not recklessly delete individual replication connections manually. Remove the NTDS Settings object first, and then the server object of the failed domain controller.

# 7. Alternative Metadata Cleanup with `ntdsutil`

Use this method if graphical cleanup is not possible or orphaned metadata remains.

Open a Command Prompt as Administrator:

```cmd
ntdsutil
```

Switch to metadata cleanup:

```cmd
metadata cleanup
```

Connect to a functioning domain controller:

```cmd
connections
connect to server DC02
quit
```

Replace `DC02` with the name of a functioning domain controller.

Then select the server object to remove:

```cmd
select operation target
list domains
select domain <Nummer>
list sites
select site <Nummer>
list servers in site
select server <Nummer>
quit
```

Verify very carefully that the selected server is indeed the failed domain controller. Then remove it:

```cmd
remove selected server
```

Confirm the prompts and exit the tool:

```cmd
quit
quit
```

> Never run `remove selected server` before verifying from the displayed selection that the correct domain controller is truly selected.

# 8. Clean Up DNS Records

A failed domain controller often leaves behind stale DNS records. If the domain controller was also a DNS server, there may also still be name server, SOA, delegation, or forwarder references in forward and reverse lookup zones.

These records are not always completely deleted automatically after a forced removal of the domain controller. Therefore, check:

- NS and SOA records
- A, AAAA, and PTR records
- SRV records
- the DSA GUID CNAME in `_msdcs`
- delegations and glue records
- forwarders, stub zones, and zone transfers
- the DNS configuration of clients and servers

> **Important:** Remove only records that clearly point to the failed domain controller or DNS server. Before removing NS records, ensure that at least one functioning authoritative DNS server remains for each affected DNS zone.

## 8.1 Specify the Functioning DNS Server and Old Server Details

Perform the following steps on a remaining, functioning DNS server or domain controller.

Open an administrative PowerShell session and load the DNS Server module:

```powershell
Import-Module DnsServer
```

Then specify the DNS server to query and the details of the failed domain controller:

```powershell
$DnsServer = $env:COMPUTERNAME
$OldServerName = "DC-ALT"
$OldServerFqdn = "DC-ALT.contoso.local"
$OldServerIPv4 = "192.168.10.10"
```

Replace the example values with the actual data:

- `$DnsServer` specifies the functioning DNS server on which the cleanup is executed.
- `$OldServerName` specifies the short name of the failed domain controller.
- `$OldServerFqdn` specifies its full DNS name (FQDN).
- `$OldServerIPv4` specifies its former IPv4 address.

If the cleanup is to be performed remotely on another DNS server, specify its name explicitly:

```powershell
$DnsServer = "DC01.contoso.local"
```

Normalize the full name for reliable comparisons:

```powershell
$OldServerFqdnNormalized = $OldServerFqdn.TrimEnd(".").ToLowerInvariant()
```

## 8.2 Gather Existing DNS Zones

First, display the zones present on the selected DNS server:

```powershell
Get-DnsServerZone -ComputerName $DnsServer |
    Select-Object ZoneName, ZoneType, IsDsIntegrated, IsReverseLookupZone |
    Sort-Object IsReverseLookupZone, ZoneName |
    Format-Table -AutoSize
```

Pay particular attention to:

- AD-integrated forward lookup zones
- AD-integrated reverse lookup zones
- primary, non-AD-integrated zones
- delegated zones
- the `_msdcs.<Forest Root Domain>` zone

Then collect all zones suitable for the search:

```powershell
$Zones = Get-DnsServerZone -ComputerName $DnsServer |
    Where-Object {
        -not $_.IsAutoCreated -and
        $_.ZoneName -notin @(
            "TrustAnchors",
            "..TrustAnchors"
        )
    }
```

For AD-integrated zones, making the change on one writable DNS domain controller where the zone is available is normally sufficient. The change is then replicated via Active Directory.

Non-AD-integrated primary zones must be edited on their respective primary DNS server. Secondary zones normally obtain their data via zone transfers and should not be cleaned up manually independently.

## 8.3 Search for Stale Name Server Records Across Zones

If the failed domain controller was also a DNS server, it may still be listed as an authoritative name server in multiple zones. In DNS Manager, these entries are displayed in the properties of a zone on the **Name Servers** tab.

Search all suitable zones for NS records that point to the failed server:

```powershell
$OldNsRecords = foreach ($Zone in $Zones) {
    try {
        $Records = Get-DnsServerResourceRecord `
            -ComputerName $DnsServer `
            -ZoneName $Zone.ZoneName `
            -RRType NS `
            -ErrorAction Stop

        foreach ($Record in $Records) {
            $NameServer = $Record.RecordData.NameServer.ToString().
                TrimEnd(".").
                ToLowerInvariant()

            if ($NameServer -eq $OldServerFqdnNormalized) {
                [PSCustomObject]@{
                    ZoneName           = $Zone.ZoneName
                    ZoneType           = $Zone.ZoneType
                    IsDsIntegrated      = $Zone.IsDsIntegrated
                    IsReverseLookupZone = $Zone.IsReverseLookupZone
                    HostName           = $Record.HostName
                    NameServer         = $Record.RecordData.NameServer
                    RecordObject       = $Record
                }
            }
        }
    }
    catch {
        Write-Warning (
            "Zone '{0}' konnte nicht gelesen werden: {1}" -f
            $Zone.ZoneName,
            $_.Exception.Message
        )
    }
}
```

Display the records found:

```powershell
$OldNsRecords |
    Select-Object ZoneName,
                  ZoneType,
                  IsDsIntegrated,
                  IsReverseLookupZone,
                  HostName,
                  NameServer |
    Sort-Object ZoneName, HostName |
    Format-Table -AutoSize
```

The search covers:

- Forward lookup zones
- IPv4 reverse lookup zones
- IPv6 reverse lookup zones
- NS records at the root of a zone
- NS records within DNS delegations

## 8.4 Log Found Name Server Records

Before removal, create a log of the records found:

```powershell
$LogDirectory = "C:\Temp"
$LogFile = Join-Path `
    -Path $LogDirectory `
    -ChildPath "DNS-NS-Bereinigung-$OldServerName.csv"

New-Item `
    -Path $LogDirectory `
    -ItemType Directory `
    -Force |
    Out-Null

$OldNsRecords |
    Select-Object ZoneName,
                  ZoneType,
                  IsDsIntegrated,
                  IsReverseLookupZone,
                  HostName,
                  NameServer |
    Export-Csv `
        -Path $LogFile `
        -NoTypeInformation `
        -Encoding UTF8

Write-Host "Protokoll erstellt: $LogFile"
```

Review the CSV file and screen output carefully. Only records whose `NameServer` clearly matches the failed domain controller may be removed.

An empty export or display means that no matching NS records were found under the specified full DNS name.

## 8.5 Check Delegations Carefully

NS records can be located either at the root of a zone or at a child node. An entry at a child node may be part of a DNS delegation.

Example:

```text
Zone: contoso.local
Knoten: niederlassung
Nameserver: DC-ALT.contoso.local
```

This entry may affect the following delegated zone:

```text
niederlassung.contoso.local
```

Pay particular attention to entries whose `HostName` does not match the zone root.

A delegation may involve two components:

1. The NS record pointing to the failed DNS server.
2. An associated glue A or glue AAAA record.

A glue record must only be removed once you have confirmed it is no longer used for a delegation that is still required.

## 8.6 Simulate Removal of Name Server Records

The following script checks which entries will be deleted in step 8.7.

```powershell
# Erforderliche Variablen:
# $DnsServer
# $OldServerFqdn
# $OldServerFqdnNormalized
# $OldNsRecords

if (-not $OldServerFqdnNormalized) {
    $OldServerFqdnNormalized = $OldServerFqdn.
        TrimEnd(".").
        ToLowerInvariant()
}

if (-not $OldNsRecords) {
    Write-Warning "In `$OldNsRecords befinden sich keine NS-Eintraege."
    return
}

$ValidOldNsRecords = @()

foreach ($Entry in $OldNsRecords) {
    $CurrentNameServer = $Entry.RecordObject.RecordData.NameServer.
        ToString().
        TrimEnd(".").
        ToLowerInvariant()

    if ($CurrentNameServer -ne $OldServerFqdnNormalized) {
        $WarningText = (
            "Eintrag uebersprungen: NS-Ziel '{0}' entspricht nicht " +
            "dem alten Server '{1}'."
        ) -f $Entry.NameServer, $OldServerFqdn

        Write-Warning $WarningText
        continue
    }

    $ValidOldNsRecords += $Entry

    $PreviewText = (
        "Vorschau: NS-Eintrag mit Ziel '{0}' am Knoten '{1}' " +
        "in der Zone '{2}' auf DNS-Server '{3}' entfernen."
    ) -f (
        $Entry.NameServer,
        $Entry.HostName,
        $Entry.ZoneName,
        $DnsServer
    )

    Write-Host $PreviewText -ForegroundColor Yellow
}

Write-Host ""

if ($ValidOldNsRecords.Count -eq 0) {
    $WarningText = (
        "Es wurden keine NS-Eintraege gefunden, die eindeutig auf " +
        "'{0}' verweisen."
    ) -f $OldServerFqdn

    Write-Warning $WarningText
}

if ($ValidOldNsRecords.Count -gt 0) {
    $ResultText = (
        "{0} NS-Eintrag beziehungsweise NS-Eintraege wurden geprueft " +
        "und fuer die Entfernung vorgemerkt."
    ) -f $ValidOldNsRecords.Count

    Write-Host $ResultText -ForegroundColor Cyan
}
```

Review the output completely. Using `-InputObject` targets the exact record object that was previously found and verified.

## 8.7 Remove Stale Name Server Records
I have written down two different scripts here; you can use Option B if you are really brave.

### Option A: Delete Individual Entries After Confirmation

```powershell
# Erforderliche Variablen:
# $DnsServer
# $OldServerFqdn
# $OldServerFqdnNormalized
# $OldNsRecords

if (-not $OldServerFqdnNormalized) {
    $OldServerFqdnNormalized = $OldServerFqdn.
        TrimEnd(".").
        ToLowerInvariant()
}

if (-not $OldNsRecords) {
    Write-Warning "In `$OldNsRecords befinden sich keine NS-Einträge."
    return
}

$RemoveAllRemaining = $false
$RemovedCount = 0
$SkippedCount = 0
$ErrorCount = 0

foreach ($Entry in $OldNsRecords) {
    $CurrentNameServer = $Entry.RecordObject.RecordData.NameServer.
        ToString().
        TrimEnd(".").
        ToLowerInvariant()

    # Sicherheitspruefung direkt vor der Entfernung
    if ($CurrentNameServer -ne $OldServerFqdnNormalized) {
        $WarningText = (
            "Eintrag uebersprungen: NS-Ziel '{0}' entspricht nicht " +
            "dem alten Server '{1}'."
        ) -f $Entry.NameServer, $OldServerFqdn

        Write-Warning $WarningText
        $SkippedCount++
        continue
    }

    Write-Host ""
    Write-Host "Zu entfernender DNS-Eintrag:" -ForegroundColor Yellow
    Write-Host ("  DNS-Server : {0}" -f $DnsServer)
    Write-Host ("  Zone       : {0}" -f $Entry.ZoneName)
    Write-Host ("  Knoten     : {0}" -f $Entry.HostName)
    Write-Host "  Record-Typ : NS"
    Write-Host ("  NS-Ziel    : {0}" -f $Entry.NameServer)
    Write-Host ""

    $QuestionText = (
        "NS-Eintrag mit Ziel '{0}' am Knoten '{1}' " +
        "in der Zone '{2}' auf DNS-Server '{3}' entfernen?"
    ) -f (
        $Entry.NameServer,
        $Entry.HostName,
        $Entry.ZoneName,
        $DnsServer
    )

    Write-Host $QuestionText -ForegroundColor Cyan

    if ($RemoveAllRemaining) {
        $Answer = "A"
    }
    else {
        do {
            $Answer = Read-Host "[J] Ja, [N] Nein, [A] Alle, [Q] Abbrechen"

            if ($null -ne $Answer) {
                $Answer = $Answer.Trim().ToUpperInvariant()
            }
        }
        until ($Answer -in @("J", "Y", "N", "A", "Q"))
    }

    if ($Answer -eq "Q") {
        Write-Warning "Die DNS-Bereinigung wurde durch den Benutzer abgebrochen."
        break
    }

    if ($Answer -eq "N") {
        $SkippedText = (
            "Uebersprungen: NS-Eintrag mit Ziel '{0}' am Knoten '{1}' " +
            "in der Zone '{2}'."
        ) -f (
            $Entry.NameServer,
            $Entry.HostName,
            $Entry.ZoneName
        )

        Write-Host $SkippedText -ForegroundColor DarkYellow
        $SkippedCount++
        continue
    }

    if ($Answer -eq "A") {
        $RemoveAllRemaining = $true
    }

    try {
        Remove-DnsServerResourceRecord `
            -ComputerName $DnsServer `
            -ZoneName $Entry.ZoneName `
            -InputObject $Entry.RecordObject `
            -Force `
            -ErrorAction Stop

        $SuccessText = (
            "Entfernt: NS-Eintrag mit Ziel '{0}' am Knoten '{1}' " +
            "in der Zone '{2}' auf DNS-Server '{3}'."
        ) -f (
            $Entry.NameServer,
            $Entry.HostName,
            $Entry.ZoneName,
            $DnsServer
        )

        Write-Host $SuccessText -ForegroundColor Green
        $RemovedCount++
    }
    catch {
        $ErrorText = (
            "NS-Eintrag konnte nicht entfernt werden: " +
            "Zone='{0}', Knoten='{1}', NS-Ziel='{2}', Fehler='{3}'"
        ) -f (
            $Entry.ZoneName,
            $Entry.HostName,
            $Entry.NameServer,
            $_.Exception.Message
        )

        Write-Warning $ErrorText
        $ErrorCount++
    }
}

Write-Host ""
Write-Host "Ergebnis der NS-Bereinigung:" -ForegroundColor Cyan
Write-Host ("  Entfernt     : {0}" -f $RemovedCount)
Write-Host ("  Uebersprungen: {0}" -f $SkippedCount)
Write-Host ("  Fehler       : {0}" -f $ErrorCount)
```

### Option B: Remove All Verified Entries Without Prompting
```powershell
# Erforderliche Variablen:
# $DnsServer
# $OldServerFqdn
# $OldServerFqdnNormalized
# $OldNsRecords

if (-not $OldServerFqdnNormalized) {
    $OldServerFqdnNormalized = $OldServerFqdn.
        TrimEnd(".").
        ToLowerInvariant()
}

if (-not $OldNsRecords) {
    Write-Warning "In `$OldNsRecords befinden sich keine NS-Einträge."
    return
}

$RemovedCount = 0
$SkippedCount = 0
$ErrorCount = 0

foreach ($Entry in $OldNsRecords) {
    $CurrentNameServer = $Entry.RecordObject.RecordData.NameServer.
        ToString().
        TrimEnd(".").
        ToLowerInvariant()

    # Sicherheitspruefung direkt vor der Entfernung
    if ($CurrentNameServer -ne $OldServerFqdnNormalized) {
        $WarningText = (
            "Eintrag uebersprungen: NS-Ziel '{0}' entspricht nicht " +
            "dem alten Server '{1}'."
        ) -f $Entry.NameServer, $OldServerFqdn

        Write-Warning $WarningText
        $SkippedCount++
        continue
    }

    $ActionText = (
        "Entferne NS-Eintrag mit Ziel '{0}' am Knoten '{1}' " +
        "in der Zone '{2}' auf DNS-Server '{3}'."
    ) -f (
        $Entry.NameServer,
        $Entry.HostName,
        $Entry.ZoneName,
        $DnsServer
    )

    Write-Host $ActionText -ForegroundColor Yellow

    try {
        Remove-DnsServerResourceRecord `
            -ComputerName $DnsServer `
            -ZoneName $Entry.ZoneName `
            -InputObject $Entry.RecordObject `
            -Force `
            -ErrorAction Stop

        $SuccessText = (
            "Erfolgreich entfernt: NS-Eintrag mit Ziel '{0}' " +
            "aus Zone '{1}', Knoten '{2}'."
        ) -f (
            $Entry.NameServer,
            $Entry.ZoneName,
            $Entry.HostName
        )

        Write-Host $SuccessText -ForegroundColor Green
        $RemovedCount++
    }
    catch {
        $ErrorText = (
            "NS-Eintrag konnte nicht entfernt werden: " +
            "Zone='{0}', Knoten='{1}', NS-Ziel='{2}', Fehler='{3}'"
        ) -f (
            $Entry.ZoneName,
            $Entry.HostName,
            $Entry.NameServer,
            $_.Exception.Message
        )

        Write-Warning $ErrorText
        $ErrorCount++
    }
}

Write-Host ""
Write-Host "Ergebnis der automatischen NS-Bereinigung:" -ForegroundColor Cyan
Write-Host ("  Entfernt     : {0}" -f $RemovedCount)
Write-Host ("  Uebersprungen: {0}" -f $SkippedCount)
Write-Host ("  Fehler       : {0}" -f $ErrorCount)
```
> **Note:** If removal fails in individual zones, check whether they are secondary, read-only, or non-locally managed zones. In that case, perform the change on the responsible primary or writable DNS server.

## 8.8 Verify Name Server Cleanup

After removal, run the search again:

```powershell
$RemainingOldNsRecords = foreach ($Zone in $Zones) {
    try {
        Get-DnsServerResourceRecord `
            -ComputerName $DnsServer `
            -ZoneName $Zone.ZoneName `
            -RRType NS `
            -ErrorAction Stop |
            Where-Object {
                $_.RecordData.NameServer.ToString().
                    TrimEnd(".").
                    ToLowerInvariant() -eq $OldServerFqdnNormalized
            } |
            Select-Object @{
                Name = "ZoneName"
                Expression = { $Zone.ZoneName }
            }, HostName, @{
                Name = "NameServer"
                Expression = { $_.RecordData.NameServer }
            }
    }
    catch {
        Write-Warning (
            "Zone '{0}' konnte nicht kontrolliert werden." -f
            $Zone.ZoneName
        )
    }
}

$RemainingOldNsRecords |
    Format-Table -AutoSize
```

If no entries are returned anymore, no remaining NS records pointing to the old server were found on the examined DNS server.

## 8.9 Check SOA Records

In addition to NS records, the failed DNS server may still be listed as the primary server in a zone's SOA record.

Check the SOA records of all zones:

```powershell
$SoaRecords = foreach ($Zone in $Zones) {
    try {
        Get-DnsServerResourceRecord `
            -ComputerName $DnsServer `
            -ZoneName $Zone.ZoneName `
            -RRType SOA `
            -ErrorAction Stop |
            Select-Object @{
                Name = "ZoneName"
                Expression = { $Zone.ZoneName }
            }, @{
                Name = "ZoneType"
                Expression = { $Zone.ZoneType }
            }, @{
                Name = "PrimaryServer"
                Expression = { $_.RecordData.PrimaryServer }
            }, @{
                Name = "ResponsiblePerson"
                Expression = { $_.RecordData.ResponsiblePerson }
            }
    }
    catch {
        Write-Warning (
            "SOA-Eintrag der Zone '{0}' konnte nicht gelesen werden." -f
            $Zone.ZoneName
        )
    }
}

$SoaRecords |
    Sort-Object ZoneName |
    Format-Table -AutoSize
```

Filter the output for the old server if needed:

```powershell
$SoaRecords |
    Where-Object {
        $_.PrimaryServer.ToString().
            TrimEnd(".").
            ToLowerInvariant() -eq $OldServerFqdnNormalized
    } |
    Format-Table -AutoSize
```

> **Important:** Do not delete an SOA record. Every DNS zone requires an SOA record. If the failed server is still listed there, the entry must be changed to a functioning authoritative DNS server.

For AD-integrated zones, the displayed SOA may be influenced by multi-master replication and the DNS server instance currently being queried. Therefore, check any remaining entry on multiple DNS servers if possible before changing it manually.

## 8.10 Open DNS Manager

For manual verification, open DNS Manager:

```cmd
dnsmgmt.msc
```

Check both forward lookup zones and reverse lookup zones.

## 8.11 Remove Host and Alias Records

Remove stale records belonging to the failed server:

- A records
- AAAA records
- additional CNAME / alias records, provided they clearly apply only to the old server

Search for both the short server name and the full DNS name:

```text
DC-ALT
DC-ALT.contoso.local
```

If the same IP address has since been assigned to another system, do not delete based solely on the IP address. Also verify the name and purpose of the record.

## 8.12 Remove PTR Records in Reverse Lookup Zones

Check all relevant reverse lookup zones for PTR records of the failed domain controller. Remove only records that clearly point to its full DNS name:

```text
DC-ALT.contoso.local
```

Take into account:

- IPv4 reverse lookup zones under `in-addr.arpa`
- IPv6 reverse lookup zones under `ip6.arpa`
- multiple reverse lookup zones across multiple sites or network segments

NS cleanup only removes name server records. PTR records must be checked and removed separately.

## 8.13 Check SRV Records

Domain controllers register numerous SRV records for LDAP, Kerberos, password changes, Global Catalog, and site-specific services.

Pay particular attention to the following folders:

```text
_ldap
_kerberos
_kpasswd
_gc
_tcp
_udp
_sites
```

These are typically located within the DNS zones:

```text
<Ihre-Domäne>
_msdcs.<Ihre-Gesamtstruktur>
```

Depending on the DNS zone structure, the entries may be located in paths such as:

```text
_tcp.<Ihre-Domäne>
_udp.<Ihre-Domäne>
_sites.<Ihre-Domäne>
_tcp.dc._msdcs.<Ihre-Domäne>
_sites.dc._msdcs.<Ihre-Domäne>
_tcp.gc._msdcs.<Ihre-Gesamtstruktur>
_sites.gc._msdcs.<Ihre-Gesamtstruktur>
```

Remove only SRV records whose target clearly points to the failed domain controller:

```text
DC-ALT.contoso.local
```

Do not blindly delete entire folders such as `_ldap`, `_kerberos`, `_tcp`, `_udp`, `_gc`, or `_sites`. These normally contain entries still required by the functioning domain controllers.

## 8.14 Remove the DSA GUID CNAME in `_msdcs`

A CNAME record with the old domain controller's DSA GUID may exist in the following zone:

```text
_msdcs.<Gesamtstruktur-Stammdomäne>
```

The record has roughly the following format:

```text
<DSA-GUID>._msdcs.contoso.local
```

It points to:

```text
DC-ALT.contoso.local
```

If the CNAME record clearly belongs to the permanently removed domain controller, it should be removed.

Do not delete the GUID solely based on its appearance. Always check the target of the CNAME record and compare it with the full DNS name of the failed domain controller.

## 8.15 Check Glue Records and Delegations

Check existing delegations in parent DNS zones. A delegation may still contain the following records:

- an NS record for the failed DNS server
- an associated A glue record
- an associated AAAA glue record

Only remove stale glue records after the corresponding NS record has been removed or changed to a functioning DNS server.

Exercise particular caution if the same host record is still used by another functioning delegation.

## 8.16 Check DNS Zone Properties

Open the properties of each particularly relevant DNS zone and check the **Name Servers** tab.

After automated cleanup, this manual check primarily serves as verification. Pay particular attention to:

- the domain zone
- the `_msdcs.<Forest Root Domain>` zone
- important application zones
- reverse lookup zones
- delegated zones

The failed DNS server must no longer appear there as an authoritative name server.

## 8.17 Check Additional DNS References

If the failed domain controller was also a DNS server, additionally check:

- DNS forwarders
- conditional forwarders
- stub zones
- secondary zones
- zone transfer targets
- notification lists for zone transfers
- DNS policies, if used
- Name Resolution Policies, if present

Remove or replace references to the failed DNS server.

For conditional forwarders, check whether they are stored in Active Directory and replicated to other DNS servers. In that case, make the change on a writable DNS domain controller and then verify replication.

## 8.18 Check DNS Configuration of Clients and Servers

Check whether the failed DNS server is still distributed via DHCP or configured statically.

Pay particular attention to:

- DHCP Option 006
- DHCP policies
- DHCP scope options
- DHCP server options
- static network configuration of servers
- network configuration of the remaining domain controllers
- hypervisors
- network devices
- VPN configurations
- applications and appliances
- printers and scanners
- management interfaces
- backup and monitoring systems
- firewall and proxy configurations

Display current IPv4 DNS configuration:

```powershell
Get-DnsClientServerAddress -AddressFamily IPv4
```

Display current IPv6 DNS configuration:

```powershell
Get-DnsClientServerAddress -AddressFamily IPv6
```

Compact display of all interfaces with configured DNS servers:

```powershell
Get-DnsClientServerAddress |
    Where-Object {
        $_.ServerAddresses.Count -gt 0
    } |
    Select-Object InterfaceAlias, AddressFamily, ServerAddresses |
    Format-Table -AutoSize
```

Pay particular attention to the DNS client configuration of the remaining domain controllers. The IP address of the failed DNS server must no longer be entered there as the preferred or alternate DNS server.

## 8.19 Check DHCP Configuration

If the DNS server address is distributed via DHCP, check at least DHCP Option 006 at the following levels:

1. DHCP server options
2. Scope options
3. DHCP policies
4. Reservations with overriding options

After a change, clients may need to renew their DHCP lease:

```cmd
ipconfig /release
ipconfig /renew
```

> **Caution:** `ipconfig /release` can interrupt an existing remote connection. Do not use these commands on servers with static network configuration.

## 8.20 Flush Local DNS Caches

After making the changes, the local DNS cache can be flushed on Windows systems:

```cmd
ipconfig /flushdns
```

Then test whether stale name resolution is still present:

```cmd
nslookup DC-ALT.contoso.local
```

For a completely removed server, no stale name resolution should be returned anymore, unless the name is intentionally reused elsewhere.

## 8.21 Re-register DNS Records of Remaining Domain Controllers

A functioning domain controller can re-register its host records:

```cmd
ipconfig /registerdns
```

Additionally, the Netlogon service can be restarted to re-register the domain-specific DNS records:

```powershell
Restart-Service Netlogon
```

Restarting the Netlogon service should be done thoughtfully and preferably outside critical logon or maintenance windows.

## 8.22 Verify DNS Registration

After re-registration, verify the DNS records of the remaining domain controllers.

Query domain LDAP service records:

```cmd
nslookup -type=SRV _ldap._tcp.dc._msdcs.contoso.local
```

Query Global Catalogs via the forest root domain:

```cmd
nslookup -type=SRV _ldap._tcp.gc._msdcs.contoso.local
```

Check Kerberos service records:

```cmd
nslookup -type=SRV _kerberos._tcp.contoso.local
```

Replace `contoso.local` with the actual DNS name of the domain or forest root domain.

The returned records must no longer point to the failed domain controller.

## 8.23 Trigger and Verify Active Directory Replication

If the DNS zones are Active Directory-integrated, the changes are replicated via Active Directory. Trigger replication if needed on a remaining domain controller:

```cmd
repadmin /syncall /AdeP
```

Then check the replication summary:

```cmd
repadmin /replsummary
```

If errors occur, display the detailed replication connections:

```cmd
repadmin /showrepl *
```

Then spot-check NS, SRV, and host records on another DNS domain controller.

Avoid deleting the same AD-integrated DNS records immediately and simultaneously on all DNS servers. Perform the cleanup first on one writable DNS domain controller and then verify proper replication.

## 8.24 Run DNS Diagnostics

Run DNS diagnostics on a remaining domain controller:

```cmd
dcdiag /test:dns /v
```

For an overview across all domain controllers in the forest:

```cmd
dcdiag /test:dns /e /v
```

The detailed output can be written to a file:

```cmd
dcdiag /test:dns /e /v > C:\Temp\dcdiag-dns.txt
```

Check the output in particular for:

- failed name resolution
- missing SRV records
- stale references to the failed server
- registration errors
- delegation errors
- forwarder issues
- unreachable DNS servers

## 8.25 Final Check

Finally, search the remaining DNS servers for:

- the short name of the failed domain controller
- its full DNS name
- its former IPv4 address
- its former IPv6 address
- its DSA GUID
- its old NS records
- its SRV targets
- its PTR records
- its occurrences in delegations
- its occurrences in forwarders and zone transfer configurations

Check at least the following areas:

```text
Forward-Lookupzonen
Reverse-Lookupzonen
_msdcs.<Gesamtstruktur-Stammdomäne>
Delegierungen
Bedingte Weiterleitungen
Sekundäre Zonen
Stubzonen
Zonentransferkonfigurationen
DHCP-Optionen
Statische DNS-Clientkonfigurationen
```

The DNS cleanup is complete when:

- the failed server is no longer listed as a name server of any zone,
- no stale A, AAAA, or PTR records remain,
- no SRV records point to it anymore,
- its DSA GUID CNAME has been removed from `_msdcs`,
- no forwarders or delegations point to it anymore,
- clients and servers no longer use it as a DNS server,
- the remaining domain controllers have properly registered their DNS records,
- Active Directory replication works without relevant errors,
- and `dcdiag /test:dns` no longer reports errors caused by the removed server.

# 9. Check Computer Object and Other Orphaned Objects

Check in **Active Directory Users and Computers** whether the old domain controller's computer account has been completely removed.

With PowerShell:

```powershell
Get-ADComputer -Identity "DC01"
```

If the command reports that the object was not found, the computer account has already been removed.

Additionally, check whether a domain controller object is still returned:

```powershell
Get-ADDomainController -Identity "DC01"
```

Replace `DC01` with the name of the failed server.

# 10. Trigger Replication After Cleanup

Trigger replication on the remaining domain controllers:

```cmd
repadmin /syncall /AdeP
```

Meaning of the options used:

- `/A`: All naming contexts
- `/d`: Display server names in messages
- `/e`: Include cross-site replication
- `/P`: Push changes outward

Then check again:

```cmd
repadmin /replsummary
```

And:

```cmd
repadmin /showrepl *
```

If only one domain controller remains, there is no replication partner. In this case, `repadmin` cannot be expected to report successful replication to a second server. However, no active references to the removed server should remain.

# 11. Run Active Directory Diagnostics

After cleanup, run a comprehensive check:

```cmd
dcdiag /e /c /v
```

DNS check:

```cmd
dcdiag /test:dns /e /v
```

Check the SYSVOL and NETLOGON shares:

```cmd
net share
```

On each remaining domain controller, at least the following shares should be present:

```text
NETLOGON
SYSVOL
```

Also check the SYSVOL replication status:

```cmd
dcdiag /test:sysvolcheck /test:advertising
```

# 12. Check Event Logs

Open Event Viewer:

```cmd
eventvwr.msc
```

Pay particular attention to:

- Directory Service
- DNS Server
- DFS Replication
- System
- Active Directory Web Services

Look for recurring messages that continue to reference the removed domain controller, its GUID, its DNS name, or its IP address.

Isolated older events are not automatically problematic after cleanup. What matters is whether new errors continue to occur.

# 13. Check Time Service

If the failed domain controller was the PDC Emulator or the external time source, the time configuration must be checked.

Display current status:

```cmd
w32tm /query /status
```

Display configuration:

```cmd
w32tm /query /configuration
```

Display source:

```cmd
w32tm /query /source
```

The PDC Emulator of the forest root domain should synchronize against a reliable external time source. Other domain members normally follow the Active Directory time hierarchy.

# 14. Check DHCP

If the failed server was running DHCP:

1. Check whether another DHCP server is available.
2. Check DHCP authorization in Active Directory.
3. If applicable, remove the old DHCP server from the list of authorized servers.
4. Ensure that DHCP Option 006 distributes reachable DNS servers.
5. Check Option 015 for the correct DNS suffix.

Authorized DHCP servers can be viewed with the DHCP PowerShell module installed:

```powershell
Get-DhcpServerInDC
```

Only remove a no-longer-existing DHCP server from authorization if the name and IP address clearly match:

```powershell
Remove-DhcpServerInDC -DnsName "DC01.contoso.local" -IPAddress 192.0.2.10
```

Replace the example name and example address with the actual values.

# 15. Check References in Group Policies and Scripts

Search for hardcoded references to the old server, for example:

```text
\\DC01\Freigabe
LDAP://DC01
DC01.contoso.local
192.0.2.10
```

Pay particular attention to:

- Logon scripts
- Group Policies
- Drive mappings
- Printer mappings
- Scheduled tasks
- Service accounts and services
- Monitoring
- Backup software
- Applications with LDAP or LDAPS bindings
- Certificate templates and certificate authorities
- DFS Namespace targets

For services, use the domain name or suitable highly available service names whenever possible instead of a hardcoded single domain controller.

# 16. Special Case: Certificate Authority

If an Active Directory Certificate Authority was installed on the failed domain controller, domain controller metadata cleanup is not sufficient.

In this case, you must additionally consider:

- Backup or restoration of the CA database
- Private key of the certificate authority
- CA certificate
- CRL distribution points
- AIA publication
- Certificate templates
- References in Active Directory
- Certificate auto-enrollment
- OCSP configuration

Do not blindly delete CA objects if issued certificates are still in use or need to be validated.

# 17. Never Power On the Old Domain Controller Unchanged

After a forced removal and metadata cleanup:

- Do not reconnect the old domain controller to the production network.
- Do not start an old virtual machine unchanged.
- Do not roll back and use an old snapshot of a domain controller in production.
- Do not run a parallel installation with the same computer account.

If the hardware or virtual machine is to be reused:

1. Disconnect the network connection first.
2. Reinstall the operating system or securely reset the machine to a state prior to the domain controller role.
3. Ensure that no old Active Directory database is used anymore.
4. Assign a unique computer name and proper IP configuration.
5. Rejoin the server to the domain.
6. If needed, properly promote it to a domain controller again.

# 18. If the Old Server Unexpectedly Becomes Available Again

If metadata cleanup has already been performed or FSMO roles have been forcibly seized, the old domain controller must not be put back into service normally.

The safe procedure is:

1. Keep the server disconnected from the network.
2. Back up any required non-AD data only via a controlled process.
3. Reinstall the operating system.
4. Rejoin the server as a member server.
5. If needed, promote it to a domain controller again.

# 19. Final Verification

Cleanup is successful when all of the following points are met:

- The failed server no longer appears in the **Domain Controllers** OU.
- It no longer appears in **Active Directory Sites and Services**.
- `Get-ADDomainController -Filter *` no longer displays it.
- `netdom query fsmo` shows only reachable FSMO role holders.
- DNS contains no relevant A, AAAA, CNAME, NS, or SRV records of the old server.
- DHCP does not distribute the old DNS server address.
- The remaining domain controllers replicate without errors.
- `dcdiag` reports no current critical errors related to the removed server.
- SYSVOL and NETLOGON are available on the remaining domain controllers.
- Applications do not use any hardcoded reference to the removed server.
- The old domain controller remains permanently offline or is completely reinstalled.

# 20. Compact Command Overview

```powershell
# Vorhandene Domänencontroller
Get-ADDomainController -Filter * |
    Select-Object HostName, Site, IPv4Address, IsGlobalCatalog, OperationMasterRoles

# FSMO-Rollen
Get-ADDomain | Select-Object PDCEmulator, RIDMaster, InfrastructureMaster
Get-ADForest | Select-Object SchemaMaster, DomainNamingMaster

# Beispiel: Erzwungene Übernahme aller FSMO-Rollen
Move-ADDirectoryServerOperationMasterRole `
    -Identity "DC02" `
    -OperationMasterRole SchemaMaster,DomainNamingMaster,PDCEmulator,RIDMaster,InfrastructureMaster `
    -Force

# Kontrolle auf ein altes Computerobjekt
Get-ADComputer -Identity "DC01"

# Kontrolle auf ein altes Domänencontrollerobjekt
Get-ADDomainController -Identity "DC01"

# DNS-Konfiguration
Get-DnsClientServerAddress -AddressFamily IPv4
```

```cmd
netdom query fsmo
repadmin /replsummary
repadmin /showrepl *
repadmin /syncall /AdeP
dcdiag /e /c /v
dcdiag /test:dns /e /v
dcdiag /test:sysvolcheck /test:advertising
ipconfig /flushdns
ipconfig /registerdns
w32tm /query /status
w32tm /query /source
```

# Recommended Order

1. Ensure that at least one functioning domain controller exists.
2. Check replication and DNS.
3. Identify and, if necessary, seize FSMO roles.
4. Check dependencies such as DNS, DHCP, Global Catalog, time service, and Certificate Authority.
5. Delete the domain controller object via **Active Directory Users and Computers**.
6. Check **Active Directory Sites and Services** for remnants.
7. If necessary, use `ntdsutil` for metadata cleanup.
8. Clean up DNS, DHCP, and application references.
9. Trigger replication.
10. Check `repadmin`, `dcdiag`, DNS, and event logs.
11. Keep the old machine permanently offline or completely reinstall it.
