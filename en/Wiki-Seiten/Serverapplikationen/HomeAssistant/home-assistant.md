---
title: Home Assistant
description: 
published: true
date: 2026-11-24T13:33:20.891Z
tags: 
editor: markdown
dateCreated: 2023-12-31T13:36:38.302Z
---

# Configuration
## HA on Port 443
There are various guides for NGINX, Caddy, etc. on how to equip HA with certificates on port 443 and publish it securely externally. However, there was almost none that specifically explains how to change port **8123** to **443**.
A post by Marcel Bootsman on his blog shed light on this.
Simply add a **server_port** entry in **configuration.yaml**:
```
http:
  ssl_certificate: /ssl/homeassistant.crt
  ssl_key: /ssl/homeassistant.key
  server_port: 443
```

### Source:
https://marcelbootsman.nl/notes/make-home-assistant-listen-on-443/

# Database

## Moving Recorder (History) to Another Database

When moving to MS SQL, note the following.  
The connection only works if SQL and Windows authentication are enabled on the SQL instance; pure Windows authentication does not work.  
A SQL user must be created, which is most easily granted DBO permissions on a newly created Home Assistant database.  
If you use HassIO as the operating system, all prerequisites on the Home Assistant side are already met and you only need to add the following lines to **configuration.yaml**:

```
# Database for Records
recorder:
  purge_keep_days: 60
  db_url: mssql+pyodbc://SQLBenutzer:Passwort@HomeassistantIP/Datenbankname?charset=utf8;DRIVER={FreeTDS};Port=1433;
```

### Source:

https://www.home-assistant.io/integrations/recorder/#:~:text=Home%20Assistant%20uses%20SQLAlchemy%2C%20which,does%20not%20require%20any%20configuration
https://community.home-assistant.io/t/moving-recorder-to-ms-sql-install-dependencies/141072/17

## Home Assistant InfluxDB Add-on: Temporarily Raise nofile Limit and Recover .tsm.bad Files

This guide describes a temporary runtime fix for the InfluxDB v1 add-on under Home Assistant OS when InfluxDB starts with `too many open files` and TSM files have been renamed to `.tsm.bad`.

The fix raises the open-file limit to `65536` in the running add-on container before `influxd` starts, restarts only the internal s6 service, and then renames the affected `.tsm.bad` files back.

### Prerequisites

SSH access with Docker permissions, for example via the Advanced SSH & Web Terminal add-on.

All commands are executed in the SSH shell, not inside the Home Assistant Core configuration.

### Automatically Find the InfluxDB Container

```
APP="$(docker ps --format '{{.Names}}' | grep -i influx | head -n1)"
echo "$APP"
```

If no container is found, display all containers:
`docker ps -a --format '{{.Names}}' | grep -i influx`

If necessary, set the name manually:
`APP="addon_a0d7b954_influxdb"`

### Check the Current Open-File Limit of influxd

`docker exec "$APP" sh -c 'PID=$(pidof influxd); echo "PID=$PID"; cat /proc/$PID/limits | grep "open files"'`

For example, problematic output looks like:
`Max open files 1024 524288 files`

The target is later:
`Max open files 65536 524288 files`

### Find the Active s6 Run File for InfluxDB
```
RUNFILE="$(docker exec "$APP" sh -c 'for f in /run/s6/legacy-services/influxdb/run /run/service/influxdb/run /etc/services.d/influxdb/run; do if [ -f "$f" ] && grep -q "exec influxd" "$f"; then echo "$f"; exit 0; fi; done')"

echo "$RUNFILE"
```

In many cases this is:
`/run/s6/legacy-services/influxdb/run`

### Display the Current Run File

`docker exec "$APP" sh -c "cat '$RUNFILE'"`

Typical content at the end:
`exec influxd`

### Back Up the Run File and Insert the ulimit Line
```
docker exec "$APP" sh -c "cp '$RUNFILE' '$RUNFILE.bak' && grep -q 'ulimit -n 65536' '$RUNFILE' || sed -i '/exec influxd/i ulimit -n 65536 || echo \"WARN: could not raise nofile limit\"' '$RUNFILE'"
```

### Verify the Patch

`docker exec "$APP" sh -c "grep -nE 'ulimit|exec influxd' '$RUNFILE'"`

Expected output:
```
ulimit -n 65536 || echo "WARN: could not raise nofile limit"
exec influxd
```

### Find the Internal s6 Service Path
```
SVC="$(docker exec "$APP" sh -c 'for d in /run/service/influxdb /run/s6/legacy-services/influxdb; do if [ -d "$d" ]; then echo "$d"; exit 0; fi; done')"
echo "$SVC"
```

### Restart Only the InfluxDB Service

Do not restart the entire add-on, as otherwise the runtime file may be reset.
`docker exec "$APP" s6-svc -r "$SVC"`

Wait a few seconds and then check:
`docker exec "$APP" sh -c 'PID=$(pidof influxd); echo "PID=$PID"; cat /proc/$PID/limits | grep "open files"'`

Expected result:
`Max open files 65536 524288 files`

### Automatically Find the InfluxDB Data Directory
```
DATADIR="$(docker exec "$APP" sh -c 'for d in /data/influxdb/data /var/lib/influxdb/data; do if [ -d "$d" ]; then echo "$d"; exit 0; fi; done')"
echo "$DATADIR"
```

### Search for Already Renamed .tsm.bad Files

`docker exec "$APP" sh -c "find '$DATADIR' -name '*.tsm.bad' -print"`


### Stop the InfluxDB Service, but Leave the Container Running

`docker exec "$APP" s6-svc -d "$SVC"`

Check whether influxd is stopped:
`docker exec "$APP" sh -c 'pidof influxd || echo "influxd stopped"'`

### Rename .tsm.bad Files Back
`docker exec "$APP" sh -c "find '$DATADIR' -name '*.tsm.bad' -exec sh -c 'for f do mv \"\$f\" \"\${f%.bad}\"; done' sh {} +"`

Check afterwards:
`docker exec "$APP" sh -c "find '$DATADIR' -name '*.tsm.bad' -print"`
If no output appears, all `.tsm.bad` files have been renamed back.

### Restart the InfluxDB Service

`docker exec "$APP" s6-svc -u "$SVC"`

Wait a few seconds and check the limit again:
`docker exec "$APP" sh -c 'PID=$(pidof influxd); echo "PID=$PID"; cat /proc/$PID/limits | grep "open files"'`

### Check Logs
`docker logs --tail 100 "$APP"`

Optionally monitor continuously:
`docker logs -f "$APP"`

### Expected Result
InfluxDB should start without `too many open files`.
The open-file limit of influxd should be 65536 or higher.
The renamed TSM files should be read back in.
Important note on persistence
This fix is a runtime hack in the running add-on container.
On a full add-on restart, add-on update, container recreate, or Home Assistant OS restart, the change may be lost again.
In that case, the patch must be reapplied as long as the add-on does not permanently raise the open-file limit itself at startup.

# Apps / AddOns
## Access to Files
With the Advanced SSH AddOn you can run the following command to find the Docker files.

`docker exec -it hassio_supervisor /bin/bash`

For me, after connecting, the apps can be found under the following path.

`/data/apps/data/`

# Automatically Upload Configuration to GitHub

## Source:

https://www.youtube.com/watch?v=hhv-WqGUy_o

# Kiosk Mode
## Temporarily Disabling Kiosk Mode
Append `?disable_km` to the dashboard URL.
Thus overall as follows:
`https://homeassistant.domain.de/dashboard/home?disable_km`

# Windows HA

## HA in Systray

A popup window that hides in the taskbar and opens when hovering over the icon.

### Source:

https://github.com/mrvnklm/homeassistant-desktop

## HA MQTT Status Reporting

With this, values can be passed from Windows to Home Assistant.

### Source:

https://github.com/sleevezipper/hass-workstation-service

# Integrations and Apps
## Zendure
### Connection Problems with Devices
> The following was performed primarily because of an SF 2400AC and therefore comes with no guarantee for other devices.
{.is-warning}
#### Starting Situation
I acquired a third SF 2400AC and tried to add it to my two existing, working ones.
Since only one power outlet was available where it was supposed to be placed, all components connected to that outlet were put onto Off-Grid.

The problem with this setup was that the repeater present there was therefore deactivated during setup.
Although the SF 2400AC found the SSIDs, a full connection could not be established.
Therefore I set up this unit using Bluetooth, enabled Off-Grid, and then added the network.
This apparently was the mistake that led to the following behavior.
#### Problem
When you add a device via Bluetooth, a temporary network in the `192.168.0.0/24` range is most likely created — I say most likely because I do not use this network and at most the phone itself offers this range for WiFi Direct or hotspot.
Anyway, I still can't explain it 100%.

I was only able to analyze this problem after a longer troubleshooting session with AI, which produced a good script that reads the added devices, including IP addresses, from the cloud, as well as an adjustment to the integration to see a debug error in more detail in the Home Assistant log.

Additionally, a tip for connecting the device using the IP actually present on the network.
Because that was precisely the problem as well.
The device had an IP, and all tests against that IP succeeded, yet the Zendure integration received a different one from the cloud for control and could therefore not send any **HTTPGET** or **HTTPPOST** commands.
#### Scripts
> All scripts were executed via the Terminal AddOn (App).
{.is-info}

1. Script to read the Zendure API and its devices
[zendure_device_list_check.py](https://github.com/Eidolf/Public-Scripts/blob/main/HomeAssistant/zendure_device_list_check.py){target=_blank}
Simply download and start with `python ./zendure_device_list_check.py`.

2. Extend debug log via `device.py`
2.1. Back up the file
    ```
    cp /config/custom_components/zendure_ha/device.py /config/custom_components/zendure_ha/device.py.bak
    ```
    2.2. Edit `device.py`
    Easiest with Visual Studio Code using **Ctrl+H** (Replace)
    2.2.1. httpGet
    Search for
    ```
    _LOGGER.error("%s for %s during httpGet%s", type(e).__name__, self.name, f": {e}" if str(e) else "!")
    ```
    Replace with
    ```
    _LOGGER.error(
        "%s for %s during httpGet url=%s ip=%s sn_end=%s timeout=%s err=%r",
        type(e).__name__,
        self.name,
        url,
        self.ipAddress,
        self.snNumber[-4:] if self.snNumber else None,
        CONST_TIMEOUT,
        e,
    )
    ```
    2.2.2. httpPost
    Search for
    ```
    _LOGGER.error("%s for %s during httpPost%s", type(e).__name__, self.name, f": {e}" if str(e) else "!")
    ```
    Replace with
    ```
    _LOGGER.error(
        "%s for %s during httpPost url=%s ip=%s sn_end=%s timeout=%s command_keys=%s err=%r",
        type(e).__name__,
        self.name,
        url,
        self.ipAddress,
        self.snNumber[-4:] if self.snNumber else None,
        CONST_TIMEOUT,
        list(command.keys()) if isinstance(command, dict) else type(command).__name__,
        e,
    )
    ```
    2.3. Restart HA
    2.4. Check log
    Afterwards, the generic **httpGet** and **httpPost** errors should appear in more detail, e.g.
    ```
    TimeoutError for SolarFlow 2400 AC during httpGet url=http://192.168.0.10/properties/report ip=192.168.0.10 sn_end=9999 timeout=...
    ```