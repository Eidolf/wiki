---
title: Docker
description: Docker commands and guides
published: true
date: 2026-09-07T17:20:12.182Z
tags: docker, container, docker compose
editor: markdown
dateCreated: 2023-12-31T13:36:33.797Z
---

# Description

Platform-independent container software.

# Useful Commands

## List Docker Containers

`docker ps`

## List Docker Images

`docker images`

## Connect to a Running Container

`sudo docker exec -it [Container-ID oder Name] bash`

### Source:

https://www.ionos.de/community/server-cloud-infrastructure/docker/docker-schnellstartanleitung-arbeiten-mit-images-und-containern/

## Retrieve a Container's Log File

`docker logs --tail 50 --follow --timestamps Container_Name`

## Copy Files Between Host and Docker

The following command copies the **db** folder from the container to the **db** folder path on the host:  
`docker cp dbdocker:/data/db /hostfolder/db`

### Source:

https://www.baeldung.com/ops/docker-copying-files

# Networking
By default, Docker networks are very large:
starting in the **172.16.X.X** range with a **/16** netmask, effectively allowing a maximum of 16 Docker networks.

Once the 172 range is exhausted, the next range used is
**192.168.X.X** with a **/20** netmask, which also fills up quickly and similarly tops out at 15 to 16 Docker networks.

To run more than 30 to 32 Docker networks on a single host, you can override the default network allocation by specifying a pool in the Docker config.

Create the following configuration file `daemon.json` under the
path `/etc/docker/`.

In a Bash shell:
```bash
sudo nano /etc/docker/daemon.json
```
Paste and save the following content:
```json
{
  "default-address-pools": [
    {
      "base": "172.18.0.0/16",
      "size": 24
    },
    {
      "base": "172.19.0.0/16",
      "size": 24
    },
    {
      "base": "192.168.0.0/16",
      "size": 24
    }
  ]
}
```

Then restart the Docker service:

```bash
sudo systemctl restart docker
```

The resulting networks are significantly smaller, allowing you to start more containers/networks.

> If the network pool is already full, it is best to stop a container occupying one of the configured networks before restarting Docker.
{.is-info}


# Advanced Tasks

## Upgrading a Postgres Database

### Source:

https://josepostiga.com/how-to-upgrade-postgresql-version-and-transfer-your-old-data-using-docker/

# Docker on Windows

## Shrinking the WSL Virtual Disk
With Windows Subsystem for Linux (WSL), my virtual disk kept growing even after I cleaned up my Docker experiments.
Apparently this is not unusual, and you have to use `diskpart` to compact the VHDX.

### Steps

1. Shut down all WSL instances
Open an elevated Command Prompt and run:
`wsl --shutdown`

- Verify that everything is stopped:
`wsl.exe --list --verbose`

2. Start DiskPart
Open PowerShell or CMD, then run:
`diskpart`

3. Select the virtual disk
Inside DiskPart:
`select vdisk file="<Pfad zur VHDX-Datei>"`

- Example:
`select vdisk file="C:\Users\user\AppData\Local\Packages\Docker-Image.vhdx"`
A message should appear confirming that the virtual disk was selected successfully.


4. Compact
Run the command:
`compact vdisk`

### Source:
https://stackoverflow.com/questions/70946140/docker-desktop-wsl-ext4-vhdx-too-large