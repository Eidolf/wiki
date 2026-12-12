---
title: webdav-einrichten
description: 
published: true
date: 2026-06-24T17:37:55.609Z
tags: 
editor: markdown
dateCreated: 2023-12-31T14:37:31.939Z
---

# Setting Up WebDAV

# IIS

## Prerequisites

- Windows Server with the IIS role installed
- Member of an Active Directory domain
- Administrator privileges on the server
- Service account (domain account), e.g. `DOMAIN\svc_webdav`

## 1. Install the WebDAV Role

1. Open **Server Manager**
2. Go to **Manage → Add Roles and Features**
3. Select:
   - **Web Server (IIS)**
   ![webdav-001.png](/media/webdav-001.png)
   - Under **Web Server → Common HTTP Features**:
     - WebDAV Publishing
     ![webdav-002.png](/media/webdav-002.png)
   - Under **Web Server → Security**:
     - Basic Authentication
     - Windows Authentication
     - URL Authorization
4. Complete the installation


## 2. Create a Directory for WebDAV

`mkdir C:\WebDAV`


## 3. Set NTFS Permissions

1. Right-click `C:\WebDAV` → **Properties**
2. **Security** tab
3. Add the service account: `DOMAIN\svc_webdav`
4. Permissions:
   - Read
   - Write
   - Modify

## 4. Create an IIS Website

1. Open **IIS Manager**
2. Right-click **Sites → Add Website**
3. Settings:
   - **Name**: WebDAV
   - **Physical path**: `C:\WebDAV`
   - **Port**: e.g. `8080`
   ![webdav-003.png](/media/webdav-003.png)
4. Confirm

## 5. Enable WebDAV

1. Select the website
2. Open **WebDAV Authoring Rules**
3. Click **Enable WebDAV**

## 6. Configure Authoring Rules

1. In **WebDAV Authoring Rules**
2. Click **Add Authoring Rule**
![webdav-004.png](/media/webdav-004.png)
3. Settings:
   - **All content**
   - **Specified users**: `DOMAIN\svc_webdav`
   - **Permissions**:
     - Read
     - Write
     - Source
![webdav-005.png](/media/webdav-005.png)
4. Click **Enable WebDAV**

## 7. Configure Authentication

1. Open **IIS Manager**
2. Select your website
3. Open **Authentication**
4. Set:
   - Anonymous Authentication → Disable
   - Basic Authentication → Enable (recommended only with HTTPS)
   - Windows Authentication → Enable (recommended for domain environments)
![webdav-007.png](/media/webdav-007.png)

> If **Basic Authentication** and **Windows Authentication** do not appear in IIS, these roles/features must be installed first.
{.is-info}


### Option 1: Via Server Manager

1. Open **Server Manager**
2. Click **Manage → Add Roles and Features**
3. Go to **Web Server (IIS) → Web Server → Security**
4. Enable:
   - Basic Authentication
   - Windows Authentication
![webdav-006.png](/media/webdav-006.png)
5. Complete the installation


### Option 2: Via PowerShell

`Install-WindowsFeature Web-Basic-Auth, Web-Windows-Auth`

## 8. Check Authorization Rules

1. Open **Authorization Rules**
2. Remove any existing rules if necessary
3. Add a new rule:
   - **Allow**
   - User: `DOMAIN\svc_webdav`

> If "Authorization Rules" is missing in IIS, the feature must be installed afterwards.
> {.is-info}
{.is-info}



### Missing Feature: URL Authorization

This feature provides "Authorization Rules" in IIS in the first place.


#### Installation via Server Manager

1. Open **Server Manager**
2. Click **Manage → Add Roles and Features**
3. Navigate to:
   - **Web Server (IIS)**
   - → **Web Server**
   - → **Security**
4. Enable:
   - **URL Authorization**
   ![webdav-008.png](/media/webdav-008.png)
5. Complete the installation

#### Installation via PowerShell

`Install-WindowsFeature Web-Url-Auth`

### Check in IIS Afterwards

1. Reopen IIS Manager (important!)
2. Select your website
3. In **Features View**, the following should now be visible:
   - **Authorization Rules**
4. Repeat step 8

## 9. Adjust Request Filtering (optional)

- Open **Request Filtering**
- Ensure:
  - No denied extensions or HTTP verbs block WebDAV
- Optional:
`<requestFiltering allowDoubleEscaping="true" />`

---

## 10. Test WebDAV

### Option 1: Windows Explorer

1. Open Explorer
2. Right-click → **Map network drive**
3. Address:
```
http://server:8080/
```
4. Sign in with:
```
DOMAIN\svc_webdav
```

---

### Option 2: CMD

`net use Z: http://server:8080 /user:DOMAIN\svc_webdav`

---

## 11. SSL (recommended for production)

1. Install certificate
2. IIS → **Bindings**
3. Add HTTPS (port 443)
4. Only use Basic Auth with HTTPS!

---

## 12. Common Errors & Solutions

| Problem | Cause | Solution |
|--------|--------|--------|
| 401 Unauthorized | Wrong auth | Check Authentication |
| 405 Method Not Allowed | WebDAV not active | Check rules |
| Access denied | Missing NTFS permissions | Fix permissions |
| Sign-in does not work | NTLM/Kerberos issue | Check SPN / Windows Auth |

## Result

After configuration, the service account can sign in and:

- Read files  
- Save files  
- Edit files  

---

## Optional: Best Practices

- Use HTTPS only
- Enable logging in IIS
- Restrict access to specific IPs
- Run the service account with minimal privileges

## Test with curl
`curl -i -u domain\username http://localhost:8080 -X OPTIONS`

Expected output containing at least the following:
```
HTTP/1.1 200 OK
DAV: 1,2
```

## Connecting with net use
When connecting with the Windows network drive tools, note what the address needs to look like.
[win7-webdav-verbinden#win7-webdav-verbinden](/en/Wiki-Seiten/Microsoft/Server/Rollen/WebDAV/win7-webdav-verbinden#win7-webdav-verbinden)

# IIS6 (old guide for history only)

1. Either work under the Default Web Site or create a separate website. For a separate website, a folder should also be created in Explorer. In this guide, it is only referred to as the Default Web Site.
2. Open the properties of the Default Web Site.
3. Specify the SSL port (default 443).
4. Select the Directory Security tab.
5. Under Authentication and access control, check whether anonymous access is allowed.
6. Under Secure communications, click Server Certificate and issue a certificate for the server if none exists yet. Submit the request to a certificate authority and then import the issued certificate here (complete the process).
7. Create a virtual directory under the Default Web Site.
8. Open the permissions of the virtual directory.
9. Give the Internet Guest Account read permissions only.
10. Assign the desired permissions to other users and confirm.
11. Open the properties of the virtual directory.
12. Under the Virtual Directory tab, set the permissions to Read / Write / Directory browsing / Log visits.
13. Select the Directory Security tab.
14. Under Authentication and access control, click Edit.
15. Disable anonymous access and enable Basic Authentication only.

**WebDAV TMG Rule:**
See here: [tmg-firewallregeln#webdav-mit-ssl-in-dmz](/en/Wiki-Seiten/Microsoft/Server/Rollen/TMG-UAG/tmg-firewallregeln#webdav-mit-ssl-in-dmz)