---
title: nginx
description: Configuration for nginx reverse proxy
published: true
date: 2026-08-24T21:14:17.975Z
tags: linux, proxy, cli, reverse proxy, firewall
editor: markdown
dateCreated: 2026-05-04T15:37:13.516Z
---

# Set up HTTPS to a specific port
The following steps must be carried out to forward port 443 for a specific domain (e.g. nginxconf.domain.de) to another port via nginx. Additionally, the optional certbot certificate is deployed on the site.

A prerequisite is that all necessary tools are installed; this is currently not part of my guide and will be added when I have enough motivation.

## Prerequisites

- Ubuntu/Debian server
- nginx installed
- certbot installed (incl. nginx plugin)
- DNS record for `beispielanwendung.domain.de` points to the server
- Application runs locally on `127.0.0.1:13060`

---

## 1. Create nginx server block

`nano /etc/nginx/sites-available/beispielanwendung`

### Example configuration

```
server {
    server_name beispielanwendung.domain.de;

    location / {
        proxy_pass http://localhost:13060;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Save and close the file.

## 2. Test configuration

`nginx -t`

## 3. Enable site

`ln -s /etc/nginx/sites-available/beispielanwendung /etc/nginx/sites-enabled`

`ls /etc/nginx/sites-enabled`

## 4. Restart nginx

`systemctl restart nginx`

## 5. Create TLS certificate with certbot (HTTPS / Port 443)

`certbot --nginx -d beispielanwendung.domain.de`

certbot automatically adjusts the nginx configuration and enables HTTPS on port 443.

## 6. Final verification

`nginx -t`

`systemctl reload nginx`

## Result

- Application runs internally on `http://localhost:13060`
- Externally reachable via `https://beispielanwendung.domain.de`
- TLS certificate is automatically managed by certbot

# Enable WebSocket support

Some web applications use WebSockets for interactive features. In Portainer, for example, this affects the container console.

If the normal web interface works, but the interactive console does not, the WebSocket headers must be added to the NGINX reverse proxy.

## Extend NGINX configuration

Add the following to the existing `location /` block:
```bash
location / {
    proxy_pass http://localhost:9000;

    proxy_http_version 1.1;
    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";

    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;

    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}
```

The following directives enable upgrading the HTTP connection to a WebSocket connection:
```bash
proxy_http_version 1.1;
proxy_set_header Upgrade $http_upgrade;
proxy_set_header Connection "upgrade";
```

The increased timeouts prevent long-running console sessions from being terminated prematurely by NGINX:
```bash
proxy_read_timeout 3600s;
proxy_send_timeout 3600s;
```

## Check and apply configuration
```bash
sudo nginx -t
sudo systemctl reload nginx
```

Afterwards, fully reload the webpage and test the WebSocket function again.

> **Note:** If the Portainer console still does not start, try using `/bin/sh` instead of `/bin/bash` as a test. Not every container image includes Bash.
{.is-info}

# Redirect or separately configure SMTP (Port 25)

> **Note:** SMTP (Port 25) is **not HTTP/HTTPS** and **cannot** be processed via a normal `server {}` block.  
> For this, the **nginx stream block** is required (TCP proxy).
{.is-info}


## nginx **stream module** – check and install

### Check whether the stream module is available

Alternatively, search specifically for `--with-stream`:

`nginx -V 2>&1 | grep -- --with-stream`

✅ Output contains `--with-stream` or `--with-stream=dynamic`
Here it is important to note that
- `with-stream` is already complete
- `with-stream=dynamic` still requires properly installing and loading the module, see [nginx#alternative-stream-module-as-a-dynamic-module](/en/Wiki-Seiten/Linux/nginx)

❌ No output → stream module is not available

### Installation of the stream module (Debian / Ubuntu)

#### Recommended option: install nginx-full

```
apt update
apt install nginx-full
```
This variant includes the stream module by default.

#### Alternative: stream module as a dynamic module

`apt install libnginx-mod-stream`

Then enable the module (if not loaded automatically):

> When loaded automatically, the module is written to
> `/etc/nginx/modules-enabled/50-mod-stream.conf`
> However, first try whether it works directly after installation
{.is-info}


> Really only perform this optionally!
> In `/etc/nginx/nginx.conf` **at the very top**:
> 
> `load_module modules/ngx_stream_module.so;`
{.is-warning}


### Test configuration

`nginx -t`

## Option A: Redirect port 25 to an internal SMTP port

Example: Forwarding from **Port 25 → Port 2525** on the same server.

### Prerequisite

- nginx with **stream module** (`nginx-full` or corresponding package)
- Target SMTP service runs on `127.0.0.1:2525`


### Configuration (separate, e.g. `/etc/nginx/stream.d/smtp.conf`)

```
stream {
    upstream smtp_backend {
        server 127.0.0.1:2525;
    }

    server {
        listen 25;
        proxy_pass smtp_backend;
        proxy_timeout 1h;
        proxy_connect_timeout 30s;
    }
}
```

### Include stream configuration (if not already present)

In `/etc/nginx/nginx.conf`:

`include /etc/nginx/stream.d/*.conf;`

### Test and reload nginx

```
nginx -t
systemctl reload nginx
```

## Option B: Expose an additional SMTP port (without redirection)

Example: Make the SMTP service directly available on port 25:

```
stream {
    server {
        listen 25;
        proxy_pass 127.0.0.1:25;
    }
}
```

## Result

- SMTP traffic runs **independently of HTTPS/nginx HTTP server blocks**
- Port 25 can be **redirected** or **exposed separately**
- Suitable for Postfix, Exim, Sendmail, Mailcow, etc.
