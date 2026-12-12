---
title: Emby
description: 
published: true
date: 2025-12-29T16:24:10.007Z
tags: medien, media, video, musik, music, film, bilder, pictures
editor: markdown
dateCreated: 2023-12-31T13:36:42.903Z
---

# Certificates

## LetsEncrypt

### Issue Initial Certificate

This example is performed on an Ubuntu 16.04 server.

1. Install Certbot, see [Certbot Website](https://certbot.eff.org/#ubuntuxenial-other)
2. Open port 80 on the Emby server or forward it through the firewall
3. `letsencrypt certonly --standalone -d beispiel.domain.de`
4. Navigate to the folder where the certificate was issued: **/etc/letsencrypt/live/beispiel.domain.de/**
5. In that folder there are 4 files: **cert.pem** **chain.pem** **fullchain.pem** **privkey.pem**; do **NOT** delete these, as they are needed for renewal.
6. `openssl pkcs12 -inkey privkey.pem -in fullchain.pem -export -out /var/lib/emby-server/ssl/beispiel.domain.de.pfx -passout pass:`
7. Select the created certificate in the Emby server administration.
8. Restart the Emby server.

#### Source:

https://emby.media/community/index.php?/topic/42315-creating-a-letsencrypt-ssl-certificate-for-emby/

### Automatic Update Script

Since the script can no longer be found at the source, I am posting it here in full; it is not my work, and if the author objects to it being posted, I will remove it completely.

1. Install bc: `apt-get install bc`
2. Script

```
#!/bin/bash

SSLPORT="8920"
HOST="External Emby FQDN"
RENEWDAY="60"
#CMDCERTBOT="/etc/certbot/"
CMDCERTBOT="/etc/letsencrypt/"
#CMDRENEW=$CMDCERTBOT"certbot-auto renew --standalone --force-renewal"
CMDRENEW=$CMDCERTBOT"certbot renew --standalone --force-renewal --preferred-challenges http"
CMDLETSENCRYPT="/etc/letsencrypt/"
CMDSSLDEST="/media/windowsshare/Programme/Emby/Zertifikate/"
LOGPATH="/var/log/certbot/"
LOGFILE="renew.log"

if [ ! -e $LOGPATH ]
then
	mkdir "$LOGPATH"
	touch "$LOGPATH$LOGFILE"
fi

EXPIRYDATE=`echo "QUIT" | openssl s_client -connect $HOST:$SSLPORT 2>/dev/null | openssl x509 -noout -enddate 2>/dev/null|sed 's/notAfter=//g'`
#echo $EXPIRYDATE

EXPIRYDATE_epoch=$(date --date "$EXPIRYDATE" +%s)

CURRENT_DATE_epoch=`date +%s`

epochDiff=`echo "$EXPIRYDATE_epoch" - "$CURRENT_DATE_epoch"|bc`

### Get difference of days
dayDiff=`echo "$epochDiff"/86400|bc`

if [ "$dayDiff" -le "$RENEWDAY" ] ; then
#	/etc/init.d/emby-server stop
#	sleep 2
#	/etc/init.d/nginx stop 
#	sleep 2
#	/etc/init.d/fw stop
#	sleep 2
	$CMDRENEW > $LOGPATH$LOGFILE 2>&1 
	openssl pkcs12 -inkey "$CMDLETSENCRYPT"live/"$HOST"/privkey.pem -in "$CMDLETSENCRYPT"live/"$HOST"/fullchain.pem -export -out "$CMDSSLDEST""$HOST".pfx -passout pass:
#	/etc/init.d/fw start
#	sleep 2
#	/etc/init.d/nginx start
#	sleep 2
#	/etc/init.d/emby-server start
	
else
	echo "There is "$dayDiff" days left for the certificate of "$HOST" and the autorenew is allowed for "$RENEWDAY" days or less" > "$LOGPATH$LOGFILE" 2>&1
fi
```

Furthermore, a crontab entry should be set up to run it daily.

1. `crontab -e`
2. Add the following at the very bottom and save: `0 3 * * * /home/Scriptordner/Scriptname.sh` to run the script daily at 3 AM.

#### Source:

https://github.com/shrom59/letsencryptemby/blob/master/renewvod
