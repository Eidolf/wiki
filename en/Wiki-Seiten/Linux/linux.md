---
title: linux
description: 
published: true
date: 2026-08-13T10:51:49.867Z
tags: linux, cronjob, dns, bash, berechtigung, rights management, festplatte, disk, netzwerk, network
editor: markdown
dateCreated: 2024-01-03T09:53:02.649Z
---

# General

## Bash

### Restore Overwritten Bash

1.  Start the system while holding down the Shift key, or on a VM it is better to insert a Linux CD and start Recovery Mode.
2.  If the system was started with Shift, press **e** and append the following at the end of the line starting with **Linux**: `init=/bin/sh`, then press Ctrl+X to save/boot.
3.  In either case you should land in the dash shell.
4.  Next, change the default bash shell: `chsh username -s /bin/sh`
5.  Reboot
6.  Log in
7.  Reinstall normal bash: `sudo apt-get install --reinstall bash`
8.  Change the default shell back to normal bash: `sudo chsh username -s /bin/bash`

#### Source:

[https://askubuntu.com/questions/935528/how-do-i-recover-a-deleted-or-overwritten-bash](https://askubuntu.com/questions/935528/how-do-i-recover-a-deleted-or-overwritten-bash)

chsh username -s /bin/sh reboot your system, now you can login successfully and you'll have a dash shell, reinstall your bash:

sudo apt-get install --reinstall bash then change your default shell to bash:

sudo chsh username -s /bin/bash

**When you still have a running terminal:**  
As a bones, if you ever removed a program which has a running instance you can easily recover it from "procfs", in case of bash if you had a terminal running bash you could fix the bash by running:

sudo cp /proc/$$/exe /bin/bash

## Permissions

### Read UID and GID
`id username`

### Read Permissions

For a folder with the files in it  
`ls -al /Ordnerpfad`

### Group Permissions

#### Read Group Membership

Specify the user whose group membership you want to read  
`groups Benutzer`

#### Grant Permission to Group

`sudo useradd -G Gruppe Benutzer`

#### Remove Permission from Group

`sudo gpasswd --delete Benutzer Gruppe`

## Cronjob

There are many examples, but as a reminder for OSTicket a cron job is set up as follows.  
The example should run the PHP script `cron.php` every 5 minutes as the user `nobody`.

```
user@server:~$ nano /etc/cron.d/osticket 

*/5 * * * * nobody php /var/www/pfadosticket/api/cron.php
```

```
# ┌───────────── minute (0 - 59)
# │ ┌───────────── hour (0 - 23)
# │ │ ┌───────────── day of the month (1 - 31)
# │ │ │ ┌───────────── month (1 - 12)
# │ │ │ │ ┌───────────── day of the week (0 - 6) (Sunday to Saturday;
# │ │ │ │ │                                   7 is also Sunday on some systems)
# │ │ │ │ │
# │ │ │ │ │
# * * * * * command to execute
```

### Source:

[https://en.wikipedia.org/wiki/Cron](https://en.wikipedia.org/wiki/Cron)

## Disk Size

The **df** command is used  
e.g. `df` or `df /dev/sda1`  
To display the disk in gigabytes, use the following command  
`df -BG`  
Another useful switch is **\-h**, which automatically formats the overview and size.  
`df -h`

## Folder Size

The **du** command is used  
For example, to find out the total size of a folder  
`du -sh /var/lib/Ordner`

### Source:

[http://www.kavoir.com/2009/09/linux-check-how-much-disk-storage-each-directory-takes-up-disk-usage-command-du.html](http://www.kavoir.com/2009/09/linux-check-how-much-disk-storage-each-directory-takes-up-disk-usage-command-du.html)

## Expand Disk

Unfortunately, I have always created my disks with LVM, and whenever I needed a larger disk I previously always rebuilt the entire machine from scratch.  
If you are not a Linux pro and are still used to the simple expansion of a virtual disk in Windows, all the different instructions and commands can make you want to blow up the internet.  
My approach, which at least worked for me with Ubuntu 18.04 and was relatively simple, is as follows.  
A pre-check of the hard disk structure can be performed with the following command: `sudo lsblk`  
For a little more detail, you can run the following command: `sudo lsblk -o NAME,HCTL,SIZE,MOUNTPOINT`  
If this command shows that the disk above the LVM has already been expanded, you can skip all steps up to step 7.

1.  Expand the virtual disk in Hyper-V.
2.  Load the gparted ISO and use it as the boot disk in the VM.
3.  In the gparted menu selection, choose the option with LVM.
4.  Confirm the default settings such as language and XWindow.
5.  In the graphical menu, expand the root disk by the desired amount.
6.  After the successful change, boot back into Ubuntu normally.
7.  However, a quick check with **df -h** still shows the old size, so I ran the following commands—I do not know whether both were required at the same time, but they produced a positive result.
    
    `sudo lvextend -L +40G /dev/mapper/XXXX--vg-root` (This expands the disk by 40 gigabytes)
    
    `sudo lvextend -L 40G /dev/mapper/XXXX--vg-root` (This sets the disk to the new size of 40 gigabytes)
    
    `sudo resize2fs /dev/mapper/XXXX--vg-root`
    
8.  Verified positively with **df -h** that the disk was expanded.

Source for step 7:  
[https://unix.stackexchange.com/questions/664486/lvm-root-partition-only-uses-half-the-volume-size](https://unix.stackexchange.com/questions/664486/lvm-root-partition-only-uses-half-the-volume-size)

## Add Disk
As an example of adding a new hard disk, I had the following scenario:  
**Set up an Azure Data Disk under Debian (Docker server)**  
Some steps must be adapted for another scenario, but as a rough overview the guide should work.

### 1. Check the new disk (before formatting)

#### Show visible, mounted file systems
`df -h`
- Shows only formatted and mounted partitions.  
- The new Azure disk does not appear here yet.

#### Show all block devices
`lsblk -o NAME,HCTL,SIZE,FSTYPE,MOUNTPOINT`
- The new disk appears e.g. as `sdb`  
- LUN number identifiable via HCTL (last digit = LUN)

#### Check Azure-specific path
`ls -l /dev/disk/azure/scsi1/`
- `lun0 → ../../sdb` confirms that the disk is properly attached.

### 2. Create partition (MBR, one partition)
`sudo fdisk /dev/sdb`

#### In `fdisk`:
```
n     → new partition
p     → primary
1     → Partition 1
Enter → start sector
Enter → end sector (entire disk)
w     → save
```
Result: `/dev/sdb1`

### 3. Create file system (ext4)
`sudo mkfs.ext4 /dev/sdb1`

#### Verify:
`lsblk -f`
- shows the UUID of the new partition.

### 4. Create mount point
`sudo mkdir -p /mnt/docker-data`

### 5. Mount partition
`sudo mount /dev/sdb1 /mnt/docker-data`

#### Verify:
`df -h`

### 6. Persistent mounting via `/etc/fstab`
Enter the UUID from `lsblk -f`:
`UUID=<DEINE-UUID>  /mnt/docker-data  ext4  defaults,nofail  1 2`

#### Test:
`sudo mount -a`

### 📘 Quick Info: UUID vs. PARTUUID

#### UUID
- Identifies the file system  
- Created during formatting  
- Ideal for data disks  
- Recommendation for Azure data disks  

#### PARTUUID
- Identifies the partition  
- Used by the installer for system partitions  
- Stable even without a file system  

#### Recommendation
- System partitions → PARTUUID  
- Data partitions → UUID  


## Extract Archives

### TAR

Into a specific folder:  
`tar xf Datei.tar.gz -C /Zielpfad/Zielordner`

### GZIP

Into a specific folder:  
`gunzip -c Datei.gz > /Zielpfad/Zielordner/Zieldatei.endung`

### ZIP

Requires the `unzip` program  
`sudo apt install unzip`  
Then proceed as follows to extract it into a specific folder:  
`unzip filename.zip -d /pfad/zum/ordner`

#### Source:

[https://askubuntu.com/questions/45349/how-to-extract-files-to-another-directory-using-tar-command](https://askubuntu.com/questions/45349/how-to-extract-files-to-another-directory-using-tar-command)  
[https://superuser.com/questions/139419/how-do-i-gunzip-to-a-different-destination-directory](https://superuser.com/questions/139419/how-do-i-gunzip-to-a-different-destination-directory)

## Network

### Show IP settings

`ifconfig`

### Read gateway

`ip route show`

### DNS Server

#### Read DNS server

`resolvectl status` New
~~`systemd-resolve --status`~~ Old

#### Ping to internal addresses fails

Ping to internal hostnames fails, and it also does not work with the FQDN. Ping to the IP address works, however, as does name resolution with `nslookup`.  
If the configuration under > `/etc/nsswitch.conf`  
contains the following > `hosts: files mdns4_minimal [NOTFOUND=return] dns mdns4`  
Then you can try changing the line to the following and running the test again > `hosts: files dns`  
If ping works again because of this, you can remove **mdns** completely with the following command > `apt-get remove libnss-mdns`

### DHCP Renew

`sudo dhclient -r`  
`sudo dhclient`

#### Source:

[https://www.cyberciti.biz/faq/howto-linux-renew-dhcp-client-ip-address/](https://www.cyberciti.biz/faq/howto-linux-renew-dhcp-client-ip-address/)

### netplan

In the latest distributions, netplan is used; below is a working example configuration for a Windows domain.  
The configuration file is located under `/etc/netplan/*.yaml`

```
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0:
      dhcp4: no
      addresses: [192.168.1.99/24]
      routes:
      	- to: default
        	via: 192.168.1.254
      nameservers:
        search: [domäne.local]
        addresses: [192.168.1.1,192.168.1.11]
```

Run the following commands:  
`netplan try`  
`netplan apply`

#### netplan Microsoft DHCP

If netplan is not modified, Ubuntu attempts to obtain a DHCP lease using a unique ID.  
Therefore, the following value must be entered in **netplan**: `dhcp-identifier: mac`  
With this value, Ubuntu passes the MAC address to the DHCP server again and reservations using the MAC address work.  
Example file:

```
network:
	version: 2
  ethernets:
    eth0:
      addresses: []
      dhcp4: true
      dhcp-identifier: mac
      optional: true
```

## swap

Swap is for Linux what the pagefile is for Windows: virtual buffer memory on the hard disk that is used to offload data when RAM is running low.  
The following commands are used to inspect and clear this buffer.

1.  `free -m` Check RAM and swap
2.  `swapoff -a` Swap is disabled and everything in it is moved into RAM (there should be enough available)
3.  `swapon -a` Re-enable swap

### Source:

[https://www.redhat.com/sysadmin/clear-swap-linux](https://www.redhat.com/sysadmin/clear-swap-linux)

## sudo

### sudo su without password prompt

Configure a specific user so they are not prompted for a password again; necessary or advantageous for WinSCP.

1.  Create a file under `/etc/sudoers.d`
    
    `nano /etc/sudoers.d/Datei`
    
2.  Enter the following line and then save > replace `Benutzer` with the user you actually use.
    
    `Benutzer ALL=(ALL) NOPASSWD:ALL`
    

#### Source:

[https://winscp.net/eng/docs/faq\_su](https://winscp.net/eng/docs/faq_su)

## Task Manager

### top (Standard)

Standard process manager  
Read memory usage

### htop (Extended)

Must be installed separately; has a slightly better graphical presentation.

## Manage Web Server

[linux-webserver-verwalten](/en/Wiki-Seiten/Serverapplikationen/Webserver/linux-webserver-verwalten)

## Show Version

### Directly without additional software

`cat /etc/issue`

### With additional software inxi

`inxi -Sz`

# Ubuntu

## Services

### Disable

```
systemctl stop [servicename]
systemctl disable [servicename]
rm /etc/systemd/system/[servicename]
rm /etc/systemd/system/[servicename] symlinks that might be related
systemctl daemon-reload
systemctl reset-failed
```

#### Source:

[https://superuser.com/questions/513159/how-to-remove-systemd-services](https://superuser.com/questions/513159/how-to-remove-systemd-services)

## Installing Hyper-V Integration Services

Instructions for Ubuntu 16.04

```
apt-get update
apt-get install linux-virtual-lts-xenial
```

```
apt-get install linux-tools-virtual-lts-xenial linux-cloud-tools-virtual-lts-xenial
```

### Source:

[https://docs.microsoft.com/en-us/windows-server/virtualization/hyper-v/supported-ubuntu-virtual-machines-on-hyper-v](https://docs.microsoft.com/en-us/windows-server/virtualization/hyper-v/supported-ubuntu-virtual-machines-on-hyper-v)

## Managing Java

The link explains the Java installation in detail.

### Source:

[https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-on-ubuntu-18-04](https://www.digitalocean.com/community/tutorials/how-to-install-java-with-apt-on-ubuntu-18-04)

## Mount Windows Share

1.  `sudo apt-get install cifs-utils`
2.  `sudo mkdir /media/windowsshare`
3.  `sudo nano /etc/fstab`
4.  Insert line **//Dateiserver/cifs-sharename /media/windowsshare cifs username=msusername,password=mspassword,domain=msdomain,iocharset=utf8,sec=ntlm 0 0**
    
    If specific users need permissions, the line looks as follows:
    
    **//Dateiserver/cifs-sharename /media/windowsshare cifs username=msusername,password=mspassword,domain=msdomain,uid=1000,gid=1000,file\_mode=0755,dir\_mode=0770,iocharset=utf8,sec=ntlm 0 0**
    
    -   The line just inserted is fundamentally insecure; a secure method can be found in the source.
5.  Save
6.  sudo mount -a

### Source:

[https://wiki.ubuntu.com/MountWindowsSharesPermanently](https://wiki.ubuntu.com/MountWindowsSharesPermanently)  
[https://wiki.ubuntuusers.de/Samba\_Client\_cifs/](https://wiki.ubuntuusers.de/Samba_Client_cifs/)

## Upgrade

Basically it is the following command  
`sudo do-release-upgrade`  
However, problems can occur afterwards with a web server version if you do not pay attention to everything. The source contains a relatively good description which differed somewhat during the upgrade process, but gives good hints.

For a server upgrade that should not be switched to a graphical interface, the following command is intended  
`sudo do-release-upgrade --mode=server --allow-third-party --quiet`

### Source:

[https://helgeklein.com/blog/2018/12/upgrading-ubuntu-16-04-to-18-04-php-7-0-to-7-2-for-wordpress/](https://helgeklein.com/blog/2018/12/upgrading-ubuntu-16-04-to-18-04-php-7-0-to-7-2-for-wordpress/)

# Firewall Management with **ufw** under Linux

## Overview

**ufw** (*Uncomplicated Firewall*) is an easy-to-use frontend for **iptables** or **nftables** and is frequently used on Ubuntu- and Debian-based systems. The goal is an easily understandable and secure firewall configuration.

---

## Installing ufw

On Debian/Ubuntu and derivatives:

```
sudo apt update
sudo apt install ufw
```

Check whether ufw is installed:

`ufw --version`

## Basic Commands

### Show Status

`sudo ufw status`

Verbose status:

`sudo ufw status verbose`

## Enabling and Disabling the Firewall

### Enable
> **Note:** Make sure SSH is allowed before enabling ufw if you are working remotely.
{.is-warning}

`sudo ufw enable`

### Disable

`sudo ufw disable`

## Setting Default Rules

### Block incoming connections, allow outgoing

```
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

## Allowing Services and Ports

### Allow SSH (recommended before enabling)

`sudo ufw allow ssh`

Or explicitly port 22:

`sudo ufw allow 22`

### Allow HTTP and HTTPS

```
sudo ufw allow 80
sudo ufw allow 443
```

Or by service name:

```
sudo ufw allow http
sudo ufw allow https
```

### Allow a specific port and protocol

```
sudo ufw allow 8080/tcp
sudo ufw allow 53/udp
```

## Restricting Rules

### Allow access only from a specific IP

`sudo ufw allow from 192.168.1.100`

### Restrict access from IP to a specific port

`sudo ufw allow from 192.168.1.100 to any port 22`

## Denying Rules (deny / reject)

### Block a port

`sudo ufw deny 25`

### Actively reject a connection (reject)

`sudo ufw reject 25`

## **Rate Limiting with `ufw limit` (Protection Against Brute-Force Attacks)**

### What does `ufw limit` do?

The **`limit`** action generally allows connections, but limits the number of new connection attempts per IP address within a specific time window.  
This is particularly effective against:

- Brute-force attacks (e.g. against SSH)
- Port scanning
- Excessive connection attempts by individual clients

Internally, ufw uses the iptables **recent** module for this.

### Syntax of `ufw limit`

`sudo ufw limit <port>/<protokoll>`

Or with a service name:

`sudo ufw limit ssh`

### Example: Protect SSH with a rate limit

`sudo ufw limit ssh`

Meaning:
- SSH is allowed
- More than **6 new connections within 30 seconds** from the same IP are temporarily blocked

### Example: Rate limit for a web service

`sudo ufw limit 443/tcp`

Suitable for:
- Admin interfaces
- APIs
- Login endpoints

### Combine rate limit with source IP

`sudo ufw limit from 192.168.1.0/24 to any port 22`

### Difference: `allow` vs. `limit`

| Action | Behavior |
|------|-----------|
| `allow` | Allows an unlimited number of connections |
| `limit` | Allows connections, blocks on too many attempts |
| `deny` | Blocks silently |
| `reject` | Blocks with a response |

### Typical Use Cases for `limit`

- SSH access on servers
- VPN endpoints
- Mail servers (submission port 587)
- Admin web interfaces

### Display rules with `limit`

`sudo ufw status verbose`

Example output:

```
22/tcp                     LIMIT       Anywhere
```

### Remove a `limit` rule

`sudo ufw delete limit ssh`

Or by number:

```
sudo ufw status numbered
sudo ufw delete 3
```

## Logging

### Enable logging

`sudo ufw logging on`

### Set log level

```
sudo ufw logging low
sudo ufw logging medium
sudo ufw logging high
```

Log file (depending on the system):

```
/var/log/ufw.log
```

## IPv6 Support

IPv6 is supported by default. Configuration in:

```
/etc/default/ufw
```

Important option:

```text
IPV6=yes
```

Reload after changes:

`sudo ufw reload`

## Reloading and Resetting the Firewall

### Reload rules

`sudo ufw reload`

### Reset ufw completely

`sudo ufw reset`

> **Warning:** All rules will be deleted and ufw disabled.
{.is-warning}

## Recommended Minimal Configuration with Rate Limit (Server)

```
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw limit ssh
sudo ufw enable
```

## Help and Documentation

`man ufw`

Quick reference:

`ufw --help`

## Summary

- `ufw limit` effectively protects against brute-force and flooding attacks  
- Ideal for SSH and security-critical services  
- Simple replacement for complex iptables rules  
- Very well combin