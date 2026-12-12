---
title: Docker Linux
description: Everything about Docker and Docker Compose on Linux
published: true
date: 2026-04-22T08:44:55.377Z
tags: 
editor: markdown
dateCreated: 2025-11-01T15:30:26.921Z
---

# Installation
Before I write anything about the installation, I have to vent my frustration with the Linux world.
Here, nothing is deliberately kept simple or stuck to standard repositories.
Ever since WinGet came to Windows, the frustration grows even bigger when I see that you first have to hunt down repositories just to install software—in this case, something as big as Docker.
But now to the topic, I'll keep it simple again for Windows users.
Command after command, no long explanation of which RFC you have to follow just to be allowed to type anything.

## Docker (Ubuntu)
1. `sudo apt-get update`
2. `sudo apt-get install apt-transport-https ca-certificates curl gnupg lsb-release`
3. `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg`
4. `echo "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu \
$(lsb_release -cs) stable" | tee /etc/apt/sources.list.d/docker.list > /dev/null`
5. `sudo apt-get update`
6. `sudo apt-get install docker-ce docker-ce-cli containerd.io`
7. `systemctl start docker`
8. `systemctl enable docker`
### Source:
https://shape.host/resources/how-to-install-portainer-on-ubuntu-24-04

## Docker Compose
Here too, I first had to look through endlessly complicated commands until the AI simply gave me the following.
1. `sudo apt-get update`
2. `sudo apt-get install docker-compose-plugin`
3. `docker compose version`

## Docker (Debian)
For Ubuntu, the commands are split between Docker itself and Docker Compose. For Debian, I'll list everything together.
1. `sudo apt update`
2. `sudo apt install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin`
3. **(Optional)** if the packages used in step 2 cannot be found.
```
echo \
"deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian \
$(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```
