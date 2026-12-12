---
title: MediaWiki
description: 
published: true
date: 2025-10-14T10:06:56.322Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:37:04.273Z
---

# LDAP Authentication

1. Download the LDAP package [MediaWiki Download](https://www.mediawiki.org/wiki/Special:ExtensionDistributor/LdapAuthentication)
2. Extract and copy to the MediaWiki **extensions** folder on the web server
3. apt-get install -y php-ldap
4. Copy Root-CA.crt and Sub-CA.crt Base64 certificates (I believe both are needed) to `/usr/local/share/ca-certificates`.
5. Automatically update certificates `update-ca-certificates`
6. Edit LDAP config `nano /etc/ldap/ldap.conf`
7. and insert the following.

```
TLS_CACERTDIR   /etc/ssl/certs
TLS_CACERT      /etc/ssl/certs/ca-certificates.crt
```

8. Edit LocalSettings.php

```
require_once( "$IP/extensions/LdapAuthentication/LdapAuthentication.php" );
$wgAuth = new LdapAuthenticationPlugin();
$wgLDAPUseLocal = true;
$wgLDAPDomainNames = array( "DomainNamepreWin2000" );
$wgLDAPServerNames = array( "DomainNamepreWin2000" => "DC1.fqdn DC2.fqdn" );
$wgLDAPSearchStrings = array( "DomainNamepreWin2000" => "USER-NAME@DomainNamepreWin2000" );
$wgLDAPEncryptionType = array( "DomainNamepreWin2000" => "ssl" );
$wgLDAPRetrievePrefs = array( "DomainNamepreWin2000" => true);
$wgGroupPermissions['*']['autocreateaccount'] = true;
```

9. Reload web server `service apache2 reload`

## Adding Local Users

When the LDAP plugin is enabled, local users cannot be created via the GUI.  
Roughly the following error is displayed: **Username is already taken, please choose another name**  
For individual users, you can run the following command via the web server console; beforehand you should change into the MediaWiki root directory.  
`php maintenance/createAndPromote.php <em>Username Password</em>`

### Source:
https://phabricator.wikimedia.org/T196453