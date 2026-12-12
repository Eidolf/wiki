---
title: FreePBX
description: 
published: true
date: 2023-12-31T13:36:53.373Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:36:49.163Z
---

# FreePBX

# <span class="mw-headline" id="bkmrk-freepbx-standard-bef-1">FreePBX Standard Commands</span>

## <span class="mw-headline" id="bkmrk-login-1">Login</span>

### <span class="mw-headline" id="bkmrk-linux-einstellungen-1">Linux Settings</span>

Logon root / PW

### <span class="mw-headline" id="bkmrk-asterisk-einstellung-1">Asterisk Settings</span>

Afterwards, you can connect to the Asterisk console with the following command: `asterisk -r`

## <span class="mw-headline" id="bkmrk-netzwerk-einstellung-1">Network Settings</span>

Network settings are modified in `ifcfg-ethX` files.

<div class="vector-body" id="bkmrk-anmelden-als-root-cd"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. Log in as root
2. `cd /etc/sysconfig/network-scripts`
3. `nano ifcfg-eth0` (of course, any editor can be used to access eth0 etc. settings)
4. Modify the data as needed and save
5. Restart the network service: `service network restart`

</div></div></div># <span class="mw-headline" id="bkmrk-freepbx---einstellun-1">FreePBX - Settings</span>

## <span class="mw-headline" id="bkmrk-zertifikate-1">Certificates</span>

### <span class="mw-headline" id="bkmrk-von-enterprise-ca-au-1">Issue from Enterprise CA</span>

<div class="vector-body" id="bkmrk-admin-%3E-certificate-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. Admin &gt; Certificate Management
2. Generate CSR
3. Fill in everything and enter the FQDN of FreePBX as CN &gt; Generate CSR
4. Download the CSR
5. Submit it as a request to the Windows CA and then download it as Base64
6. The SubCA and RootCA certificates are also required in Base64 format
7. Open all certificates in a text editor
8. Back in FreePBX &gt; New Certificate &gt; Upload Certificate
9. Fill in the following:
    1. Base DN: the same name as before (not mandatory)
    2. Description: required
    3. Passphrase: leave blank since we generated the CSR on FreePBX
    4. CSR Reference: select the CSR used previously
    5. Certificate: paste the Base64 text of the certificate
    6. Trusted Chain: first paste the Base64 text of the Sub CA and then the Base64 text of the Root CA
    7. Click Generate Certificate
    8. Set as Default

</div></div></div>#### <span class="mw-headline" id="bkmrk-optional%3A-1">Optional:</span>

Assign the certificate to the web server

<div class="vector-body" id="bkmrk-admin-%3E-system-admin"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. Admin &gt; System Admin
2. HTTPS Setup
3. Settings
4. Select the uploaded certificate
5. Install

</div></div></div># <span class="mw-headline" id="bkmrk-freepbx---skype-for--1">FreePBX - Skype for Business Trunk</span>

For my PBX installation, I chose two network cards. This is not strictly necessary, but my firewall did not cooperate the way I wanted. Therefore, one network card is in the perimeter network and the second faces internally.

## <span class="mw-headline" id="bkmrk-einstellungen-freepb-1">Settings FreePBX Side</span>

### <span class="mw-headline" id="bkmrk-settings-1">Settings</span>

#### <span class="mw-headline" id="bkmrk-asterisk-sip-setting-1">Asterisk SIP Settings</span>

<div class="vector-body" id="bkmrk-nat-%3D-no-dynamic-hos"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">- NAT = No
- Dynamic Host = Dyn address
- Bind Port = 5061
- Enable TCP = YES
- Other SIP Settings: insecure = port,invite

</div></div></div>### <span class="mw-headline" id="bkmrk-connectivity-1">Connectivity</span>

#### <span class="mw-headline" id="bkmrk-trunks-1">Trunks</span>

<div class="vector-body" id="bkmrk-fritzbox%3A-trunkname-"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. FritzBox: 
    - TrunkName FritzBox
    - Outbound CallerID = e.g. 0891234 without extensions
    
    
    1. Outgoing:
    
    - Trunk Name = FritzBox
    - PEER Details =
1. General:
2. sip Settings:


</div></div></div>```
host=IP Adresse Fritzbox
username=620
secret=Passwort für FritzBox
type=peer
qualify=yes
dtmfmode=rfc2833
fromdomain=fritz.box
fromuser=620
disallow=all
allow=alaw&ulaw&g726
insecure=port,invite
```

<div class="vector-body" id="bkmrk-incoming%3A-user-conte"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. Incoming:
- User Context = 620
- User Details =




</div></div></div>```
context=from-trunk
secret=Passwort für FritzBox
type=user
insecure=port,invite
fromdomain=fritz.box
disallow=all
allow=alaw&ulaw&g726
```

<div class="vector-body" id="bkmrk-register-string-%3D-62"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">- Register String = 620:Passwort für FritzBox@IPFritzBox:5060/+49891234XX with extension




</div></div></div>The number after the **/** is passed to Skype for Business and is necessary in my environment because I can only work with a single phone number; my extensions are all made up and not ordered from the provider.

<div class="vector-body" id="bkmrk-skype4business%3A-trun"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. Skype4Business: 
    - TrunkName Skype4Business
    
    
    1. Outgoing:
    
    - Trunk Name = Skype4Business
    - PEER Details =
1. General:
2. sip Settings:


</div></div></div>```
host=IP Adresse S4B
transport=tcp,udp
port=5060
insecure=port,invite
type=friend
context=from-internal
promiscredir=yes
qualify=yes
canreinvite=yes
```

### <span class="mw-headline" id="bkmrk-connectivity-3">Connectivity</span>

#### <span class="mw-headline" id="bkmrk-outbound-routes-1">Outbound Routes</span>

<div class="vector-body" id="bkmrk-fritzbox%3A-route-name"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. FritzBox: 
    - Route Name=FritzBox
    - Trunk Sequence for matched routes=FritzBox
1. Route Settings:
2. Dial Patterns:


<table class="wikitable"><tbody><tr><th>prepend</th><th>prefix</th><th>match pattern</th><th>Caller ID</th></tr><tr><td> </td><td> </td><td>XZXX.</td><td> </td></tr><tr><td>0</td><td>+49</td><td>XZXX.</td><td> </td></tr></tbody></table>

1. Skype4Business: 
    - Route Name=Skype4Business
    - Trunk Sequence for matched routes=Skype4Business
1. Route Settings:
2. Dial Patterns:


<table class="wikitable"><tbody><tr><th>prepend</th><th>prefix</th><th>match pattern</th><th>Caller ID</th></tr><tr><td> </td><td> </td><td>+49891234XX</td><td> </td></tr><tr><td>+49</td><td>0</td><td>891234XX</td><td> </td></tr></tbody></table>

</div></div></div>#### <span class="mw-headline" id="bkmrk-inbound-routes-1">Inbound Routes</span>

<div class="vector-body" id="bkmrk-all%3A-set-destination"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. All:
- Set Destination = Trunks | Skype4Business


</div></div></div>### <span class="mw-headline" id="bkmrk-admin%3A-1">Admin:</span>

#### <span class="mw-headline" id="bkmrk-config-edit%3A-1">Config Edit:</span>

<div class="vector-body" id="bkmrk-sip_custom.conf"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">- sip\_custom.conf

</div></div></div>```
tcpenabled=yes
transport=tcp
```

### <span class="mw-headline" id="bkmrk-skype-for-business-1">Skype for Business</span>

From here, further configuration can now be done in Skype for Business, starting with the Mediation Server:  
[Set Up S4B Mediation Server](https://wiki.eidolf.de/index.php/S4B_Mediation_Server_Einrichten "Set Up S4B Mediation Server")
