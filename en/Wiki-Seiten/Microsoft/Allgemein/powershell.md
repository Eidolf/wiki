---
title: PowerShell
description: 
published: true
date: 2026-04-29T10:22:06.041Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:29:12.851Z
---

# Sign a Script

A prerequisite for signing a script is a valid code signing certificate in the user certificate store.

## Check if a Code Signing Certificate Is Present

`Get-ChildItem cert:\CurrentUser\My -CodeSigningCert`

## Sign the Script

The following signing procedure is preferred in an environment with a Root CA. **Note:** This is not a standalone `.ps1` script; the commands are entered one after another.

```
$Filepath = read-host
> "Pfad zu Skript angeben" (ohne Anführungszeichen)
$Cert = (Get-ChildItem Cert:\CurrentUser\my -CodeSigningCert)[0]
Set-AuthenticodeSignature -FilePath "$Filepath" -Certificate $Cert -IncludeChain "All" -TimeStampServer "http://timestamp.fabrikam.com/scripts/timstamper.dll"
```

## Source:

https://msdn.microsoft.com/powershell/reference/5.1/microsoft.powershell.security/Set-AuthenticodeSignature
http://www.hanselman.com/blog/SigningPowerShellScripts.aspx

# Rename Files

## Rename the Middle Part

If you want to change `( -0 )` to `( 01x )` in an example filename **( Test-01.test )**, run the following command.  
Note:  
In the following command, **"dir"** is used to list all files in a folder. If you want to narrow down the selection, you can use e.g. `"dir *.jpg"`, or another command such as `"get-childitem"`.

`dir | foreach { move-item -literal $_ $_.name.replace("st-0","st01x")}`

# Move Files

## Recursively Move Files from Path X to Path Y

Below is a small script that recursively searches for files in a specified path and then moves them to another path. Before moving, the names of the found files are displayed again for confirmation.  
Simply save as **".ps1"**.

```
$VonPfad = Read-Host "Bitte Pfad angeben von wo aus Rekursiv Dateien gesucht werden sollen"
$NachPfad = Read-Host "Bitte Pfad angeben wohin die gesuchten Dateien verschoben werden sollen"
$DateiName = Read-Host "Bitte Dateinamen angeben der zutrifft z.B. (DateiXY_*_TXT.docx)"
cd $VonPfad
$DateiAnzeige = Get-ChildItem -Recurse -File $DateiName
Write-Host $DateiAnzeige.Name
Write-Host "Sollen folgende Dateien verschoben werden dann bitte Enter drücken"
Pause
Move-Item -Path $DateiAnzeige -Destination $NachPfad
```

# Forcefully Terminate a Process on a Remote Computer

1. Open PowerShell
2. Find the service ID using the following command, e.g., for the Hyper-V Virtual Machine Management service: 
    - `Get-Process -ComputerName Remotename -name vmms`
3. Forcefully terminate the process using the ID found previously: 
    - `Invoke-Command -ComputerName w2012-clu-n1 -ScriptBlock {Stop-Process -ID 3096}`

# PowerShell Web Access

This lets you open a PowerShell console in a browser and connect to various servers from there.

## Source:

http://blog.pluralsight.com/configure-powershell-web-access
http://technet.microsoft.com/en-us/library/hh831611.aspx

# Installing v6

```
iex "& { $(irm https://aka.ms/install-powershell.ps1) } -UseMSI"
Install-PackageProvider Nuget –Force
Install-Module –Name PowerShellGet –Force
Exit
```

## Source:
https://www.thomasmaurer.ch/2019/03/how-to-install-and-update-powershell-6/
https://www.thomasmaurer.ch/2019/02/update-powershellget-and-packagemanagement/

# Sending Mail
The PowerShell module is deprecated, but sufficient for running internal tests against a mail server.
## Send Unencrypted Over Port 25
```
Send-MailMessage `
  -From "test@domain.local" `
  -To "user1@domain.local","user2@domain.local","user3@domain.local" `
  -Subject "SMTP Test" `
  -Body "Testmail via PowerShell" `
  -SmtpServer "exchange-server.domain.local"
```