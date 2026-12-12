---
title: OAuth SMTP Send
description: Send SMTP via an Entra app that has Exchange API permission
published: true
date: 2026-08-25T17:29:07.840Z
tags: exchange, office365, e-mail, oauth, passwordless
editor: markdown
dateCreated: 2026-08-25T17:20:08.148Z
---

# Target Picture
I had the following challenge at work: it needed to be possible to send emails via SMTP without wasting licenses, and without the option of using a connector or working directly with Graph.

In our case, this was needed for an SAP submodule, which was then supposed to be configured roughly like this:

SMTP Server: smtp.office365.com
Port: 587
Encryption: STARTTLS
Authentication: OAuth2ClientCredentials
Tenant ID: <Directory Tenant ID>
Client ID: <Application Client ID>
Client Secret or Certificate: <Secret/Certificate>
Scope: https://outlook.office365.com/.default
Username / Sender / Shared-Mailbox: sap-smtp@deine-domain.de


> Important: With OAuth2ClientCredentials, no user account logs in with a password. The app obtains a token using client_id and client_secret or a certificate. For SMTP, the token must then be used via SASL XOAUTH2. For SMTP, Microsoft describes the AUTH XOAUTH2 command with a Base64-encoded string consisting of the username and bearer token.
{.is-success}


# Prerequisites

You need:

Global Admin, Privileged Role Admin, or appropriate Entra permissions for App Registration and Admin Consent; since no Graph permissions with Admin Consent are required, the **Application Administrator** role is sufficient.

  Exchange Online Admin or corresponding Exchange roles for New-ServicePrincipal, Add-MailboxPermission, and Add-RecipientPermission.
  A sender mailbox, for example:
  sap-smtp@deine-domain.de

Exchange Online PowerShell module on your admin PC.
SAP must genuinely support OAuth2ClientCredentials, including token requests and XOAUTH2 SMTP authentication. Microsoft requires using XOAUTH2 on the SMTP protocol for SMTP OAuth.
# Procedure
## Part 1: Create App Registration in the GUI
1. Open the Entra Admin Center
  Open:
    - [https://entra.microsoft.com](https://entra.microsoft.com){target=_blank}<br>
    Go to: Identity > Applications > App registrations > New registration
    >  Microsoft requires a registered Microsoft Entra application for OAuth with IMAP, POP, or SMTP.
  {.is-info}
  
    ---

2. Register a new app
  Recommended values:
    - Name: SAP SMTP OAuth Send
    - Supported account types: Accounts in this organizational directory only<br>
    Redirect URI: leave blank
    >  For Client Credentials you normally do not need a Redirect URI because no interactive user login takes place.
  {.is-info}
    
    Then click Register.
  
3. Note the IDs
    On the overview page of the app, note down:
    - Application (client) ID
    - Directory (tenant) ID
  
    You will need both values later in the SAP module.
  
## Part 2: Create Client Secret or Certificate
**Recommendation**
If SAP supports certificates: prefer a certificate.
If SAP only supports secrets: use a Client Secret, but document the expiration date and renew it in time.

- Option A: Client Secret
  In the App Registration, open:
  Certificates & secrets > Client secrets > New client secret<br>
  Set a description, for example: SAP SMTP OAuth Secret
  Choose an expiration period.
  Create the secret.
  Copy the Value **immediately**, not just the Secret ID.

> Important: The Secret Value will not be shown in full again later.
{.is-warning}
  
### Note down:
- Client Secret Value
- Do not confuse with:
- Secret ID
- The SAP module usually needs the Secret Value.

## Part 3: Set API Permission SMTP.SendAsApp
1. Open API Permissions
In the App Registration:
API permissions > Add a permission

2. Select Office 365 Exchange Online
Then:
APIs my organization uses > Office 365 Exchange Online
> Microsoft specifies the application permission SMTP.SendAsApp for SMTP in the Client Credentials Flow.

3. Select Application Permission
Select:
Application permissions > SMTP.SendAsApp<br>
Then:
Add permissions<br>
Do not use Delegated permissions. For Option A you need Application permissions because no user logs in interactively. Microsoft explicitly distinguishes Application Permissions for Client Credentials here.
<br>
4. Grant Admin Consent
Click:
Grant admin consent for `<Tenantname>`<br>
For a single-tenant app, you can grant admin consent directly via the app configuration page in the Entra Admin Center. Microsoft notes that for apps in your own tenant, the admin consent URL flow is not required for this.
Afterwards, the permission should show:
Granted for `<Tenantname>`

## Part 4: Determine the Enterprise Application Object ID

This is a common source of errors.

You will need the following later for New-ServicePrincipal:

- Application (client) ID
- Enterprise Application Object ID


Do NOT use:

- Object ID from App registrations


Microsoft explicitly points out that the Object ID from Enterprise applications must be used, not the Object ID from App registrations, because otherwise authentication errors can occur.

Determine via the GUI
Open the Entra Admin Center.
Go to:
Identity > Applications > Enterprise applications

Search for your app:
SAP SMTP OAuth Send

Open the app.
On the overview page, note down:
- Object ID
- Application ID


The Application ID should be identical to the Application client ID from the App Registration.
However, the Object ID is a different one, and that exact one is what you need for Exchange.

## Part 5: Prepare Exchange Online PowerShell

From here on you need PowerShell.

1. Start PowerShell as admin or normal user
Preferably use PowerShell 7 or Windows PowerShell.

2. Install the module
    ```powershell
    Install-Module ExchangeOnlineManagement -Scope CurrentUser
    ```
    If a repository prompt appears, confirm with Y.
    <br>
3. Load the module
    ```powershell
    Import-Module ExchangeOnlineManagement
    ```

4. Connect to Exchange Online
    ```powershell
    Connect-ExchangeOnline -Organization <tenant-id-oder-domain>
    ```

Example:
```powershell
Connect-ExchangeOnline -Organization contoso.onmicrosoft.com
```

or:
```powershell
Connect-ExchangeOnline -Organization 11111111-2222-3333-4444-555555555555
```

Microsoft also shows Install-Module ExchangeOnlineManagement, Import-Module ExchangeOnlineManagement, and Connect-ExchangeOnline for registering the service principal.

## Part 6: Register Service Principal in Exchange Online
Now you additionally register the Entra app in Exchange Online.
Prepare values

You need:
AppId:
Application (client) ID from App Registration

ObjectId:
Object ID from Enterprise Application

DisplayName:
freely selectable, e.g. EXO-SP-SAP-SMTP-OAuth

Command
```powershell
New-ServicePrincipal `
  -AppId "<APPLICATION_CLIENT_ID>" `
  -ObjectId "<ENTERPRISE_APPLICATION_OBJECT_ID>" `
  -DisplayName "EXO-SP-SAP-SMTP-OAuth"
```

Example:
```powershell
New-ServicePrincipal `
  -AppId "aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee" `
  -ObjectId "11111111-2222-3333-4444-555555555555" `
  -DisplayName "EXO-SP-SAP-SMTP-OAuth"
```

Microsoft describes the registration with New-ServicePrincipal -AppId <application_id> -ObjectId <object_id> and explains that the Object ID from the Enterprise Application must be used.

Check
Get-ServicePrincipal -Identity "EXO-SP-SAP-SMTP-OAuth" | Format-List


If the name is not found:
```powershell
Get-ServicePrincipal | Where-Object {$_.DisplayName -like "*SAP*"} | Format-List
```
## Part 7: Grant the App Permissions on the Specific Sender Mailbox
Let us take as an example:

`sap-smtp@deine-domain.de`

Microsoft describes that after the service principal registration, the app must be granted permissions on specific mailboxes, for example with Add-MailboxPermission.

1. Get the Exchange Service Principal object
    ```powershell
    $ExoSp = Get-ServicePrincipal -Identity "EXO-SP-SAP-SMTP-OAuth"
    ```
    Check:
    ```powershell
    $ExoSp | Format-List
    ```
2. Grant FullAccess to the sender mailbox
    ```powershell
    Add-MailboxPermission `
      -Identity "sap-smtp@deine-domain.de" `
      -User $ExoSp.Identity `
      -AccessRights FullAccess
    ``` 
    Microsoft shows the command `Add-MailboxPermission -Identity "<mailbox>" -User <service_principal_id> -AccessRights FullAccess` for granting an app access to a mailbox.

3. Grant SendAs on the sender mailbox
    For sending via SMTP as this mailbox, I additionally recommend explicitly granting SendAs:
    ```powershell
    Add-RecipientPermission `
      -Identity "sap-smtp@deine-domain.de" `
      -Trustee $ExoSp.Identity `
      -AccessRights SendAs
     ```
    Microsoft explicitly points out that in the Client Credential Grant Flow with SendAs, the SendAs permission must be assigned for the sender.

    If a confirmation prompt appears, confirm with Y.

## Part 8: Check SMTP AUTH for the Mailbox

Even with OAuth, sending runs via SMTP AUTH. Microsoft describes SMTP AUTH as the protocol for client SMTP submission, typically on TCP port 587, and notes that SMTP AUTH supports modern authentication via OAuth.

Check tenant-wide setting
```powershell
Get-TransportConfig | Format-List SmtpClientAuthenticationDisabled
```

Interpretation:

False = SMTP AUTH is not blocked tenant-wide
True  = SMTP AUTH is disabled tenant-wide

If SMTP AUTH is disabled tenant-wide and you need it for this approach:
```powershell
Set-TransportConfig -SmtpClientAuthenticationDisabled $false
```

Microsoft describes that SMTP AUTH can be enabled or disabled tenant-wide via Set-TransportConfig -SmtpClientAuthenticationDisabled.

Check mailbox setting
```powershell
Get-CASMailbox -Identity "sap-smtp@deine-domain.de" |
  Format-List SmtpClientAuthenticationDisabled
```

Interpretation:

False = SMTP AUTH allowed for this mailbox
True  = SMTP AUTH disabled for this mailbox
Blank = no explicit mailbox setting, tenant setting applies

If you want to allow it explicitly for the mailbox:
```powershell
Set-CASMailbox `
  -Identity "sap-smtp@deine-domain.de" `
  -SmtpClientAuthenticationDisabled $false
```

Microsoft describes that there is an organization-wide SMTP AUTH setting and a mailbox setting, where the mailbox setting can override the tenant-wide setting.

## Part 9: Enter Values for SAP
Depending on the dialog, you will need roughly these values in SAP:

Authentication:
OAuth2ClientCredentials

SMTP Server:
smtp.office365.com

SMTP Port:
587

TLS:
STARTTLS / TLS enabled

Tenant ID:
`<Directory tenant ID>`

Client ID:
`<Application client ID>`

Client Secret:
`<Client secret value>`

Token URL:
`https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/token`

Scope:
`https://outlook.office365.com/.default`

User / Mailbox / Sender:
`sap-smtp@deine-domain.de`


For SMTP in the Client Credentials Flow, `https://outlook.office365.com/.default` must be used as the scope. Microsoft explicitly specifies this scope for SMTP.

If SAP additionally requires a "Resource" value instead of Scope, that is often:
`https://outlook.office365.com`

However, that depends on the SAP implementation.

## Part 10: Test and Typical Errors
Error: 535 5.7.3 Authentication unsuccessful

Possible causes:
- Wrong Enterprise Application Object ID used in New-ServicePrincipal.
- Admin consent missing.
- Wrong scope.
- Secret wrong, expired, or Secret ID entered instead of Secret Value.
- SAP is not sending true XOAUTH2.
- SMTP AUTH blocked on the tenant or mailbox.

Microsoft also shows `535 5.7.3 Authentication unsuccessful` as an example error for SMTP OAuth.

Error: "not permitted to send as this user"

Then SendAs is usually missing:
```powershell
Add-RecipientPermission `
  -Identity "sap-smtp@deine-domain.de" `
  -Trustee $ExoSp.Identity `
  -AccessRights SendAs
```

Microsoft explicitly points to Add-RecipientPermission for Client Credentials with SendAs.

Error right after setup despite correct permissions

Allow for some waiting time. In Exchange Online, permissions and service principal changes can take some time until all backends are aware of the change. After configuration, I would allow at least 15 to 60 minutes, and longer in stubborn cases.

Complete PowerShell blocks to copy
```powershell
Variante mit Platzhaltern
# Verbindung herstellen
Import-Module ExchangeOnlineManagement
Connect-ExchangeOnline -Organization "<TENANT_ID_OR_DOMAIN>"

# Service Principal in Exchange registrieren
New-ServicePrincipal `
  -AppId "<APPLICATION_CLIENT_ID>" `
  -ObjectId "<ENTERPRISE_APPLICATION_OBJECT_ID>" `
  -DisplayName "EXO-SP-SAP-SMTP-OAuth"

# Service Principal holen
$ExoSp = Get-ServicePrincipal -Identity "EXO-SP-SAP-SMTP-OAuth"

# Mailbox berechtigen
Add-MailboxPermission `
  -Identity "sap-smtp@deine-domain.de" `
  -User $ExoSp.Identity `
  -AccessRights FullAccess

# SendAs berechtigen
Add-RecipientPermission `
  -Identity "sap-smtp@deine-domain.de" `
  -Trustee $ExoSp.Identity `
  -AccessRights SendAs

# SMTP AUTH prüfen
Get-TransportConfig | Format-List SmtpClientAuthenticationDisabled

Get-CASMailbox -Identity "sap-smtp@deine-domain.de" |
  Format-List SmtpClientAuthenticationDisabled
```
  
If SMTP AUTH must be explicitly enabled for the mailbox
```powershell
Set-CASMailbox `
  -Identity "sap-smtp@deine-domain.de" `
  -SmtpClientAuthenticationDisabled $false
```
If SMTP AUTH is blocked tenant-wide and you intentionally want to allow it
```powershell
Set-TransportConfig -SmtpClientAuthenticationDisabled $false
```
**Important Security Decision**

I would only grant the app permissions to exactly one dedicated mailbox, for example:

`sap-smtp@deine-domain.de`


Not to personal user mailboxes. Then sending, auditing, permissions, and later rotation can be managed cleanly.

I also recommend:
- Document the Client Secret along with its expiration date.
- Use a certificate instead of a secret if possible.
- Only grant the app **SMTP.SendAsApp**, not IMAP or POP in addition.
- Review permissions regularly.
- Name the sender mailbox deliberately, for example `sap-noreply@domain.de` or `sap-system@domain.de`.
