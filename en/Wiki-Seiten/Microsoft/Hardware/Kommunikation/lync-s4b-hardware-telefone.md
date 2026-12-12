---
title: lync-s4b-hardware-telefone
description: 
published: true
date: 2023-12-31T12:00:56.828Z
tags: 
editor: markdown
dateCreated: 2023-12-31T11:55:27.032Z
---

# Lync / S4B Hardware Phones

## <span class="mw-headline" id="bkmrk-dhcp-voraussetzungen-1">DHCP Prerequisites</span>

1. On the DHCP server, the options to be used must be prepared. 
    - [Option 119](https://wiki.eidolf.de/index.php/DHCP#DHCP_Option_119 "DHCP")
    - [Option 120](https://wiki.eidolf.de/index.php/DHCP#DHCP_Option_120 "DHCP")
    - [Option MSUCClient](https://wiki.eidolf.de/index.php/DHCP#DHCP_Option_MSUCClient "DHCP")
2. Afterwards, the options are configured 
    1. Open an administrative CMD on the Skype for Business Server
    2. Change to the path **C:\\Program Files\\Common Files\\Skype for Business Server 2019** (depends on the server version, of course)
    3. `DHCPUtil.exe -SipServer PoolFQDN(meist Frontend) -WebServer FrontendFQDN(meist Frontend)`
    4. With the displayed values, you can finally create the DHCP options. 
        1. Configure Option 119 **!!! Entry is incorrect, a string value does not work starting with Server 2012 !!!**
            1. Right-click on **Scope Options**
            2. Click on **Configure Options**
            3. Under **General**, find and check Option **119**
            4. In the field, write the domains in quotation marks and separate each with a comma <dl><dt></dt></dl>
        2. Configure Option 120 
            1. Right-click on **Scope Options**
            2. Click on **Configure Options**
            3. Under **General**, find and check Option **120**
            4. Paste the previously retrieved value into the Binary field <dl><dt>[![Option120Config.png](https://wiki.eidolf.de/images/thumb/1/17/Option120Config.png/300px-Option120Config.png)](https://wiki.eidolf.de/index.php/Datei:Option120Config.png)</dt></dl>
        3. Configure Option MSUCClient 
            1. Right-click on **Scope Options**
            2. Click on **Configure Options**
            3. Under **Advanced**, select the Vendor Class **MSUCClient**
            4. Fill all individual options with their respective retrieved binary values <dl><dt>[![OptionMSUConfig.png](https://wiki.eidolf.de/images/thumb/2/2c/OptionMSUConfig.png/300px-OptionMSUConfig.png)](https://wiki.eidolf.de/index.php/Datei:OptionMSUConfig.png)</dt></dl>

### <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

https://blog.valeconsulting.co.uk/2015/03/06/configuring-dhcp-options-for-lync-phone-edition-manually/
