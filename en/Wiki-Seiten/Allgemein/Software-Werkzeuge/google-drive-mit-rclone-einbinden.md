---
title: Mount Google Drive with rclone
description: 
published: true
date: 2024-01-01T17:19:53.404Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:27:53.746Z
---

# Mount Google Drive with rclone

# <span class="mw-headline" id="bkmrk-inhalt%3A-1">Contents:</span>

A Google Drive should be made available to all applications on the network. With the native Google applications it is unfortunately not possible, for example, to create a network share or use it as storage for backup applications.

# Prerequisites

1. rclone <dl><dd>Required to access the cloud services</dd><dd>[https://rclone.org/downloads/](https://rclone.org/downloads/)</dd></dl>
2. winfsp <dl><dd>Only required on Windows to easily mount the folder as a drive</dd><dd>[http://www.secfs.net/winfsp/download/](http://www.secfs.net/winfsp/download/)</dd></dl>
3. nssm <dl><dd>Required to make the mounted drive available as a system service to all accounts on the server.</dd><dd>[https://nssm.cc/download](https://nssm.cc/download)</dd></dl>

# Installation

1. Create a Google API key <dl><dd>Google Drive API access is required later in the process, so it is best to create this first.</dd><dd>Since I created the key before writing this guide, I will simply link to a well-documented article.</dd><dd>[https://github.com/Cloudbox/Cloudbox/wiki/Google-Drive-API-Client-ID-and-Client-Secret](https://github.com/Cloudbox/Cloudbox/wiki/Google-Drive-API-Client-ID-and-Client-Secret)</dd></dl>
2. Copy the extracted rclone folder to a file server under **C:\\Program Files**
3. Install winfsp
![rclone-001.png](/media/rclone-001.png)
![Rclone-002.png](/media/Rclone-002.png)
![Rclone-003.png](/media/Rclone-003.png)
4. Disable **IE Enhanced Security Configuration** for Administrators in Server Manager.
5. Configure rclone. 
    5.1. Open an elevated Command Prompt (CMD)
    5.2. Change to the rclone folder, e.g., **C:\\Program Files\\rclone-v1.48.0-windows-amd64**
    5.3. Create the config for a standard Google Drive connection. 
        5.3.1. `rclone.exe config`
        5.3.2. New Remote `n`
        5.3.3. Name `google`
        5.3.4. Google Drive `12` (please verify the number!)
        5.3.5. Enter the Client ID and Secret from step 1
        5.3.6. Full Access... `1`
        5.3.7. Leave "ID of the root folder" empty and confirm
        5.3.8. Leave "Service Account Credentials JSON file path" empty and confirm
        5.3.9. Edit advanced config? `n` (No)
        5.3.10. Use auto config? `y` (Yes)
        5.3.11. Enter the username and password of the Google account and authorize the rclone application.
        5.3.12. Configure this as a team drive? `n` (No)
        5.3.13. Verify the configuration `y` (Yes this is OK)
        5.3.14. Quit config `q`
    5.4. Create the config for an encrypted Google Drive connection 
        5.4.1. New Remote `n`
        5.4.2. Name `secure`
        5.4.3. Encrypt/Decrypt a remote `9` (please verify the number!)
        5.4.4. Enter the target connection separated by a colon: `google:secure`
        5.5.5. Encrypt the filenames see the docs for the details. `2` (All files should be encrypted)
        5.5.6. Don't encrypt directory names, leave them intact. `2` (At this setting you can choose whether folder names should also be encrypted; I do not want that in my setup)
        5.5.7. Password or pass phrase for encryption. `y` (Use custom password)
        5.5.8. Enter password
        5.5.9. Password or pass phrase for salt. `y` (Use custom password)
        5.5.10. Enter password
        5.5.11. Edit advanced config? `n`
        5.5.12. Verify the configuration `y` (Yes this is OK)
        5.5.13. Quit config `q`
6. Configure NSSM 
    6.1. Copy the 64-bit version of `nssm.exe` into the rclone installation folder
    6.2. Copy the **rclone.conf** file from **C:\\Users\\Benutzername\\.config\\rclone** into the rclone installation folder
    6.3. Run the following command in the still-open CMD window:
    `nssm.exe install rclone`
    6.4. Fill in the following values in the window that opens: 
        6.4.1. Application | Path = Path to `rclone.exe`
        6.4.2. Application | Arguments = `mount secure: g: --config "C:\Program Files\rclone-v1.48.0-windows-amd64\rclone.conf"`
        6.4.3. Application | Servicename = `rclone`
        6.4.4. Details | Display Name = `Rclone Mount`
        6.4.5. Details | Description = `Automatically mounts the encrypted google drive using rclone`
        6.4.6. Exit actions | Delay restart by = `10000`ms
    6.5. Click **Install Service**
    6.6. Open `services.msc`
    6.7. Start the rclone mount service

## Source:
https://rclone.org/commands/rclone_mount/
https://forum.rclone.org/t/installing-rclone-mount-on-windows-as-service/4649/7
https://forum.rclone.org/t/installing-rclone-mount-on-windows-as-service/4649/7