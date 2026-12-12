---
title: manage-linux-webserver
description: 
published: true
date: 2026-10-22T10:41:06.720Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:36:59.517Z
---

# Initial Configuration

1. Prerequisite: Ubuntu with LAMP installed
2. Under `/etc/apache2/sites-available`, create a new configuration with the VirtualHost content below. This file must end with **.conf**, e.g. **MEIN\_Irgendwas.conf**
3. The desired application should be located in the specified DocumentRoot path
4. Enable the virtual host with `sudo a2ensite MEIN_Irgendwas.conf`. 
    - Note: The host can be disabled again with **a2dissite**.
5. The following PHP modules are recommended for many applications: `apt-get install php-imap;php-xml;php-gd;php-mbstring;php-intl;php-apcu;php-ldap`

```
<VirtualHost irgendwas.eidolf.de:80>
	ServerAdmin E-Mail
	ServerName irgendwas.eidolf.de
	DocumentRoot /var/www/joomla
	ErrorLog ${APACHE_LOG_DIR}/osticket-error.log
        CustomLog ${APACHE_LOG_DIR}/osticket-access.log combined
</VirtualHost>
```

## Source:
https://wiki.ubuntuusers.de/Apache/Virtual_Hosts/

## SSL Configuration

1. Issue self-signed certificates

`openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout /etc/ssl/private/NameVirtualWebSite-selfsigned.key -out /etc/ssl/certs/NameVirtualWebSite-selfsigned.crt`  
From here you will be prompted for a few certificate details; simply fill them out.

2. Create a strong encryption algorithm (Diffie-Hellman parameters).
`sudo openssl dhparam -out /etc/ssl/certs/dhparam.pem 2048`

3. Create SSL configuration
`sudo nano /etc/apache2/conf-available/ssl-params.conf`  

  Content: 
```
# from https://cipherli.st/
# and https://raymii.org/s/tutorials/Strong_SSL_Security_On_Apache2.html

SSLCipherSuite EECDH+AESGCM:EDH+AESGCM:AES256+EECDH:AES256+EDH
SSLProtocol All -SSLv2 -SSLv3
SSLHonorCipherOrder On
# Disable preloading HSTS for now.  You can use the commented out header line that includes
# the "preload" directive if you understand the implications.
#Header always set Strict-Transport-Security "max-age=63072000; includeSubdomains; preload"
Header always set Strict-Transport-Security "max-age=63072000; includeSubdomains"
Header always set X-Frame-Options DENY
Header always set X-Content-Type-Options nosniff
# Requires Apache >= 2.4
SSLCompression off 
SSLSessionTickets Off
SSLUseStapling on 
SSLStaplingCache "shmcb:logs/stapling-cache(150000)"

SSLOpenSSLConfCmd DHParameters "/etc/ssl/certs/dhparam.pem"
```

4. Create SSL virtual host file (can also be inserted into the port 80 virtual host file)
`sudo nano /etc/apache2/sites-available/NameVirtualWebSite-ssl.conf`  

Content: (Example only, can be improved) 
```
<VirtualHost *:443>
    DocumentRoot /var/www/your-domain-root
    ServerName your-domain.com
    SSLEngine On
    SSLOptions +StrictRequire
    SSLCertificateFile /path/to/server.crt
    SSLCertificateKeyFile /path/to/server.key
    SSLProtocol TLSv1
</VirtualHost>
```

5. Enable SSL in Apache
```
sudo a2enmod ssl
sudo a2enmod headers
```

6. Restart Apache
`service apache2 restart`
    
7. Enable site
`sudo a2ensite NameVirtualWebSite-ssl`

8. Enable SSL configuration
`sudo a2enconf ssl-params`

9. Reload Apache configuration
`service apache2 reload`

### Source:
https://www.digitalocean.com/community/tutorials/how-to-create-a-self-signed-ssl-certificate-for-apache-in-ubuntu-16-04"

# File Upload

1. Open the web server with WinSCP and move the files into the target folder
2. Move them into the target folder using an FTP program (if FTP server software is installed on the target system)
3. Connect to the server via SSH and use `wget <a class="external free" href="http://link_zur_software/" rel="nofollow">http://Link_zur_Software</a>`

# Edit httpd config

Open `httpd.conf` with **vi** or **nano**  
`sudo vi /etc/httpd/conf/httpd.conf`

# PHP

## Edit php.ini

### Path to the files

`/etc/php/7.x/apache2/php.ini`  
`/etc/php/7.x/cli/php.ini`

## PHP Upgrade

### Add PHP PPA repository

```
sudo apt-get update
sudo apt -y install software-properties-common
sudo add-apt-repository ppa:ondrej/php
sudo apt-get update
```

### Automatically detect active Apache PHP module

**Command**
``` 
apache2ctl -M | grep php
```

Shows e.g. the following:
`php7_module (shared)`

This can get a bit tricky, since modules can also be stored manually in library files.
These can be displayed as follows.
```
ls -l /usr/lib/apache2/modules/ | grep php
```
Slightly more detailed to see the files.
```
grep -R "libphp" /etc/apache2
```
Edit this file with nano, so in the following example that file.
Simply comment out the line here.
```
sudo nano /etc/apache2/mods-available/php7.4.load
```

This will be automatically disabled later.

### Show installed PHP versions

**Command**
```
update-alternatives --list php
```

Shows e.g. the following:

```
/usr/bin/php7.4
/usr/bin/php8.1
/usr/bin/php8.5
```

### Automatically detect installed modules of the old version

If you want to upgrade from **8.1 → 8.5**.

List of installed **8.1 modules**:

**Command**
```
dpkg -l | grep php8.1
```

### Automatically install the same modules for PHP 8.5

This is the most important step — and the cleanest one.

**Command**
```
dpkg -l | grep php8.1 | awk '{print $2}' | sed 's/8.1/8.5/' | xargs sudo apt install -y
```

This carries over all modules **1:1** without having to specify each individual module yourself.


### Automatically disable Apache PHP module

**Command**
```
sudo a2dismod $(apache2ctl -M | grep -oP 'php[0-9]+' | head -n1)
```

This automatically disables:

`php7`

### Enable new Apache PHP module (8.5)

Check beforehand:

**Code**
```
ls /etc/apache2/mods-available/ | grep php
```

Then enable:

**Code**
```
sudo a2enmod php8.5
sudo systemctl restart apache2
```

### Switch CLI PHP to 8.5

**Code**
```
sudo update-alternatives --set php /usr/bin/php8.5
```

Verify:

**Code**
```
php -v
```

### Switch Nextcloud to the new PHP version
> As of 06.2026, Nextcloud only runs with PHP version 8.4
{.is-warning}


Nextcloud uses either **Apache mod_php** or **PHP-FPM**.

Check whether FPM is running:

**Code**
```
systemctl status php8.1-fpm
```

If FPM is active, you must also enable **8.5-FPM**:
**Install**
```
sudo apt install php8.5-fpm
```

**Configure**
```
sudo a2enmod proxy_fcgi setenvif
sudo a2enconf php8.5-fpm
```

**Enable**
```
sudo systemctl enable --now php8.5-fpm
sudo systemctl disable --now php8.1-fpm
```

Check Apache configuration:

**Code**
```
ls /etc/apache2/sites-enabled/ | xargs grep -R "php8"
```

If you use FPM, you must adjust the socket:

**Code**
```
/run/php/php8.5-fpm.sock
```

### Restart Apache

**Code**
```
sudo systemctl restart apache2
```

### Remove PHP versions that are no longer needed
Once the application runs successfully on the new PHP version after the switch, old PHP versions should be removed completely.

Verify:

```shell
php -v
sudo -u www-data php8.4 /var/www/nextcloud/occ status
```

Remove old PHP versions

```shell
sudo apt purge 'php7.4*' 'php8.5*'
sudo apt autoremove --purge
```

Note:
Disabling Apache modules with `a2dismod` does not remove PHP packages. PHP versions that are no longer needed should be completely removed after successful testing to reduce the attack surface and simplify system maintenance.

### Check Nextcloud PHP version

In the web interface under:

**Administration → System**

Or via CLI:

**Code**
```
sudo -u www-data php8.5 /var/www/nextcloud/occ status
```

# Restart Web Service

`sudo service httpd restart`

# Issue Certificate from Windows CA

1. Create folder **etc/apache2/ssl.**<dl><dd>`cd /etc/apache2/ssl`</dd></dl>
2. Then create the private key: <dl><dd>`openssl genrsa 4096 > server.key`</dd></dl>
3. ...and the certificate request: <dl><dd>`openssl req -new -sha256 -key ./server.key > request.csr`</dd><dd>Fill out the prompts such as location, server name, etc. accordingly.</dd></dl>
4. Output `request.csr`: <dl><dd>`cat request.csr`</dd><dd>Now copy the entire content between "-----BEGIN CERTIFICATE REQUEST-----" and "-----END CERTIFICATE REQUEST-----" to the clipboard. We will need it afterwards for the certificate request.</dd></dl>
5. Issue the web server certificate at the Windows CA using the hash value
6. On the Linux server, configure Apache <dl><dd>`nano /etc/apache2/sites-available/default-ssl`</dd><dd>**SSLCertificateFile /etc/apache2/ssl/server.cer**</dd><dd>**SSLCertificateKeyFile /etc/apache2/ssl/server.key**</dd></dl>
7. As a precaution, I would set permissions on the certificate folder to 600: <dl><dd>`chmod 600 --recursive /etc/apache2/ssl`</dd></dl>
8. Afterwards, reload the Apache configuration: <dl><dd>`/etc/init.d/apache2 reload`</dd></dl>

## Source:

https://itwelt.org/anleitungen-howto/linux-740817696/558-apache-ssl-zertifikat-ueber-eine-windows-pki-anfordern
