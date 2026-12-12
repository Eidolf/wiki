---
title: EWS Retirement
description: Notes and preparations for the retirement of EWS in Exchange Online
published: true
date: 2026-09-14T16:48:06.153Z
tags: exchange, ews, api, graph
editor: markdown
dateCreated: 2026-09-14T16:47:17.470Z
---

# Quick Guide: EWSAllowedAppIDs for Exchange Online

## What is this about?

Microsoft is phasing out **Exchange Web Services (EWS)** in Exchange Online. Starting in **October 2026**, EWS will increasingly be disabled by default.

With **EWSAllowedAppIDs**, administrators can specify **which applications are still allowed to use EWS**.

## Most Important Change Starting October 2026

If EWS is still required, the following will **no longer** be sufficient:

```powershell
Set-OrganizationConfig -EWSEnabled $true
```

Without a configured **EWSAllowedAppIDs list**, EWS will be blocked despite `EWSEnabled=True`.

### Behavior Starting October 2026

| EWSEnabled | EWSAllowedAppIDs | Result |
|------------|------------------|-----------|
| True | Empty or Null | All EWS access blocked |
| True | Populated | Only approved apps allowed |
| False | Any | All EWS access blocked |

## Recommended Approach

### 1. Identify EWS Usage

- Identify which applications still use EWS.
- Only include applications that are actually required.
- If possible, migrate to Microsoft Graph.

### 2. Check Current Configuration

```powershell
Get-OrganizationConfig -RetrieveEwsOperationAccessPolicy | Format-List EwsAllowedAppIDs
```

### 3. Create EWS Allow List

Example with two allowed App IDs:

```powershell
Set-OrganizationConfig -EwsAllowedAppIDs "11111111-2222-3333-4444-555555555555,aaaaaaaa-bbbb-cccc-dddd-eeeeeeeeeeee"
```

### 4. Verify Configuration

```powershell
Get-OrganizationConfig -RetrieveEwsOperationAccessPolicy | Format-List EwsAllowedAppIDs
```

## Add an App ID to the List

```powershell
# Aktuelle Liste lesen
$current = (Get-OrganizationConfig -RetrieveEwsOperationAccessPolicy | Select-Object -ExpandProperty EwsAllowedAppIDs)

# Neue App-ID definieren
$newAppId = "99999999-8888-7777-6666-555555555555"

# Liste erweitern
$updated = @($current, $newAppId)

# Gesamte Liste zurückschreiben
Set-OrganizationConfig -EwsAllowedAppIDs ($updated -join ",")
```

## Remove an App ID from the List

```powershell
# Aktuelle Liste lesen
$current = (Get-OrganizationConfig -RetrieveEwsOperationAccessPolicy | Select-Object -ExpandProperty EwsAllowedAppIDs)

# Zu entfernende App-ID
$removeAppId = "99999999-8888-7777-6666-555555555555"

# Liste aufteilen
$appIds = $current -split ","

# App-ID entfernen
$updated = $appIds | Where-Object { $_ -ne $removeAppId }

# Gesamte Liste zurückschreiben
Set-OrganizationConfig -EwsAllowedAppIDs ($updated -join ",")
```

## Important Notes

- Changes to `EwsAllowedAppIDs` can take up to **24 hours** to take effect.
- `Set-OrganizationConfig -EwsAllowedAppIDs` always overwrites the **entire list**.
- Always read the existing list first before making changes.
- The previous **EWSAllowList** feature works with **User Agents**, not **App IDs**.
- For the EWS retirement, only **EWSAllowedAppIDs** is relevant.

## Admin Checklist

- [ ] Analyze EWS usage
- [ ] Record required App IDs
- [ ] Configure EWSAllowedAppIDs
- [ ] Test applications
- [ ] Plan migration to Microsoft Graph
- [ ] Validate in production before October 2026

## Minimal Configuration for EWS After October 2026

```powershell
Set-OrganizationConfig -EwsAllowedAppIDs "AppID1,AppID2,AppID3"
Set-OrganizationConfig -EWSEnabled $true
```

Afterwards, only the specified apps are still allowed to access Exchange Online via EWS.

## Source:
https://techcommunity.microsoft.com/blog/exchange/introducing-ewsallowedappids-preparing-for-the-final-phase-of-ews-retirement/4529471
