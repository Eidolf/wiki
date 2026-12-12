---
title: Exchange 2016
description: 
published: true
date: 2026-07-25T12:17:51.065Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:32:54.175Z
---

# Installation

## Language Packs

First a quick note on how to uninstall, which is required when upgrading to a new CU.

1. Mount the Exchange installation media
2. Switch to the mounted media in the Exchange PowerShell
3. Start the uninstallation with the following command `.\setup.exe /removeumlanguagepack de-DE`

**Installation:**

1. Use the Exchange PowerShell to switch to the path of the Exchange installation media
2. Run the command
`Setup.com /AddUmLanguagePack:de-DE /s: H:\PfadzumUMPaket /IAcceptExchangeServerLicenseTerms`

## Server

1. Install DotNet 4.8
2. Install UCMA Runtime
3. Install vcredist\_x64 from 2012 and 2013
4. Install roles using an administrative PowerShell  
    `Install-WindowsFeature NET-WCF-HTTP-Activation45, RPC-over-HTTP-proxy, RSAT-Clustering, RSAT-Clustering-CmdInterface, RSAT-Clustering-Mgmt, RSAT-Clustering-PowerShell, Web-Mgmt-Console, WAS-Process-Model, Web-Asp-Net45, Web-Basic-Auth, Web-Client-Auth, Web-Digest-Auth, Web-Dir-Browsing, Web-Dyn-Compression, Web-Http-Errors, Web-Http-Logging, Web-Http-Redirect, Web-Http-Tracing, Web-ISAPI-Ext, Web-ISAPI-Filter, Web-Lgcy-Mgmt-Console, Web-Metabase, Web-Mgmt-Console, Web-Mgmt-Service, Web-Net-Ext45, Web-Request-Monitor, Web-Server, Web-Stat-Compression, Web-Static-Content, Web-Windows-Auth, Web-WMI, Windows-Identity-Foundation, RSAT-ADDS`
5. Temporarily stop the antivirus scanner for the installation process.
6. Start Exchange Setup.

# Installation Notes

## Exchange 2016 in a 2016 AD

If Exchange 2016 is to be installed in a 2016 AD, installation media of at least **EX 2016 CU3** is required.

### Source:

https://social.technet.microsoft.com/Forums/azure/de-DE/abeb1b39-6d2d-4faf-9c24-36d3d45f9dc2/installing-exchange-2016-on-server-2016-error-with-gui?forum=Exch2016SD

# Increasing Security

Personal opinion: Use with caution so far, since features such as S4B integration no longer work, e.g. voicemail history on the smartphone.

## Source:

https://www.frankysweb.de/exchange-2016-installation-absichern-hardening/

# Update

Exchange CU updates are actually a complete reinstallation of the Exchange Server and are best carried out in my environment with the following steps.

1. Uninstall the UM language pack, see > [Exchange-2016 Language Packs](#language-packs)
2. Mount the Exchange installation media on a DC. 
    1. Open PowerShell and run the following commands as Domain Admin / Organization Admin 
        1. `E:\Setup.exe /IAcceptExchangeServerLicenseTerms_DiagnosticDataON /PrepareSchema`
        2. `E:\Setup.exe /IAcceptExchangeServerLicenseTerms_DiagnosticDataON /PrepareAD /OrganizationName:"<Organization name>"`
        OrganizationName can be found via PowerShell on Exchange with the following command `Get-OrganizationConfig | select Name`
        3. `E:\Setup.exe /IAcceptExchangeServerLicenseTerms_DiagnosticDataON /PrepareAllDomains`
3. Install the CU on the Exchange Server
4. Install language pack 
    1. Open Exchange Management Shell (new command starting with CU21)
    2. `Setup.exe /IAcceptExchangeServerLicenseTerms_DiagnosticDataOFF /AddUmLanguagePack:de-DE /SourceDir:"c:\install"`

# Hybrid
[Exchange-2016-Hybrid-Configuration](/en/Wiki-Seiten/Microsoft/Server/Rollen/Exchange/exchange-2016-hybrid-konfiguration)
Information on Exchange hybrid scenarios in connection with O365

# Errors:

## Exchange 2016 4096 (0x1000) is an invalid culture identifier

### Source:

http://www.kraeg.de/2017/10/30/exchange-2016-4096-0x1000-is-an-invalid-culture-identifier/

## Exchange 2016 Event ID 1010 Fast Search not installed or Corrupted

### >Description:

Users do not get any results during an online search against Microsoft Exchange Server.  
The databases on which the mailbox resides have the **Index** status set to **Unknown**.  
In Event Viewer on the server, **Error ID 1010** appears under the **Application** Event Log.

### Solution:

1. Stop the following services: 
    - Microsoft Exchange Search
    - Microsoft Exchange Search Host Controller
    
> Open an administrative PowerShell   
>	`stop-service MSExchangeFastSearch`
> `stop-service HostControllerService`
    
2. Delete all four folders under the following path:
`C:\Program Files\Microsoft\Exchange Server\V15\Bin\Search\Ceres\HostController\Data\Nodes\Fsis`
3. In Windows PowerShell, switch to the following path:
`C:\Program Files\Microsoft\Exchange Server\V15\Bin\Search\Ceres\Installer`
4. Run the following command: 
`./installconfig.ps1 -action I -datafolder "c:\Program Files\Microsoft\Exchange Server\V15\Bin\Search\Ceres\HostController\Data"`
5. Start the following services again: 
    - Microsoft Exchange Search
    - Microsoft Exchange Search Host Controller
    
> Open an administrative PowerShell 
> `start-service MSExchangeFastSearch`
> `start-service HostControllerService`

### Source:
https://infosham.com/BLOG/exchange-server-2016-fast-search-errors

## The Exchange Uninstall Wizard hangs because of the Web Management Service
When trying to uninstall Exchange, the wizard stops relatively early with an error message stating that it cannot execute a PowerShell script that controls the Web Management Service.
In my case, the service could not be started because a certificate was missing.
I found a solution here > [iis](/en/Wiki-Seiten/Microsoft/Server/Rollen/IIS/iis) 
