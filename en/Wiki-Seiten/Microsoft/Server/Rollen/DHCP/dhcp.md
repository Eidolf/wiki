---
title: dhcp
description: 
published: true
date: 2023-12-31T13:32:17.855Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:32:13.534Z
---

# DHCP

# <span class="mw-headline" id="bkmrk-dhcp-options-1">DHCP Options</span>

## <span class="mw-headline" id="bkmrk-dhcp-option-119-1">DHCP Option 119</span>

This option is used for a list of DNS domain names that are mostly required for SIP server connections.  
Created via **Set Predefined Options**.

<div class="vector-body" id="bkmrk-rechtsklick-auf%C2%A0ipv4"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Right-click **IPv4**
2. Click **Set Predefined Options**
3. Leave **DHCP Standard Options** selected and click **Add**
4. Create with the following options 
    - Name = DNS Search List
    - Data type = String
    - Code = 119
    - Description = DNS Search List
    
    <dl><dt>[![Option119.png](https://wiki.eidolf.de/images/thumb/2/22/Option119.png/300px-Option119.png)](https://wiki.eidolf.de/index.php/Datei:Option119.png)</dt></dl>

</div></div></div>## <span class="mw-headline" id="bkmrk-dhcp-option-120-1">DHCP Option 120</span>

This option is used for a SIP server (e.g. Lync or Skype for Business).  
Created via **Set Predefined Options**.

<div class="vector-body" id="bkmrk-rechtsklick-auf%C2%A0ipv4-1"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Right-click **IPv4**
2. Click **Set Predefined Options**
3. Leave **DHCP Standard Options** selected and click **Add**
4. Create with the following options 
    - Name = UCSipServer
    - Data type = Binary
    - Code = 120
    - Description = UC Sip Server
    
    <dl><dt>[![Option120.png](https://wiki.eidolf.de/images/thumb/b/b4/Option120.png/300px-Option120.png)](https://wiki.eidolf.de/index.php/Datei:Option120.png)</dt></dl>

</div></div></div>## <span class="mw-headline" id="bkmrk-dhcp-option-252-1">DHCP Option 252</span>

This option is used to distribute a PAC / WPAD file via DHCP. This way, every client in the scope is informed of a proxy server.  
Roughly, the following settings are configured under **Predefined Options**:

<div class="vector-body" id="bkmrk-name-%3D-wpad-options-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">- Name = WPAD Options
- Data type = String
- Code = 252

</div></div></div>### <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="http://www.how-to-compute.de/2017/02/23/dhcp-wpad-option-252-hinzufuegen/" rel="nofollow">http://www.how-to-compute.de/2017/02/23/dhcp-wpad-option-252-hinzufuegen/</a>
```

## <span class="mw-headline" id="bkmrk-dhcp-option-msucclie-1">DHCP Option MSUCClient</span>

These options are used for Lync/S4B hardware phones.  
The option must first be created via **Define Vendor Classes**.

<div class="vector-body" id="bkmrk-rechtsklick-auf%C2%A0ipv4-2"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Right-click **IPv4**
2. Click **Define Vendor Classes**
3. Click **Add**
4. Configure the following options 
    - Display Name = MSUCClient
    - Description = UC Vendor Class Id
    - In the Binary section = 4D532D55432D436C69656E74, which equals **MS-UC-Client** in ASCII
    
    <dl><dt>[![MSUCClient.png](https://wiki.eidolf.de/images/thumb/5/50/MSUCClient.png/300px-MSUCClient.png)](https://wiki.eidolf.de/index.php/Datei:MSUCClient.png)</dt></dl>

</div></div></div>Below are the corresponding **Predefined Options**:

<div class="vector-body" id="bkmrk-rechtsklick-auf%C2%A0ipv4-3"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="en"><div class="mw-parser-output">1. Right-click **IPv4**
2. Click **Set Predefined Options**
3. Switch to **MSUCClient** and click **Add**
4. Create with the following options 
    1. UCIdentifier 
        - Name = UCIdentifier
        - Data type = Binary
        - Code = 1
        - Description = UC Identifier
        
        <dl><dt>[![MSUCClient-Option1.png](https://wiki.eidolf.de/images/thumb/3/35/MSUCClient-Option1.png/300px-MSUCClient-Option1.png)](https://wiki.eidolf.de/index.php/Datei:MSUCClient-Option1.png)</dt></dl>
    2. URLScheme 
        - Name = URLScheme
        - Data type = Binary
        - Code = 2
        - Description = URL Scheme
        
        <dl><dt>[![MSUCClient-Option2.png](https://wiki.eidolf.de/images/thumb/c/c1/MSUCClient-Option2.png/300px-MSUCClient-Option2.png)](https://wiki.eidolf.de/index.php/Datei:MSUCClient-Option2.png)</dt></dl>
    3. WebServerFqdn 
        - Name = WebServerFqdn
        - Data type = Binary
        - Code = 3
        - Description = Web Server FQDN
        
        <dl><dt>[![MSUCClient-Option3.png](https://wiki.eidolf.de/images/thumb/d/d0/MSUCClient-Option3.png/300px-MSUCClient-Option3.png)](https://wiki.eidolf.de/index.php/Datei:MSUCClient-Option3.png)</dt></dl>
    4. WebServerPort 
        - Name = WebServerPort
        - Data type = Binary
        - Code = 4
        - Description = Web Server Port
        
        <dl><dt>[![MSUCClient-Option4.png](https://wiki.eidolf.de/images/thumb/e/e7/MSUCClient-Option4.png/300px-MSUCClient-Option4.png)](https://wiki.eidolf.de/index.php/Datei:MSUCClient-Option4.png)</dt></dl>
    5. CertProvRelPath 
        - Name = CertProvRelPath
        - Data type = Binary
        - Code = 5
        - Description = Certificate Server Relative Path
        
        <dl><dt>[![MSUCClient-Option5.png](https://wiki.eidolf.de/images/thumb/0/00/MSUCClient-Option5.png/300px-MSUCClient-Option5.png)](https://wiki.eidolf.de/index.php/Datei:MSUCClient-Option5.png)</dt></dl>

</div></div></div>## <span class="mw-headline" id="bkmrk-dhcp-options-auslese-1">Reading DHCP Options</span>

On the source page there is a PowerShell script that cleanly lists the current options the client has received.

### <span class="mw-headline" id="bkmrk-quelle%3A-3">Source:</span>

```
<a class="external free" href="https://ingmarverheij.com/read-dhcp-options-received-by-the-client/" rel="nofollow">https://ingmarverheij.com/read-dhcp-options-received-by-the-client/</a>
```

# <span class="mw-headline" id="bkmrk-dhcp-migration-1">DHCP Migration</span>

[DHCP Migration](https://wiki.eidolf.de/index.php/DHCP_Migration "DHCP Migration")

# <span class="mw-headline" id="bkmrk-dhcp-relay-1">DHCP Relay</span>

[DHCP Relay](https://wiki.eidolf.de/index.php/DHCP_Relay "DHCP Relay")
