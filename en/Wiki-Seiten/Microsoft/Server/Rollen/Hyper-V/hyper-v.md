---
title: Hyper-V
description: 
published: true
date: 2026-08-10T21:16:40.798Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:33:45.176Z
---

# General

## ISO Mount
[Hyper-V ISO Mount from Network Share](/en/Wiki-Seiten/Microsoft/Server/Rollen/Hyper-V/hyperv-iso-mount-von-netzwerkfreigabe)

## Force Stop a VM
The VM is in a state where, for example, during shutdown it does not shut down, and therefore stopping it afterward is not possible either.
Even the following PowerShell command does not work.
`Stop-VM -Computername "VMName" -Force -TurnOff`

In that case, you can definitively terminate the machine with the following script, or rather three commands.
```
$VmGUID = (Get-VM 'VMName').id
$VMWMProc = (Get-WMIObject Win32_Process | ? {$_.Name -match 'VMWP' -and $_.CommandLine -match $VmGUID})
Stop-Process ($VMWMProc.ProcessId) -Force
```

# Network

## Cluster Network
[Hyper-V Cluster Network Configuration](/en/Wiki-Seiten/Microsoft/Server/Rollen/Hyper-V/hyper-v-cluster-netzwerkkonfiguration)

# VLAN

The most important note about Hyper-V in connection with VLANs is that the switch port must be configured as a trunk.  
See [DELL Switch VLAN](/en/Wiki-Seiten/Netzwerk/Hardware/DELL/dell-switch#vlan)
  
**Example:**  
Windows Server Name = ***WinSRV01***  
Hyper-V virtual switch = ***Hyper-V-Netzwerk***  
The virtual switch is '***not bound to the host'*** and is bundled on the switch as ***LAG1***  
First network card uses the ***Default VLAN***  
VLAN ID on network card 2 = ***5***  
All other servers use the default VLAN on the same virtual switch.  
LAG1 = ***Trunk and tagged with VLAN 5***  
Switch port 2 = ***Untagged VLAN 5***  
All other switch ports = ***Default VLAN***

> WinSRV01 > Server network card 2 > Hyper-V-Netzwerk VS > VLAN-ID 5 > LAG1 (Trunk / Tagged VLAN 5> SW-Port 2 Untagged VLAN 5 > Traffic
{.is-info}

> WinSRV01 > Server network card 1 > Hyper-V-Netzwerk VS > VLAN-ID Default > LAG1 (Trunk / Tagged VLAN 5)> All switch ports except SW-Port 2 > Traffic
{.is-info}


## Source:

http://www.aidanfinn.com/?p=10164

# Nested Virtualization
Virtualization services are used for things like Docker inside a virtual machine.
By default, Hyper-V does not pass this feature through to its virtual machines.
A flag must be set for the respective machine.
> The CPU must meet the requirements for this.
{.is-warning}

`Set-VMProcessor -VMName <VMName> -ExposeVirtualizationExtensions $true`

## Source:
https://learn.microsoft.com/en-us/windows-server/virtualization/hyper-v/enable-nested-virtualization


# DDA (Discrete Device Assignment)

## Add

1. `$vm = "VMName"`
2. `Set-VM $vm -GuestControlledCacheTypes $true`
3. `$location = 'PCIROOT(0)#PCI(0302)#PCI(0000)#PCI(0100)#PCI(0000)'`
(varies depending on graphics card and computer; a script can be used.
Here is the link to the script: [SurveyDDA.ps1](https://github.com/MicrosoftDocs/Virtualization-Documentation/blob/live/hyperv-tools/DiscreteDeviceAssignment/SurveyDDA.ps1)
4. `Set-VM $VM -LowMemoryMappedIoSpace 512MB` (Optional per graphics card, also visible via the script)
5. `Set-VM $VM -HighMemoryMappedIoSpace 1GB` (Should of course be higher than in the previous step)
6. `Set-VM -Name $vm -AutomaticStopAction TurnOff`
7. `Add-VMAssignableDevice -LocationPath $Location -VMName $vm` (Graphics card has been bound to the VM)

## Remove

1. `$vm = "VMName"`
2. `$location = 'PCIROOT(0)#PCI(0302)#PCI(0000)#PCI(0100)#PCI(0000)'`
3. `Remove-VMAssignableDevice -LocationPath $location -VMName $vm`
4. `Mount-VMHostAssignableDevice -LocationPath $location`

## Source:

https://learn.microsoft.com/de-de/windows-server/virtualization/hyper-v/deploy/deploying-graphics-devices-using-dda
https://www.cyberciti.biz/faq/ubuntu-linux-install-nvidia-driver-latest-proprietary-driver/
(Not directly related to DDA on Hyper-V)


# Errors

## Services
[Hyper-V Hypervisor service no longer runs after changing the boot configuration](/en/Wiki-Seiten/Microsoft/Server/Rollen/Hyper-V/hyperv-hypervisor-dienst-wird-nach-anderung-der-bootkonfiguration-nicht-mehr-ausgefuhrt)

## Virtual Disk

### VHDX File Corrupted

After a power outage, a virtual server could no longer start. Troubleshooting revealed that my second virtual data disk allegedly had corrupt sectors, preventing the machine from starting. As a bonus problem, this disk was also encrypted with BitLocker. I could not attach the VHDX file to any other system either, as it aborted with an error message. An internet search only recommended using third-party tools, none of which could properly scan the disk—and furthermore, this would not have helped anyway since the data was encrypted.  
Since I hate giving up, I found a solution that at least worked for me.

1. Duplicate the virtual disk if possible as a safeguard
2. Download VHDXTool from the following page [https://www.systola.com/support/KB100005/#.V48-RTUTA6M](https://www.systola.com/support/KB100005/#.V48-RTUTA6M)
3. It is best to place vhdxtool.exe next to the corrupt VHDX file to make executing the following command easier.
4. Open an elevated CMD and change to the path of both files
5. Extend the virtual disk with the following command
`vhdxtool.exe extend -f data.vhdx -s 3TB`
Unfortunately, I had to extend it from the original 2.1 TB to 3 TB, since all attempts to specify decimal values failed. With MB values, it complained several times that I had to make the disk larger than before, and later that it had to be a multiple of X. To my relief, I had enough space.
6. After that, I was able to mount the VHDX, decrypt BitLocker with the password, and copy the files.

I assume that the defective header was rewritten by extending it with the tool, giving the non-defective data a proper mapping again.