---
title: TrueNAS Scale
description: Information about TrueNAS Scale, a Debian-based all-in-one solution with apps, containers, and VMs.
published: true
date: 2025-10-13T21:28:22.531Z
tags: speicher, storage, iscsi, docker
editor: markdown
dateCreated: 2025-10-13T21:28:19.281Z
---

# 📁 Set Up SFTPGo with an SMB Share as Storage Target

## 📝 Goal

This guide describes how to mount an **SMB network path** as a storage target in **SFTPGo**. This allows files uploaded via SFTP to be stored directly on a remote Windows or Samba server – **without a local copy** on the host system (e.g., TrueNAS SCALE).

---

## 🔧 Prerequisites

- A running instance of **SFTPGo** (e.g., as an app in TrueNAS SCALE or as a container).
- A reachable **SMB server** (e.g., Windows Server or Samba).
- A shared **SMB share** with valid credentials.
- **Network connectivity** between SFTPGo and the SMB server.

---

## ⚙️ Configuration in SFTPGo

### 1. Create or Edit a User

- Open the SFTPGo web interface.
- Navigate to **Users**.
- Create a new user or edit an existing one.

### 2. Set the Filesystem Type to "SMB Share"

In the **File System** section, fill in the following fields:

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Value</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Storage</strong></td>
      <td>SMB Share</td>
    </tr>
    <tr>
      <td><strong>Mount Path</strong></td>
      <td>e.g. <code>/mnt/smb/scans</code></td>
    </tr>
    <tr>
      <td><strong>Server</strong></td>
      <td>IP or hostname of the SMB server (e.g. <code>192.168.1.100</code>)</td>
    </tr>
    <tr>
      <td><strong>Share</strong></td>
      <td>Path to the SMB share (e.g. <code>Freigaben/Scans</code>)</td>
    </tr>
    <tr>
      <td><strong>Username</strong></td>
      <td>Username with access to the share</td>
    </tr>
    <tr>
      <td><strong>Password</strong></td>
      <td>Password of the SMB user</td>
    </tr>
    <tr>
      <td><strong>Domain (optional)</strong></td>
      <td>e.g. <code>WORKGROUP</code> or domain name</td>
    </tr>
  </tbody>
</table>

💡 *The Mount Path is the local path where the SMB share is mounted inside the container or host system. It must be unique.*

### 3. (Optional) Define Virtual Folders

In the **Virtual Folders** section, you can define additional paths within the SMB share.

**Example:**

- **Mount Path**: `/`
- **Folder**: `/mnt/smb/scans`
- **Quota**: *(optional)*

---

## ✅ Result

After saving the configuration:

- All files sent to this user via SFTP land **directly in the SMB share**.
- The SMB share is **automatically mounted** when SFTPGo starts.
- **No local storage** on the host system is required.

## 🛠️ Troubleshooting

<table>
  <thead>
    <tr>
      <th>Problem</th>
      <th>Possible Cause</th>
      <th>Solution</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Upload fails</td>
      <td>Incorrect SMB credentials</td>
      <td>Check credentials</td>
    </tr>
    <tr>
      <td>No connection to share</td>
      <td>Network issue or wrong server name</td>
      <td>Test IP address, check firewall</td>
    </tr>
    <tr>
      <td>Files do not appear</td>
      <td>Wrong Mount Path or Share</td>
      <td>Check paths and permissions</td>
    </tr>
    <tr>
      <td>No write permissions</td>
      <td>User lacks write permissions on the share</td>
      <td>Adjust permissions on the SMB server</td>
    </tr>
  </tbody>
</table>

---

## 🔐 Security Notes

- Whenever possible, use **dedicated user accounts** with minimal privileges.
- Ensure that the connection to the SMB server is **encrypted** (e.g., over VPN or an internal network).
- Avoid transmitting sensitive data **unencrypted** over the network.

---

## 📚 Further Reading
