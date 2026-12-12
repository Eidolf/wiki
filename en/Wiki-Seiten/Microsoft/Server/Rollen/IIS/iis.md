---
title: IIS
description: The Microsoft web server
published: true
date: 2026-07-25T12:12:20.833Z
tags: 
editor: markdown
dateCreated: 2023-12-31T11:55:31.466Z
---

# Set Up Remote Access

1. Prerequisite: the web server is already set up
2. `Install-WindowsFeature Web-Mgmt-Service`
3. `Set-ItemProperty -Path HKLM:\SOFTWARE\Microsoft\WebManagement\Server -Name EnableRemoteManagement -Value 1`
4. Restart the Web Management Service
    1. Net Stop WMSVC
    2. Net Start WMSVC
5. Create a firewall exception if necessary

## Source:

http://www.sherweb.com/blog/manage-and-install-iis8-on-windows-2012-server-core/

# Errors
## Web Management Service Cannot Be Started
The following entries may appear in Event Viewer:
In the System log:
> The Web Management Service service terminated with the following service-specific error: 
> Unknown error
> Source: Service Control Manager
> ID: 7024
{.is-danger}

And in the Application log:
> The description for Event ID 1007 from source Microsoft-Windows-IIS-IISManager cannot be found. Either the component that raises this event is not installed on your local computer or the installation is corrupted. You can install or repair the component on the local computer.
> 
> If the event originated on another computer, the display information had to be saved with the event.
> 
> The following information was included with the event: 
> 
> IISWMSVC_STARTUP_UNABLE_TO_READ_CERTIFICATE
> 
> The certificate with thumbprint "" could not be read. Make sure that the SSL certificate exists and is properly configured on the Management Service page.
> 
> Source: IIS-IISManager
> ID: 1007
{.is-danger}

### Description
The certificate has very likely expired or been deleted and needs to be reconfigured.
### Resolution
The easiest way is to open the IIS Console and open the Management Service configuration on the top-level server node.
![iis-verwaltungdienst-001.png](/media/iis-verwaltungdienst-001.png)
And in the menu, select a certificate under the **SSL certificate** entry.
