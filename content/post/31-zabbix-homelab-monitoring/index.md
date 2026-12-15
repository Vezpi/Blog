---
slug: zabbix-homelab-monitoring
title: Zabbix PoC to monitor my homelab
description: I test Zabbix 8.0 on the same homelab as Checkmk. I monitor Proxmox and UniFi, let Zabbix discover my Docker containers, and test alerts with Ntfy.
date: 2026-12-09
draft: true
tags:
  - docker
  - proxmox
  - ntfy
categories:
  - homelab
image: ""
---

## Intro

📖 In my [Checkmk proof of concept]({{< ref "post/30-checkmk-community-homelab-monitoring" >}}), I stopped Portainer and got an alert on my phone even though its VM was still running. Checkmk Community could monitor each container, but I had to create a host entry for each one. A CSV import took care of the first batch. What about the next container I deploy?

Zabbix is the other tool I shortlisted. I've wanted to learn it because it's used in industry, and it looks like it can give me checks, metrics and alerts in one place. For this second proof of concept, I give Zabbix 8.0 the same starting point:

- One Proxmox node
- The VM running my Docker applications
- The containers on that VM
- A UniFi switch and access point

I also repeat the Portainer test with [Ntfy]({{< ref "post/5-notification-system-gotify-vs-ntfy" >}}). I want to see whether Zabbix notices when the container stops and how much work it takes to get the container into monitoring in the first place.

## Installation

### The monitoring VM

I originally considered a VM for each PoC. After trying a native Checkmk install, I switched to Docker so I could run both tests without maintaining two guests. For Zabbix, I reuse the Ubuntu monitoring VM I provisioned with [Ansible and Semaphore]({{< ref "post/28-provision-proxmox-vm-ansible" >}}). It already has Docker Engine and the Compose plug-in, with 2 vCPUs, 8 GiB of RAM and a 50 GiB OS disk.

Checkmk stays on that VM. I give Zabbix its own Compose project, network and persistent data. The VM that runs Portainer is separate, so stopping Portainer doesn't stop either monitor.

### Docker Compose

On the monitoring VM, I create `~/zabbix` and put `docker-compose.yml` there. Checkmk gave me a web interface with one container. Here I use the [Zabbix 8.0 container images](https://www.zabbix.com/documentation/8.0/en/manual/installation/install/containers) for the server and web frontend, with PostgreSQL 16 behind them:

```yaml
name: zabbix-poc

services:
  postgres:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - postgres_data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 12
      start_period: 30s
    networks:
      - zabbix_net

  db-init:
    image: zabbix/zabbix-server-pgsql:8.0-alpine
    command: init_db_only
    restart: "no"
    environment:
      DB_SERVER_HOST: postgres
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    depends_on:
      postgres:
        condition: service_healthy
    networks:
      - zabbix_net

  server:
    image: zabbix/zabbix-server-pgsql:8.0-alpine
    restart: unless-stopped
    environment:
      DB_SERVER_HOST: postgres
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    depends_on:
      postgres:
        condition: service_healthy
      db-init:
        condition: service_completed_successfully
    networks:
      - zabbix_net

  web:
    image: zabbix/zabbix-web-nginx-pgsql:8.0-alpine
    restart: unless-stopped
    environment:
      DB_SERVER_HOST: postgres
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      ZBX_SERVER_HOST: server
      PHP_TZ: Europe/Paris
    depends_on:
      postgres:
        condition: service_healthy
      db-init:
        condition: service_completed_successfully
      server:
        condition: service_started
    ports:
      - "8081:8080"
    networks:
      - zabbix_net

volumes:
  postgres_data:
    name: zabbix-poc_postgres_data

networks:
  zabbix_net:
    name: zabbix-poc_net
```

💡 PostgreSQL has to pass its health check before `db-init` runs `init_db_only`. Once that setup finishes successfully, the server and web frontend can start. `db-init` is a one-off job, so seeing it exit successfully is expected.

I set `POSTGRES_DB`, `POSTGRES_USER` and `POSTGRES_PASSWORD` in a local `.env` next to the Compose file and keep it out of Git. From `~/zabbix` I start the stack:

```bash
sudo docker compose up
```

The named volume keeps PostgreSQL data between container replacements, and the database doesn't publish a port on the VM. I open the monitoring VM on port `8081`, leaving `8080` for Checkmk. The login page loads, and I can sign in and reach the dashboard.

![The Zabbix frontend is ready on port 8081.](images/zabbix-login-page.png)

## Monitor Proxmox

### Cluster via the API

I use a dedicated Proxmox monitoring account and an API token. In Zabbix, I go to `Data collection` > `Hosts` > `Create host`, attach the [Proxmox VE by HTTP](https://www.zabbix.com/integrations/proxmox) template and open the `Macros` tab:

- **`{$PVE.URL.HOST}` and `{$PVE.URL.PORT}`**: The address and port Zabbix uses to reach the Proxmox API.
- **`{$PVE.TOKEN.ID}` and `{$PVE.TOKEN.SECRET}`**: The monitoring account's API token ID and secret. The template documentation lists the API access the user and token need.

In `Monitoring` > `Latest data`, I filter on the new host and see 217 items in the first check. I named the host after the node I connected to, but the template gives me quorum, node status and resource usage across the cluster. I rename the host entry after the cluster and point the macros at the cluster endpoint on `443`. The template already includes a dashboard for this view.

![Three gauges from the Proxmox template's dashboard: cluster storage, memory and CPU usage.](images/zabbix-proxmox-dashboard-crop.webp)

### Node via Agent 2

For Linux metrics on the Proxmox node itself, I install Zabbix Agent 2. On the node, I run these commands as root to add the Zabbix repository for Debian 13 and install the package:

```bash
wget https://repo.zabbix.com/zabbix/8.0/release/debian/pool/main/z/zabbix-release/zabbix-release_latest_8.0+debian13_all.deb
dpkg -i zabbix-release_latest_8.0+debian13_all.deb
apt update
apt install zabbix-agent2
```

In `/etc/zabbix/zabbix_agent2.conf`, I set `Server` to the monitoring VM's address and `Hostname` to the node's name. Here I've replaced both with placeholders:

```ini
Server=monitoring.example
Hostname=proxmox-node
```

```bash
systemctl restart zabbix-agent2
```

Back in `Data collection` > `Hosts`, I create a second host for the node and attach `Linux by Zabbix agent`. I add an `Agent` interface with the node's address on TCP `10050`. The agent shows up as available in the host list, and the Linux dashboard starts filling in. I now have a separate place to look when I want to know what the node itself is doing.

## Monitor Docker

### Connect the VM

My Docker VM runs Rocky Linux 9, so this time I use the RPM repository. On the application VM, I run:

```bash
sudo rpm -Uvh https://repo.zabbix.com/zabbix/8.0/release/rocky/9/noarch/zabbix-release-latest-8.0.el9.noarch.rpm
sudo dnf install zabbix-agent2
sudo systemctl enable --now zabbix-agent2
```

I set `Server` and `Hostname` in the same agent configuration file, this time using the Docker VM's name for `Hostname`, and restart the service. I allow the monitoring VM to reach TCP `10050` on the application VM. In Zabbix, I add the VM as a host with an `Agent` interface and `Linux by Zabbix agent`, just as I did for the Proxmox node. I can see Linux metrics, but nothing about the containers yet.

### Discover containers

⚠️ For this PoC, I add the local `zabbix` user to the `docker` group so Agent 2 can query the Docker socket. That grants broad control over Docker on the VM, not read-only access to metrics. I restart the agent and test the check as the same user it runs under:

```bash
sudo usermod -aG docker zabbix
sudo systemctl restart zabbix-agent2
sudo -u zabbix zabbix_agent2  -t docker.ping
```

```text
docker.ping                                   [s|1]
```

✅ The `1` tells me the agent can reach Docker. If this check fails locally, attaching a template isn't going to fix the socket permissions.

On the Docker VM's host entry, I attach a second template, `Docker by Zabbix agent 2`. From the host list I open that VM's `Discovery rules`, tick `Containers discovery` and click `Execute now`.

![I select the container discovery rule and run it without waiting for its next scheduled check. Host names are hidden.](images/zabbix-docker-discovery-crop.webp)

I go back to `Monitoring` > `Latest data`, select the VM and filter by container. The template creates items and triggers under the Docker VM's host entry. I don't have to export a list from Docker and import it into Zabbix. When I add a container, the discovery rule can pick it up on a later run.

## Monitor UniFi

SNMPv3 is already enabled for the switch and access point from my Checkmk test. In UniFi, the setting is under `Settings` > `CyberSecure` > `Traffic Logging`. The interface warns that it requires a UniFi gateway, but I was able to enable it without one.

In `Data collection` > `Hosts`, I create a host for the switch, put it in a `UniFi` host group and attach `Network Generic Device by SNMP`. I add an `SNMP` interface for the switch on port `161` and set:

- **SNMP version**: `SNMPv3`
- **Security level**: `authPriv`
- **Authentication protocol**: `SHA1`
- **Privacy protocol**: `AES128`

I match the security name and passphrases to what I configured in UniFi. In my PoC, the authentication and privacy passphrase fields both reference `{$UNIFI.SNMPV3.PASSWORD}`. Then I clone the host for the access point and give it its own name and address instead of entering the same SNMP settings twice.

## Send an alert to Ntfy

### Import the media type

I download `ntfy.yaml` from the [community Ntfy integration](https://github.com/PaulSorensen/zabbix-ntfy) and use `Alerts` > `Media types` > `Import`. The media type defines how to send a message to Ntfy. I still have to tell Zabbix who gets it and when.

![Importing the Ntfy webhook from `ntfy.yaml`.](images/zabbix-ntfy-import-crop.webp)

On Ntfy I create a dedicated Zabbix user, give it write-only access to the `monitoring` topic and create a token for it. In Zabbix, I store the token as `{$NTFY_ZABBIX_TOKEN}` under `Administration` > `Macros`. I set `URL` to my Ntfy server address and `Token` to the macro in the imported media type.

💡 In the media type's `Test` dialog, I enter `monitoring` in `To` and provide the token directly. The token macro doesn't expand in that test. The message reaches my phone, so I know the webhook can deliver before I try an actual problem.

### Test a problem

Under `Users` > `Users`, I open my user's `Media` tab, add `ntfy` and set `Send to` to `monitoring`. Then I go to `Alerts` > `Actions` > `Trigger actions` and edit `Report problems to Zabbix administrators`. I add a `Trigger severity` condition using `Warning`. If you're setting up your own action, enable it and check that its [message operation](https://www.zabbix.com/documentation/8.0/en/manual/config/notifications/action/operation) reaches the user you just configured.

From the Portainer Compose directory on my application VM, I stop the container so it's still there for Agent 2 to inspect:

```bash
docker compose stop
```

✅ The Ntfy alert arrives in under 20 seconds in this run. That's not a benchmark. The useful part is that the alert came from a real problem on a container I never had to add as a host.

## Try the mobile app

The [official Zabbix app](https://www.zabbix.com/documentation/8.0/en/app) comes out while I'm testing, so I try it on Android. I add `bridge-adapter` to the Compose project and enable mobile devices on the server with `ZBX_ENABLEMOBILEDEVICES`. I point `ZBX_BRIDGEADAPTERURL` at the adapter and find the server ID it needs under `Reports` > `System information`. I accept the adapter's license before recreating the stack.

In the web UI I open `Users` > `Devices`, choose `Add device`, select my user and scan the QR code with the app. I can see recent problems and filter by host, severity or time range. With Ntfy I get a message about one problem. The app lets me look through recent problems without opening the full web interface.

![The setup instructions, recent problems view and filter form in the Zabbix Android app.](images/zabbix-mobile-app.png)

⚠️ The app connects through Zabbix's hosted Bridge, not directly to my server. That's an extra dependency for the app. The monitoring server and my Ntfy alerts work without it. I tested browsing and filtering in the app, not native push notifications.

## Conclusion

Zabbix takes more work to start than Checkmk did. I have a database to initialise and a server and frontend to connect before I can add a host. But once I'm in, I get a Proxmox cluster dashboard from a template and an Ntfy alert when Portainer stops.

Docker is where I notice the biggest difference. With Checkmk Community, getting the first batch of containers in is one import, but keeping that host list up to date is still my job. With Zabbix, I add the template to the VM once and let discovery do that work. That's the bit I care about every time I add an application.

Both PoCs can watch the gear I picked and get an alert to my phone. Next, I want to compare what it's like to keep them running once the first set of checks is in place.
