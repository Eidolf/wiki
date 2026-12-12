---
title: Sensitivity Labels
description: This page covers protecting data using sensitivity labels that are permanently attached to documents.
published: true
date: 2025-08-22T15:17:11.675Z
tags: microsoft, label, pureview, information protection, audit, daten sicherheit, datenschutz
editor: markdown
dateCreated: 2025-08-19T15:59:39.820Z
---

# 📘 Setup: Sensitivity Labels in Microsoft Purview for Groups & Sites

With **Microsoft Purview Sensitivity Labels**, you can protect not only files and emails, but also **Microsoft Teams**, **Microsoft 365 Groups**, **SharePoint sites**, and **Loop workspaces**. These labels help enforce data protection, access control, and compliance policies.

---

## ✅ Prerequisites

- Microsoft 365 E3/E5 or corresponding add-ons
- Administrator rights in **Microsoft Entra ID** (formerly Azure AD)
- PowerShell modules:
  - `AzureADPreview`
  - `ExchangeOnlineManagement`

---

## 🔹 1. Enable Support for Groups & Sites

By default, the **Groups & Sites** option in Sensitivity Labels is disabled. Enable it as follows:

### **Steps in PowerShell**

```powershell
# 1. AzureADPreview-Modul installieren und importieren
Install-Module AzureADPreview
Import-Module AzureADPreview
Connect-AzureAD

# 2. Prüfen, ob Gruppeneinstellungen vorhanden sind
$grpUnifiedSetting = (Get-AzureADDirectorySetting | where -Property DisplayName -Value "Group.Unified" -EQ)
$Setting = $grpUnifiedSetting
$grpUnifiedSetting.Values

# 3. Falls keine Einstellungen vorhanden, Template laden und neue Settings erstellen
$TemplateId = (Get-AzureADDirectorySettingTemplate | where { $_.DisplayName -eq "Group.Unified" }).Id
$Template = Get-AzureADDirectorySettingTemplate | where -Property Id -Value $TemplateId -EQ
$Setting = $Template.CreateDirectorySetting()

# 4. Sensitivity Labels aktivieren
$Setting["EnableMIPLabels"] = "True"

# 5. Änderungen speichern
New-AzureADDirectorySetting -DirectorySetting $Setting  # für neue Settings
# oder
Set-AzureADDirectorySetting -Id $grpUnifiedSetting.Id -DirectorySetting $Setting  # für bestehende Settings
```

## 🔹 2. Synchronize Labels with Entra ID

For sensitivity labels to work properly for groups and sites, they must be synchronized with **Microsoft Entra ID** (formerly Azure AD). This ensures that the labels are available across the entire environment and can be applied correctly.

### Steps:

1. **Make sure** that support for Groups & Sites is enabled (see step 1).
2. **Check synchronization**:
   - Open the [Microsoft Purview Compliance Portal](https://purview.microsoft.com/home)
   - Navigate to **Information Protection → Labels**
   - Check whether the created labels are visible under the scope **Groups & Sites**
3. **PowerShell validation (optional)**:
   - Using the `ExchangeOnlineManagement` module, you can check whether labels were deployed correctly.
   Then connect to Security & Compliance PowerShell (note permissions):
     ```powershell
     Install-Module ExchangeOnlineManagement
     Import-Module ExchangeOnlineManagement
     Connect-IPPSSession
     Get-Label | Where-Object {$_.ContentType -eq "Site, UnifiedGroup"}
     ```
4. **Wait up to 24 hours if necessary** until new labels are fully available in Microsoft Teams, SharePoint, and Outlook.

> 💡 **Note**: Synchronization happens automatically, but may be delayed depending on the environment. If issues occur, a manual refresh or restarting the corresponding services is recommended.


## 🔹 3. Create Sensitivity Label (Scope: Groups & Sites)

### Steps:

1. Go to the [Microsoft Purview Compliance Portal](https://purview.microsoft.com/home)
2. Navigate to **Information Protection → Labels → Create a label**
3. Select **Scope: Groups & Sites**
4. Configure the protection settings:

#### 🔐 Privacy:
- **Public** → Anyone in the organization can join
- **Private** → Only approved members

#### 🌐 External user access:
- **Allow** or **block** guests

#### 📤 External sharing:
- Only people in your organization  
- Existing guests  
- New and existing guests  
- Anyone *(use carefully!)*

#### 🔒 Conditional Access:
- Block or restrict access from **unmanaged devices**

#### 🔑 Authentication context:
- For **stricter access controls**

---

## 🔹 4. Applying the Labels

- **New teams or groups**: Label is selected during creation
- **Existing groups/sites**: Label can be applied retroactively via the Compliance Center or PowerShell
- **Loop workspaces**: Automatically covered by group policies

---

> ## 🔍 Important Notes
>  1. **Container labels** are **not** inherited by files or emails. 
>  	→ Additionally enable **Sensitivity labels for Office files** in SharePoint & OneDrive
>  2. Changes to labels can **override privacy settings**.
>  3. **Shared channels in Teams** automatically inherit the label of the parent team.
{.is-warning}
