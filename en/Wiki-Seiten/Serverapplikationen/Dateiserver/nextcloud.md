---
title: Nextcloud
description: 
published: true
date: 2026-06-01T15:17:23.397Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:36:29.130Z
---

# OCC Commands

OCC commands depend on PHP and must be executed as the Nextcloud service account.  
The easiest way to run the commands is from within the Nextcloud installation path:  
`cd /var/www/nextcloud`

## Upgrading Nextcloud

`sudo -u www-data php occ upgrade`

### If the website shows an update but OCC does not
This is actually the normal update command as on the website. 
The **--no-interaction** option avoids having to run **occ upgrade** separately afterwards.

`sudo -u www-data php /var/www/nextcloud/updater/updater.phar --no-interaction` 

## Upgrading the database structure

`sudo -u www-data php occ db:convert-filecache-bigint`

## Updating the indices

`sudo -u www-data php occ db:add-missing-indices`

## Enable/disable maintenance mode

`sudo -u www-data php occ maintenance:mode --on`  
`sudo -u www-data php occ maintenance:mode --off`

## MIME Migration
When this is required it appears on the system configuration page, but I am writing it down here anyway.
`sudo -u www-data php occ maintenance:repair --include-expensive`

# LDAP Connection

## LDAPS

1. Place the RootCA certificate under **/etc/ssl/certs** with the `.pem` file extension.
2. Edit the `ldap.conf` file: `nano /etc/ldap/ldap.conf`

### Source:

https://help.nextcloud.com/t/activate-ldap-over-ssl/26221

## Managing LDAP with OCC

### View LDAP settings

`sudo -u www-data php occ ldap:show-config s03`

### Set LDAP settings

`sudo -u www-data php occ ldap:set-config s03`

#### Source:

https://docs.nextcloud.com/server/15/admin_manual/configuration_server/occ_command.html#ldap-commands-label

# Troubleshooting

## PHP Memory 512MB

During an update to Nextcloud version 25, my PHP version was also changed from CLI to 8.1 FPM.  
With this, my procedure changed slightly; I am keeping the old version here as an archive.

1. `nano /etc/php/8.1/fpm/php.ini`
2. Search for the entry **Ctrl+W** &gt; **memory\_limit**
3. Change the memory limit value to 512M: `memory_limit = 512M`
4. Save
5. After saving, restart the service: `systemctl restart php8.1-fpm`

**Old version**  
*After every update, the value entered in the **.htaccess** file is deleted (I have not yet checked whether this can be handled more sensibly)*  
*Therefore, the following solution after every update:*

1. `nano /var/www/nextcloud/.htaccess`
2. *Add the following line to the PHP settings:* `php_value memory_limit 512M`
3. *Save*

## MySQL Row Format

To change all tables to Dynamic in one go, proceed as follows:
1. Check which tables are not Dynamic (optional)
`sudo mysql -e "SELECT TABLE_NAME, ROW_FORMAT FROM information_schema.tables WHERE table_schema='nextcloud';"`
2. Turn off strict mode to be allowed to modify every table
`sudo mysql nextcloud -e "SET SESSION innodb_strict_mode=OFF;"`
3. Create a script to change all tables
```
sudo mysql -N -e "SELECT CONCAT('ALTER TABLE \`', table_name, '\` ROW_FORMAT=DYNAMIC;') 
FROM information_schema.tables 
WHERE table_schema='nextcloud' AND row_format!='Dynamic';" > /tmp/fix_rowformat.sql
```
4. Execute the script
`sudo mysql nextcloud < /tmp/fix_rowformat.sql`
5. Delete the script
`rm /tmp/fix_rowformat.sql`
6. Re-enable strict mode
`sudo mysql nextcloud -e "SET SESSION innodb_strict_mode=ON;"`

## HTTP Header Strict-Transport-Security
To fix this error, perform the following steps.
1. Open the SSL config; for me it is DefaultSSL
`sudo nano /etc/apache2/sites-available/default-ssl.conf`
2. At the end of the config, above `</VirtualHost>`, insert the following.
```
<IfModule mod_headers.c>
				Header always set Strict-Transport-Security "max-age=15552000; includeSubDomains; preload"
</IfModule>
```
3. Reload Apache
`sudo systemctl reload apache2`
4. Check either with the following command or on the system page
`curl -I https://deinedomain.tld | grep -i strict`

## Update process gets stuck
### At Step 3
During the **write permissions** check, `package-lock.json` was mentioned as not having write access.
I then looked at all permissions under
`/var/www/nextcloud`
and noticed that the file was owned by root.
Therefore, I made a change with the following command in that folder.
`chown www-data:www-data package-lock.json`

### At Step 5
An update process is started and gets stuck at Step 5: **Step 5 is currently in process. Please reload this page later**  
The status does not change even after a reboot.  
Furthermore, the OCC command reports that Nextcloud is up to date and no update is pending.  
Primarily, this problem can be related to a missing PHP memory setting of 512MB.  
Before starting with the solution, you should therefore ensure that the values in `.htaccess` are set correctly.  
  
Solution:

1. Delete the temporary update folder in the "data" folder, recognizable by a character sequence.
2. `rm -r /var/www/nextcloud/data/updater-XXXguidXXX/`
3. Restart the update process.

# PHP Additions

Not for every installation!  
The following module chain can be installed with a command that can be found under the Linux entry.  
`{bcmath,curl,dom,gd,gmp,imagick,intl,ldap,mbstring,mysqli,mysqlnd,SimpleXML,smbclient,xml,xmlreader,xmlwriter,xsl,zip}`  
`bcmath` may need to be installed separately with the following command &gt; `sudo apt install php7.4-bcmath`

# PHP Upgrade
How to perform an upgrade can be found here >
[linux-webserver-verwalten#php-upgrade](/en/Wiki-Seiten/Serverapplikationen/Webserver/linux-webserver-verwalten#php-upgrade)
It is possible that after the upgrade a 503 error appears; for me, it was the missing FPM handler in the Nextcloud config.
This is how to add it:
1. Open the following file 
`sudo nano /etc/apache2/sites-available/nextcloud.conf`
2. Inside the `<Directory>` block, right after `Options`, insert the following: 
```
<FilesMatch "\.php$">
	SetHandler "proxy:unix:/run/php/php8.4-fpm.sock|fcgi://localhost/"
</FilesMatch>
```
3. Reload Apache
`sudo systemctl reload apache2`



# Security Improvements
## Nextcloud: PHP OPcache – fix "interned strings buffer almost full" warning

Nextcloud may display the following message:

> The PHP OPcache module is not properly configured. The "OPcache interned strings" buffer is nearly full. To make sure that repeating strings can be effectively cached, it is recommended to set `opcache.interned_strings_buffer` to a value greater than `8`.

Goal: Increase `opcache.interned_strings_buffer` (and possibly other OPcache values) and restart the web server/PHP service.


### Step 1: Determine PHP version

```php -v```

Example output:
PHP 8.1.2 (cli) (built: ...)


> **Note:** The PHP version used for **Apache** (mod_php) or **PHP-FPM** may differ from the CLI version. What matters is the version/`php.ini` that your web server uses for Nextcloud.


### Step 2: Find the correct `php.ini` file

Depending on the setup (replace `8.1` with your version):

- **Apache (mod_php):**
/etc/php/8.1/apache2/php.ini

- **PHP-FPM (common with Apache via proxy or Nginx):**
/etc/php/8.1/fpm/php.ini

- **CLI (only for display via `php -i`, not relevant for web):**
/etc/php/8.1/cli/php.ini

> **Important:** Do **not** modify only the CLI `php.ini` if Nextcloud runs via Apache/FPM. Adjust the file of the **running SAPI** (apache2 or fpm).


### Step 3: Adjust OPcache settings

Open the file with root privileges (Apache example):

`sudo nano /etc/php/8.1/apache2/php.ini`

In the `[opcache]` section, set or add the following values. At a minimum, `opcache.interned_strings_buffer` is relevant for the warning; it makes sense to set a *recommended* set right away:

```
[opcache]
; OPcache aktivieren
opcache.enable=1
; Optional: auch für CLI aktivieren (praktisch für Wartungsskripte)
opcache.enable_cli=1

; Speichergrößen und Tabellen
opcache.memory_consumption=128
opcache.interned_strings_buffer=16
opcache.max_accelerated_files=10000

; Kommentare (für Annotations) erhalten
opcache.save_comments=1

; Wie oft nach Änderungen gesucht wird (Sekunden)
opcache.revalidate_freq=60
```

> **Tip:** If the warning continues to appear (large installations, many apps), try increasing  
> `opcache.interned_strings_buffer` to **32** and possibly `opcache.memory_consumption` to **192–256**.
{.is-info}



### Step 4: Restart the service

- **Apache (mod_php):**
`sudo systemctl restart apache2`

- **PHP-FPM (adjust version):**
`sudo systemctl restart php8.1-fpm`

> If you use Apache **with** PHP-FPM, restart **both**: first `php8.1-fpm`, then `apache2`.


### Step 5: Verify effectiveness

#### Quick test via CLI (indication only)

`php -i | grep -E 'opcache\.enable|interned_strings_buffer|max_accelerated_files|memory_consumption|save_comments|revalidate_freq'`
> Warning: This shows the **CLI** values, not necessarily the web configuration.

#### Via the Nextcloud GUI

Check whether the error has disappeared in Nextcloud.

### Common pitfalls

- **Wrong `php.ini`** modified (CLI instead of apache2/fpm).  
- **Service not restarted**; changes only take effect afterwards.  
- **Multiple PHP versions installed** (8.1 and 8.2); check the active version for the web server.  
- **OPcache disabled** (`opcache.enable=0`), in which case the other values do not take effect.


### Source:

- Nextcloud Admin Manual → *Server tuning → Enable PHP OPcache*  
https://docs.nextcloud.com/server/30/admin_manual/installation/server_tuning.html#enable-php-opcache
