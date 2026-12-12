---
title: Exchange General
description: 
published: true
date: 2026-05-11T18:44:06.967Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:33:03.680Z
---

# Anonymous Relay

## Enable

```
New-ReceiveConnector -Name "Anonymous Relay" -Usage Custom -PermissionGroups AnonymousUsers -Bindings ServerIP:25 -RemoteIPRanges AnonymerClient
```

```
Get-ReceiveConnector "Anonymous Relay" | Add-ADPermission -User "NT AUTHORITY\ANONYMOUS LOGON" -ExtendedRights "Ms-Exch-SMTP-Accept-Any-Recipient"
```

On a German AD, the user must be replaced with **NT-AUTORITÄT\\ANONYMOUS-ANMELDUNG**.

## Query

General Anonymous:

```
Get-ReceiveConnector | Get-ADPermission | where {$_.User -like '*anonymous*'} | ft identity,user,extendedrights,accessrights
```

Filter to Any Recipient:

```
Get-ReceiveConnector | Get-ADPermission | where {$_.User -like '*anonymous*' -and $_.ExtendedRights -like 'Ms-Exch-SMTP-Accept-Any-Recipient'} | ft identity,user,extendedrights,accessrights
```

## Exchange 2010 (older wiki entry)

[exchange-2010-zulassen-von-anonymem-relay-fur-einen-empfangsconnector](/en/Wiki-Seiten/Microsoft/Server/Rollen/Exchange/exchange-2010-zulassen-von-anonymem-relay-fur-einen-empfangsconnector)

# Delete Databases

This solution specifically deals with the first database on an Exchange server where system mailboxes reside.  
If the Exchange servers are in different domains, it may be that all system mailboxes are only displayed with the following command.  
`set-adserversettings -viewentireforest $true`
Next, you can check all remaining mailboxes with the following commands.

```
get-mailbox -Database "Mailbox Database"
get-mailbox -Database "Mailbox Database" -AuditLog
get-mailbox -Database "Mailbox Database" -Archive
get-mailbox -Database "Mailbox Database" -Arbitration
get-mailbox -Database "Mailbox Database" -PublicFolder
get-mailbox -Database "Mailbox Database" -RemoteArchive
get-mailbox -Database "Mailbox Database" -Monitoring
get-mailbox -Database "Mailbox Database" -AuxAuditLog
get-mailbox -Database "Mailbox Database" -Migration
get-mailbox -Database "Mailbox Database" -GroupMailbox
```

If a mailbox is still found somewhere, you can move it as follows (adjust the flag as needed; this is a schematic example).  
`get-mailbox -Database "Mailbox Database" -Arbitration | New-MoveRequest -TargetDatabase "DBSYS_Database_New"`  
Afterwards you can delete the database with the following command.  
`remove-mailboxdatabase "Mailbox Database"`

# Impersonation Rights

Extended AD permission to grant a service user permission to mailboxes on their behalf.

## Usage Examples

### Permission of a Service Account on Shared Mailboxes in an AD Group

1. Create Management Scope (select AD group) 
    1. Create a Security Group in AD and add the target shared mailboxes as members.
    2. Copy the **distinguishedName** from the ADUC Attribute Editor.
    3. Create the scope with the Exchange Management Shell. <dl><dd>`New-ManagementScope -RecipientRestrictionFilter {((MemberOfGroup -eq "distinguishedName") -and (RecipientType -eq "UserMailbox"))}`</dd></dl>
2. Assign permission 
    1. Connect to the Exchange Management Console
    2. Under Permissions &gt; Admin roles, click the plus sign <dl><dd>[![Exchange-Impersonation-001.png](https://wiki.eidolf.de/images/c/c9/Exchange-Impersonation-001.png)](https://wiki.eidolf.de/index.php/Datei:Exchange-Impersonation-001.png)</dd></dl>
    3. Here you create the new role group with the impersonation rights 
        1. Fill in the name of the role group
        2. Select the previously created write scope
        3. Select the impersonation rights
        4. Select which account receives the permission
        
        <dl><dd>[![Exchange-Impersonation-002.png](https://wiki.eidolf.de/images/c/cf/Exchange-Impersonation-002.png)](https://wiki.eidolf.de/index.php/Datei:Exchange-Impersonation-002.png)</dd></dl>

# Exchange a Restart Is Pending

Delete the following registry entry:

```
HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Session Manager\PendingFileRenameOperations
```

## Source:

```
<a class="external free" href="https://technet.microsoft.com/de-de/library/cc164360%28v=exchg.80%29.aspx" rel="nofollow">https://technet.microsoft.com/de-de/library/cc164360%28v=exchg.80%29.aspx</a>
```

# Change Exchange Receive Connector EHLO / HELO Server

[exchange-helo-begrussung-andern](/en/Wiki-Seiten/Microsoft/Server/Rollen/Exchange/exchange-helo-begrussung-andern)

# Change Exchange Queue Path

## Move Existing Queue

You can also use the version described under **Create New Queue** for an existing queue, but there is a script that handles all tasks automatically.


1. Open an administrative Exchange PowerShell.
2. `cd $ExScripts`
3. If you want to move the entire queue to **drive H:**, use the following code.
		No **folders** need to be created on drive H:; they are created and permissioned by the script.
    `.\Move-TransportDatabase.ps1 -queueDatabasePath 'H:\TransportRoles\data\Queue' -queueDatabaseLoggingPath
    'H:\TransportRoles\data\Queue\Logs' -iPFilterDatabasePath 'H:\TransportRoles\data\IpFilter' -iPFilterDatabaseLoggingPath
    'H:\TransportRoles\data\IpFilter' -temporaryStoragePath 'H:\TransportRoles\data\Temp'`

## Create New Queue

1. Open CMD as Admin
2. Enter the command `Notepad %ExchangeInstallPath%Bin\EdgeTransport.exe.config `
3. Change the following keys
```
<add key="QueueDatabasePath" value="<LocalPath>" />
<add key="QueueDatabaseLoggingPath" value="<LocalPath>" />
```
4. Restart the Exchange Transport service
```
net stop MSExchangeTransport 
&&
net start MSExchangeTransport 
```

## Source:

http://technet.microsoft.com/en-us/library/bb125177(v=exchg.150).aspx

# Change Exchange DAG IP

## Source:

https://blogs.technet.microsoft.com/pfemsgil/2012/08/01/changing-dag-dag-members-ip-addresses/

# Exchange Database Index "Failed and Suspended"

1. Check all databases with the following command
`Get-MailboxDatabaseCopyStatus * | ft -auto`
2. Stop services 
`stop-service MSExchangeFastSearch`
`stop-service HostControllerService`
3. In the database path, search for "GUID.Single" folders and delete them
4. Start services 
`start-service MSExchangeFastSearch`
`start-service HostControllerService`

I have found that this fix alone is unfortunately not enough; for me it only started working properly again after I performed a reboot.

## Source:

https://practical365.com/exchange-server/fix-failed-database-content-index-exchange-2013/

# Exchange Database "Dirty Shutdown"

1. Open Exchange PowerShell
2. Check whether the status applies: `eseutil /mh "c:\Datenbankpfad\Defekte-Mailbox-Datenbank.edb"`; under **State** it should say Dirty Shutdown.
3. Check the associated log files: `eseutil /ml c:\Datenbank-Logdateipfad\E00`; the log files should all be displayed with **OK** or **No damaged log files were found** at the end in order to continue.
4. Then enter the following command to bring the database back into a consistent state:
5. `eseutil /R E00 /l "c:\Datenbank-Logdateipfad" /s "c:\Datenbankpfad" /d "c:\Datenbankpfad"`
	/L (Case Sensitive) is optional for log output
  Paths:
  /l Path to the log files of the database to be recovered (required)
  /s Path to the database file - treated as **System files** path (optional)
  /d Path to the database file - no filename (required)

## Source:
http://blogs.technet.com/b/mspfe/archive/2012/09/06/why-exchange-databases-might-remain-dirty-after-eseutil-r-recovery.aspx

# Display / Read Exchange Version
## With PowerShell
### Display Main Version
`Get-ExchangeServer | ft Name, Edition, AdminDisplayVersion`
### Display Including Security Updates
```
$ExchangeServers = Get-ExchangeServer | Sort-Object Name
ForEach ($Server in $ExchangeServers) {
    Invoke-Command -ComputerName $Server.Name -ScriptBlock { Get-Command Exsetup.exe | ForEach-Object { $_.FileversionInfo } }
}
```
![exchange-detail-version.png](/media/exchange-detail-version.png)
### Source:
https://www.alitajran.com/find-exchange-version-with-powershell/
# Exchange Certificates

## Let´s Encrypt

Request certificates for the Exchange Server from Let´s Encrypt using PowerShell.

### Source:

https://www.frankysweb.de/exchange-2016-kostenlose-zertifikate-von-lets-encrypt/

## Assign Certificate Directly to an SMTP Connector

```
Get-ExchangeCertificate

$cert = Get-ExchangeCertificate -Thumbprint Thumprint-des-Zertifikats

	Optional, wenn Zertifikat noch nicht aktiviert wurde:
  Enable-ExchangeCertificate -Thumbprint $cert.Thumbprint -Services SMTP
	Nicht das Default ersetzen

$tlscertificatename = "<i>$($cert.Issuer)<s>$($cert.Subject)"

Get-ReceiveConnector

Set-ReceiveConnector "EXServer\Client Frontend Connector" -TlsCertificateName $tlscertificatename
```

### Source:

https://practical365.com/exchange-server/configuring-the-tls-certificate-name-for-exchange-server-receive-connectors/

## Find Out Exchange Standard / Default Certificate
The default SMTP certificate should actually be left on the one that Exchange issues itself.
If it was changed anyway and you want to check which certificate is stored as the default, I have created the following script.

Link:
[Exchange-GetDefaultSMTP.ps1](https://github.com/Eidolf/Public-Scripts/blob/main/Exchange/Exchange-GetDefaultSMTP.ps1){target=_blank}

## Renew Exchange Delegation Federation Certificate

1. Check whether the current certificate has expired: `Get-ExchangeCertificate -Thumbprint (Get-FederationTrust).OrgCertificate.Thumbprint | Format-Table -Auto Thumbprint,NotAfter`
2. If the certificate has expired, check the source of this entry
3. If not, issue a new one: `$SKI = [System.Guid]::NewGuid().ToString("N"); New-ExchangeCertificate -DomainName 'Federation' -FriendlyName "Exchange Delegation Federation" -Services Federation -SubjectKeyIdentifier $SKI -PrivateKeyExportable $true`
4. Copy the thumbprint of the certificate for the next step.
5. Set the new certificate as the federation certificate: `Set-FederationTrust -Identity "Microsoft Federation Gateway" -Thumbprint <Thumbprint without brackets> -RefreshMetaData`
6. Change Federation Proof DNS entry: 
6.1. Read out: `Get-FederatedDomainProof -DomainName <Domain> | Format-List Thumbprint,Proof`
6.2. Copy the new hash value (the Proof value shown at the top; the old one is shown below) and set it in public DNS for each federated domain
7. If there are multiple Exchange servers, check with the following command whether the certificate has been distributed: `$Servers = Get-ExchangeServer; $Servers | foreach {Get-ExchangeCertificate -Server $_ | Where {$_.Services -match 'Federation'}} | Format-List Identity,Thumbprint,Services,Subject`
8. Activate the new certificate: `Set-FederationTrust -Identity "Microsoft Federation Gateway" -PublishFederationCertificate`
9. Check whether it worked:
9.1 `Get-FederationTrust | Format-List *priv*`
9.2 `Test-FederationTrust -UserIdentity <Email address from your own organization>`

### Source:

https://docs.microsoft.com/en-us/exchange/renew-the-federation-certificate-exchange-2013-help

# Check Client Access

Using the script given in the link, you can check which client is accessing Exchange.

## Source:

http://mikefrobbins.com/2014/09/18/use-powershell-to-determine-what-outlook-client-versions-are-accessing-your-exchange-servers/

# Recovery Database (Recovery DB)

## Source:

https://www.fpweb.net/blog/creating-a-recovery-database-in-microsoft-exchange-2010/
http://www.expta.com/2009/10/how-to-use-recovery-database-in.html

# Exchange OAB

[exchange-offlineadressbuch](/en/Wiki-Seiten/Microsoft/Server/Rollen/Exchange/exchange-offlineadressbuch)

## Outlook 2016 Cannot Update the Offline Address Book

Just like the author in the source, after a migration to Exchange 2016 and switching to MAPI over HTTP, the offline address list was no longer updated on Outlook clients >2016.  
If you try it manually via **Update Folder**, the following generic error **0x8004010F** appears.  
When reading the Autodiscover config, you could see that no OAB URL is displayed, so Outlook does not know where to download the Offline Address Book from.  
The solution was to publish the Offline Address Book over the web. Previously I had never noticed this setting being disabled on an Exchange 2016; possibly the configuration had already been adjusted manually before, in any case suspicious.

1. Query whether web distribution is disabled: `Get-OfflineAddressBook | fl name,*Distribution*`
2. Set web distribution (if there are multiple address books, specify them by name first with *-Identity*): `Get-OfflineAddressBook | Set-OfflineAddressBook -GlobalWebDistributionEnabled $true`
3. Check whether it was enabled: `Get-OfflineAddressBook | fl name,*Distribution*`

### Source:

https://www.stephenwagner.com/2017/11/06/offline-address-book-missing-exchange-2016/

## Global Address List

[outlook-zeigt-nicht-die-aktuelle-global-adress-list-gal-an](/en/Wiki-Seiten/Microsoft/Office/Outlook/outlook-zeigt-nicht-die-aktuelle-global-adress-list-gal-an)

# Exchange Services
To stop all Exchange services at once and set them to disabled, run the following PowerShell commands

- `Get-Service | Where-Object {$_.DisplayName -like "Microsoft Exchange*"} | Stop-Service -Force`
Stops all services
-  `Get-Service | Where-Object {$_.DisplayName -like "Microsoft Exchange*"} | Set-Service -StartupType Disabled
`
Disables all services
