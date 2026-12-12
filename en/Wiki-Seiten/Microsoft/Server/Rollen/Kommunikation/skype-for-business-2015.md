---
title: Skype for Business 2015
description: 
published: true
date: 2023-12-27T12:21:59.895Z
tags: 
editor: markdown
dateCreated: 2023-12-10T10:19:00.479Z
---

# Skype for Business 2015

## <span class="mw-headline" id="bkmrk-installation-1">Installation</span>

### <span class="mw-headline" id="bkmrk-in-place-upgrade-1">In-Place Upgrade</span>

There are already very good articles out there, so here are just the corresponding links. Note! All prerequisites for installing Skype for Business must be followed strictly; otherwise the installation will not start, even if you might hesitate about providing 32 GB of free disk space and .NET Framework 3.5. 1. This link describes the SQL prerequisite well and includes a version-check script:

```
https://markvale.wordpress.com/2015/05/02/skype-for-business-server-in-place-upgrade-step-by-step/
```

2\. Here is the main Front End upgrade:

```
http://windowspbx.blogspot.de/2015/04/step-by-step-skype-for-business-server.html
```

3\. Finally, the Edge Server upgrade:

```
http://www.haveyourebooted.com/upgrade-lync-2013-edge-server-to-skype-for-business/
```

### <span class="mw-headline" id="bkmrk-exchange-2013-integr-1">Exchange 2013 Integration</span>

1. Cd $exscripts <dl><dt>`.\Configure-EnterprisePartnerApplication.ps1 –AuthMetadataURL <a class="external free" href="https://skypefe.fqdn/metadata/jason/1" rel="nofollow">https://SkypeFE.fqdn/metadata/jason/1</a> -ApplicationType “Lync”`</dt></dl>
    - Creates an account in AD: "LyncEnterprise-ApplicationAccount"
    - Creates RBAC permissions.
    
    <dl><dt>Verifiable via</dt><dd>`Get-ManagementRoleAssignment -Roleassignee LyncEnterprise-ApplicationAccount`</dd></dl>
    - Creates partner applications.
    
    <dl><dt>Verifiable via</dt><dd>`Get-PartnerApplication Lync* | fl`</dd></dl>
2. Retrieve the Autodiscover URL: `Get-ClientAccessServer | Select Name,*uri*`
3. S4B PowerShell: `New-CSPartnerApplication –Identity Exchange –ApplicationTrustLevel Full –MetadataURL <a class="external free" href="https://webmail.fqdn/autodiscover/metadata/json/1" rel="nofollow">https://webmail.fqdn/autodiscover/metadata/json/1</a>`
4. Initial connectivity test: `Test-CSEXStorageConnectivity`
5. Trust the Exchange certificate on the S4B server: 
    1. Navigate to **C:\\Program Files\\Microsoft\\Exchange Server\\V15\\ClientAccess\\Owa**
    2. Open `web.config`
    3. Under *&lt;appSettings&gt;*, add the following entries: 
        - &lt;add key=”IMCertificateThumbprint” value=”Exchange ThumbPrint” /&gt;
        - &lt;add key=”IMServerName” value=”S4B-FQDN” /&gt;
6. OWA integration: 
    1. Check whether Unified Communications Managed API 4.0 is installed: 
        - `Get-Item “hklm:\system\CurrentControlSet\Services\MSExchange OWA\InstantMessaging”`
    2. Apply the settings: <dl><dt>`Get-OWAVirtualDirectory | Set-OWAVirtualDirectory –InstantMessagingType OCS`</dt><dt>`Get-OWAVirtualDirectory | Ft Name,InstantMessagingEnabled,InstantMessagingType –AutoSize`</dt><dt>`Get-OWAMailboxPolicy | ft Name,InstantMessagingEnabled,InstantMessagingType -AutoSize`</dt><dt>`Get-OWAMailboxPolicy | Set-OWAMailboxPolicy -InstantMessagingType OCS`</dt></dl>
    3. Open CMD: <dl><dt>`Cd \Windows\system32\inetsrv`</dt><dt>`Appcmd.exe recycle apppool /apppool.name:”MSExchangeOWAAppPool”`</dt><dt>If needed, also run `iisreset /noforce`</dt></dl>
7. Create the S4B trusted application: 
    1. Find the site and note it for the next command: `Get-CSSite`
    2. Create the pool: <dl><dt>`New-CSTrustedApplicationPool –Identity <Exchange-FQDN> -Registrar <Skye-for-Business-FQDN> -Site <Site-Name> -RequiresReplication $False`</dt></dl>
    3. Create the application: <dl><dt>`New-CSTrustedApplication –ApplicationID EXOWA –TrustedApplicationPoolFQDN <Exchange-FQDN> -Port <Random-High-Port>`</dt></dl>
    4. Publish the topology: `Enable-CSTopology`

#### <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://www.msexchange.org/articles-tutorials/exchange-server-2013/migration-deployment/integrating-exchange-server-2013-and-skype-business-server-2015-part1.html" rel="nofollow">http://www.msexchange.org/articles-tutorials/exchange-server-2013/migration-deployment/integrating-exchange-server-2013-and-skype-business-server-2015-part1.html</a>
```

### <span class="mw-headline" id="bkmrk-exchange-2016-integr-1">Exchange 2016 Integration</span>

The source provides a good description of a complete new integration; my note below refers only to updating an existing integration (specifically OWA presence) after replacing a certificate.

1. Connect to the Exchange server
2. Open an elevated Exchange PowerShell
3. Copy the current thumbprint of the Exchange Server Authentication certificate (e.g., used by the UM role): `Get-ExchangeCertificate`
4. Find the name of the existing configuration: `Get-SettingOverride`
5. Apply the new settings: `Set-SettingOverride -Identity "VorhandenerNameDerConfig" -Parameters @(“IMServerName=FQDN S4B Frontend”,”IMCertificateThumbprint=vorher kopierter Thumbprint”)`
6. Refresh the configuration with the following command: `Get-ExchangeDiagnosticInfo -Server $ENV:COMPUTERNAME -Process Microsoft.Exchange.Directory.TopologyService -Component VariantConfiguration -Argument Refresh`
7. Restart the web app pool: `Restart-WebAppPool MSExchangeOWAApppool`

#### <span class="mw-headline" id="bkmrk-quelle%3A-3">Source:</span>

```
<a class="external free" href="http://lyncdude.com/2015/10/06/the-complete-skype-for-business-exchange-2016-integration-guide-part-i/index.html" rel="nofollow">http://lyncdude.com/2015/10/06/the-complete-skype-for-business-exchange-2016-integration-guide-part-i/index.html</a>
```

#### <span class="mw-headline" id="bkmrk-fehler-500-bei-neuei-1">Error 500 During Initial Setup</span>

If the following error appears when trying to add Exchange as a partner application:  
![NewCSPartnerApp-Error500.png](/media/NewCSPartnerApp-Error500.png)
You can check with a modern browser whether the signing certificate has become invalid; IE simply shows an error 500.  
![SignaturZertUngueltig.png](/media/SignaturZertUngueltig.png)  
The displayed thumbprint belongs to a certificate that no longer exists on the Exchange server.  
You can double-check this stored (incorrect) value in the Exchange Shell with `Get-AuthConfig`.  
To update the certificate, go through the following steps:

1. Run `Get-ExchangeCertificate`, find and copy the thumbprint of the "Microsoft Exchange Server Auth" certificate
2. `$a = Get-Date`
3. `Set-AuthConfig -NewCertificateThumbprint KopierterFingerabdruck -NewCertificateEffectiveDate $a`
4. `Set-AuthConfig -PublishCertificate`
5. `Set-AuthConfig -ClearPreviousCertificate`
6. `iisreset`

##### <span class="mw-headline" id="bkmrk-quelle%3A-5">Source:</span>

```
<a class="external free" href="https://docs.microsoft.com/de-de/archive/blogs/jenstr/getting-internal-server-error-500-when-creating-new-cspartnerapplication-for-exchange-2013" rel="nofollow">https://docs.microsoft.com/de-de/archive/blogs/jenstr/getting-internal-server-error-500-when-creating-new-cspartnerapplication-for-exchange-2013</a>
```

## <span class="mw-headline" id="bkmrk-einstellungen-1">Settings</span>

### <span class="mw-headline" id="bkmrk-mediation-server-1">Mediation Server</span>

[Set Up S4B Mediation Server](https://wiki.eidolf.de/index.php/S4B_Mediation_Server_Einrichten "S4B Mediation Server Einrichten")

### <span class="mw-headline" id="bkmrk-offline-nachrichten-1">Offline Messages</span>

#### <span class="mw-headline" id="bkmrk-quelle%3A-7">Source:</span>

```
<a class="external free" href="https://support.office.com/en-us/article/Turn-on-or-off-Offline-Messages-for-admins-8967a77f-caa2-4680-aa22-8faa32c716e4?ui=en-US&rs=en-US&ad=US" rel="nofollow">https://support.office.com/en-us/article/Turn-on-or-off-Offline-Messages-for-admins-8967a77f-caa2-4680-aa22-8faa32c716e4?ui=en-US&rs=en-US&ad=US</a>
```