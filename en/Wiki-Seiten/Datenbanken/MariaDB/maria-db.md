---
title: MariaDB
description: 
published: true
date: 2023-12-31T13:28:05.792Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:28:02.844Z
---

# MariaDB

# <span class="mw-headline" id="bkmrk-upgrade-1">Upgrade</span>

## <span class="mw-headline" id="bkmrk-linux-1">Linux</span>

A detailed version including backup (which did not work for me) can be found in the source.  
Here are only commands for a quick upgrade where existing databases will most likely remain intact.

<div class="vector-body" id="bkmrk-mari-db-stoppen%C2%A0sudo"><div class="mw-body-content mw-content-ltr" dir="ltr" lang="de"><div class="mw-parser-output">1. Stop MariaDB `sudo systemctl stop mariadb`
2. Remove MariaDB `sudo apt remove "mariadb-*"`
3. Remove Galera `sudo apt remove galera-4` (for me it was galera-3 on 18.04)
4. Check if another version is still present `apt list --installed | grep -i -E "mariadb|galera"`
5. Upgrade the repository 
    1. `sudo apt-get install software-properties-common`
    2. `sudo apt-key adv --fetch-keys '<a class="external free" href="https://mariadb.org/mariadb_release_signing_key.asc'" rel="nofollow">https://mariadb.org/mariadb_release_signing_key.asc'</a>`
    3. `sudo add-apt-repository 'deb [arch=amd64,arm64,ppc64el] <a class="external free" href="https://mirror.dogado.de/mariadb/repo/10.5/ubuntu" rel="nofollow">https://mirror.dogado.de/mariadb/repo/10.5/ubuntu</a> bionic main'`
6. Refresh apt `sudo apt update`
7. Install `sudo apt install mariadb-server mariadb-backup`
8. Upgrade existing databases `sudo mariadb-upgrade --force`
9. Version check `sudo mariadb`

</div></div></div>### <span class="mw-headline" id="bkmrk-quelle%3A-1">Source:</span>

```
<a class="external free" href="https://itblog.webdigg.org/471-upgrade-mariadb-10-1-to-10-5-on-debian-stretch/" rel="nofollow">https://itblog.webdigg.org/471-upgrade-mariadb-10-1-to-10-5-on-debian-stretch/</a>
<a class="external free" href="https://downloads.mariadb.org/mariadb/repositories/#distro=Ubuntu&distro_release=bionic--ubuntu_bionic&mirror=timo&version=10.5" rel="nofollow">https://downloads.mariadb.org/mariadb/repositories/#distro=Ubuntu&distro_release=bionic--ubuntu_bionic&mirror=timo&version=10.5</a>
```
