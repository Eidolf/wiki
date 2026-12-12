---
title: Exchange Online General
description: Information about Exchange Online
published: true
date: 2026-08-20T16:43:40.456Z
tags: exchange, office365, e-mail
editor: markdown
dateCreated: 2024-05-28T15:58:01.363Z
---

# Microsoft Enforces On-Prem Exchange Version
For security, Exchange Online enforces certain minimum versions of on-prem Exchange servers in hybrid environments.
As of 2024-05-28, these are all versions >= 15.01.2507.031 (Exchange Server 2016 CU23 Aug23SU).
The following message appears in the Exchange Admin Center under Reporting
![exchange-block-old-onprem.png](/media/exchange-block-old-onprem.png)

If there is no way to bring Exchange up to date, you can enable a pause for this feature in the Exchange Admin Center under Reporting.
Microsoft only allows a total of 90 days of delay per year.

Pause settings can be found here:
EAC > Reports > Mail flow > Out-of-date connecting on-premises Exchange servers > Enforcement Pause
![exchange-out-of-date-connection_001.png](/media/exchange-out-of-date-connection_001.png)

![exchange-out-of-date-connection_002.png](/media/exchange-out-of-date-connection_002.png)

![exchange-out-of-date-connection_003.png](/media/exchange-out-of-date-connection_003.png)

### Source:
https://techcommunity.microsoft.com/t5/exchange-team-blog/how-to-pause-throttling-and-blocking-of-out-of-date-on-premises/ba-p/4007169
https://practical365.com/microsoft-block-old-exchange-servers/

# SMTP Send via Office 365
Microsoft tries by all means to block insecure connections, which is clearly the right direction.
However, there are unfortunately a few workflows where you want to bypass this.
> I would not configure the following settings in a corporate environment
{.is-danger}

## Initial Situation
As noted in the warning, I only wrote this guide for a private issue.
I wanted to send messages from my Fritzbox because DKIM would have been required through my domain provider and it had no option to set that up.
With Office 365 SMTP I unfortunately ran into the security policies as well, so here is the following setup.

## Setup
1. A mailbox with an Exchange license should be available where you can authenticate with username and password.
2. In the Microsoft Admin Portal under [Users](https://admin.cloud.microsoft/#/users){target=_blank}, find the mailbox to send from
3. In the fly-out menu, click on the **"Mail"** tab
4. In the **"Mail"** tab, click on **"Manage email apps"** and check **"Authenticated SMTP"**
![exchange-authentifiziertes-smtp-001.png](/media/exchange-authentifiziertes-smtp-001.png)
5. From here, switch to the [EntraID Portal > Overview](https://entra.microsoft.com/#view/Microsoft_AAD_IAM/TenantOverview.ReactView/initialValue//tabId//recommendationResourceId//fromNav/Identity){target=_blank}
6. Go to the **"Properties"** tab there and check whether Security defaults are enabled; if not, go to step 7 (as in my case) 
![exchange-authentifiziertes-smtp-002.png](/media/exchange-authentifiziertes-smtp-002.png)
7. Open Conditional Access Policies or, as visible in the previous screenshot, click on [Manage Conditional Access](https://entra.microsoft.com/#view/Microsoft_AAD_ConditionalAccess/PoliciesList.ReactView){target=_blank}.
8. In my case there is a separate policy that blocks legacy sign-ins, making it the only place for an exception.
9. In the Conditional Access Policy under **"Users or agents"**, go to **"Exclude"** and add the user under "Users and groups". 
![exchange-authentifiziertes-smtp-003.png](/media/exchange-authentifiziertes-smtp-003.png)
10. From that point on, I was able to send emails from my Fritzbox using the specified mailbox.
## Source:
https://learn.microsoft.com/en-us/exchange/clients-and-mobile-in-exchange-online/authenticated-client-smtp-submission

# Hybrid Migration Endpoint
## Cannot be set up again or the existing one runs into an error

### Symptoms

When testing an Exchange Hybrid Migration Endpoint, the following errors occur one after the other:

```
The connection to the server could not be completed.
```

When calling the MRS Proxy endpoint directly:
```
HTTP 500 Internal Server Error
Missing signing certificate.
```

After resolving the certificate error:
```
The HTTP request is unauthorized with client authentication scheme 'Negotiate'.
The authentication header received from the server was 'NTLM, Negotiate'.
```

Affected endpoint:
```
https://<Exchange-FQDN>/EWS/mrsproxy.svc
```

### Cause

There were two independent certificate issues:

1. The current Exchange Auth Certificate configured in Get-AuthConfig was no longer present on the Exchange Server. A valid certificate was already stored as NextCertificateThumbprint, but had not yet been published.

2. The upstream reverse proxy and Exchange IIS were using different TLS certificates. With Extended Protection enabled, SSL bridging therefore caused a failed channel-binding check and rejection of NTLM/Negotiate authentication.

### Solution
1. **Publish Exchange Auth Certificate**
    Check configuration:
    
    ```powershell
    Get-AuthConfig |
        Format-List CurrentCertificateThumbprint,
                    PreviousCertificateThumbprint,
                    NextCertificateThumbprint
    ```
    
    Check the certificate stored under NextCertificateThumbprint:

    ```powershell
    \$Thumbprint = (Get-AuthConfig).NextCertificateThumbprint

    Get-ExchangeCertificate -Thumbprint \$Thumbprint |
        Format-List Thumbprint,NotAfter,Status,HasPrivateKey
    ```
    
    If the certificate is valid and has a private key:
    
    ```powershell
    Set-AuthConfig -PublishCertificate
    Restart-Service MSExchangeServiceHost
    Restart-WebAppPool MSExchangeServicesAppPool
    ```

2. **Enable MRS Proxy**
    ```powershell
    Get-WebServicesVirtualDirectory |
        Set-WebServicesVirtualDirectory -MRSProxyEnabled $true

    Restart-WebAppPool MSExchangeServicesAppPool
    ```

3. **Use identical TLS certificate**
    With HTTPS SSL bridging, the reverse proxy must present the same certificate that is bound to Exchange IIS.
    
    Enable the externally used certificate on the Exchange Server for IIS:
    ```powershell
    Enable-ExchangeCertificate `
        -Thumbprint "<Zertifikatthumbprint>" `
        -Services IIS
    ```
    Then leave Extended Protection enabled on the EWS Virtual Directory:
    ```powershell
    Set-WebServicesVirtualDirectory `
        -Identity "<Server>\EWS (Default Web Site)" `
        -ExtendedProtectionTokenChecking Allow

    Restart-WebAppPool MSExchangeServicesAppPool
    ```

4. **Test connection from Exchange Online**
    ```powershell
    $Credential = Get-Credential

    Test-MigrationServerAvailability `
        -ExchangeRemoteMove `
        -RemoteServer "<Exchange-FQDN>" `
        -Credentials $Credential
    ```

Expected result:
```
Result : Success
```

### Result

The existing Migration Endpoint can continue to be used. Re-running the Hybrid Configuration Wizard or permanently disabling Extended Protection is not required.

#### Key Technical Takeaway

With a reverse proxy using HTTPS SSL bridging, the proxy and Exchange IIS must use the same TLS certificate so that the Extended Protection channel-binding check succeeds for NTLM/Negotiate authentication.
