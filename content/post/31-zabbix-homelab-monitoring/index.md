---
slug: zabbix-homelab-monitoring
title: Zabbix PoC to monitor my homelab
description: I run Zabbix 8.0 with Docker Compose, collect Proxmox and UniFi metrics, discover containers, and test Ntfy alerts and the Zabbix mobile app.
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

I'm testing Zabbix as a proof of concept to see how it compares with Checkmk Community for monitoring my homelab. I've been meaning to learn Zabbix because it's used in industry, but getting it installed is only the first test. I want to see what it takes to bring in my Proxmox cluster, the VM running my Docker applications, and the switch and access point that connect them.

I'm giving Zabbix 8.0 the same targets I used for Checkmk Community. I also have a failure in mind: stop Portainer and see whether an alert gets to my phone through [Ntfy]({{< ref "post/5-notification-system-gotify-vs-ntfy" >}}). That gives me a way to test the monitoring instead of simply admiring the dashboard.

## Installation

### The monitoring VM

I use a dedicated Ubuntu VM with Docker Engine and the Compose plug-in. I provisioned it in Proxmox with [Ansible and Semaphore]({{< ref "post/28-provision-proxmox-vm-ansible" >}}), with 2 vCPUs, 8 GiB of RAM and a 50 GiB OS disk. Checkmk can keep running on this VM while I try Zabbix. The two stacks have separate data and networks, and neither runs on the Docker VM I'm about to monitor.

### Docker Compose

I put this `docker-compose.yml` in a `zabbix` directory. I use the [Zabbix 8.0 container images](https://www.zabbix.com/documentation/8.0/en/manual/installation/install/containers) with PostgreSQL 16:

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

This stack has a one-off service called `db-init`. It waits for the PostgreSQL health check and runs `init_db_only`. The Zabbix server and web frontend wait for that service to complete successfully. I expect `db-init` to exit rather than keep running with the rest of the stack.

I set `POSTGRES_DB`, `POSTGRES_USER`, and `POSTGRES_PASSWORD` in a local `.env` next to the file, then start the stack:

```bash
sudo docker compose up
```

The database keeps its data in `postgres_data` and doesn't publish a port on the VM. The web frontend is on `8081`, which leaves `8080` free for Checkmk. Once the stack is up, I can sign in to Zabbix in my browser.

![The Zabbix frontend is ready on port 8081.](images/zabbix-login-page.png)

## Monitor Proxmox

### Cluster via the API

I create a dedicated Proxmox account with the `PVEAuditor` role and give Zabbix an API token. In `Data collection` > `Hosts`, I create a host, attach [Proxmox VE by HTTP](https://www.zabbix.com/integrations/proxmox), and set its macros:

- **`{$PVE.URL.HOST}` and `{$PVE.URL.PORT}`**: Where the Zabbix server can reach the Proxmox API.
- **`{$PVE.TOKEN.ID}` and `{$PVE.TOKEN.SECRET}`**: The token ID and secret for the monitoring account.

In `Monitoring` > `Latest data`, I see 217 items for the API host in my first check. I originally name the host after the node I pointed it at. Once I look through the data, I realise much of it is about the entire cluster. I rename the entry and point the template at the cluster endpoint instead.

![The Proxmox template shows quorum, the state of each node and cluster resource usage.](images/zabbix-proxmox-dashboard.png)

### Node via Agent 2

The API dashboard gives me the cluster view. For the operating system on the node itself, I install `zabbix-agent2` from the official Zabbix repository. In `/etc/zabbix/zabbix_agent2.conf`, I set `Server` to the monitoring server and `Hostname` to the node's name, then restart the agent.

I create a separate host with an agent interface for the node in Zabbix. The agent becomes available and its Linux dashboard starts filling in. Now I can look at the node's own metrics without mixing them up with the API view of the cluster.

## Monitor Docker

### Agent access

My Docker VM is on Rocky Linux 9. I use `dnf` to install Agent 2 from the Zabbix repository, set `Server` and `Hostname` for this VM, and restart the agent. I allow the monitoring server to reach the agent on TCP `10050`. At that point I get the VM's Linux metrics, but still nothing about the individual containers.

For this test I add the `zabbix` user to the `docker` group so Agent 2 can query the socket. That gives the user broad control through Docker, not read-only access. Before touching the Zabbix frontend, I try the check as the same user the agent runs under:

```bash
sudo usermod -aG docker zabbix
sudo systemctl restart zabbix-agent2
sudo -u zabbix zabbix_agent2  -t docker.ping
```

```text
docker.ping                                   [s|1]
```

✅ The `1` tells me the agent can reach Docker. If this check fails locally, attaching a template isn't going to fix the socket permissions.

### Discover containers

On the Docker VM's host entry, I attach a second template, `Docker by Zabbix agent 2`. I open its discovery rules and run `Containers discovery` rather than waiting for its next scheduled run.

![I run the container discovery rule on the Docker VM instead of creating hosts for the containers.](images/zabbix-host-docker-discovery.png)

Then I go back to `Monitoring` > `Latest data`, select the VM, and filter by container. The template creates items and triggers for the containers under the existing host. There's no batch of host entries to maintain when the list of containers changes. I can use a template that already knows how to discover them.

## Monitor UniFi

I use SNMPv3 for the switch and access point. In UniFi, it lives under `Settings` > `CyberSecure` > `Traffic Logging`. The gateway warning doesn't stop me from enabling SNMP in this lab, even though I don't have a UniFi gateway.

In Zabbix I create a `UniFi` host group and attach `Network Generic Device by SNMP` to the switch. I set its SNMP interface to version 3 and use the `{$UNIFI.SNMPV3.PASSWORD}` macro for the password. Once the switch is set up, I clone its host entry for the access point and change the address.

## Send an alert to Ntfy

### Import the media type

I [download the Ntfy media type](https://github.com/PaulSorensen/zabbix-ntfy) and import `ntfy.yaml` under `Alerts` > `Media types`. The media type tells Zabbix how to send a message. There's still a user and an action to configure before it will send one for a problem.

![I import the Ntfy YAML under Media types.](images/zabbix-import-media-types.png)

I give Zabbix a dedicated Ntfy token with write access to my `monitoring` topic. In the media type I set the Ntfy server URL and the topic, and use `{$NTFY_ZABBIX_TOKEN}` to reference the token. For the built-in media test I enter the token directly because the macro doesn't expand in that test. The notification arrives, so I know Zabbix can reach Ntfy.

### Test a problem

Under `Users` > `Users`, I add the Ntfy medium to my user. I then edit the `Report problems to Zabbix administrators` trigger action under `Alerts` > `Actions` > `Trigger actions`. The media test only checks delivery. The trigger action is what makes a real problem send a message.

From the Portainer Compose directory on my application VM, I stop the container so it's still there for Agent 2 to inspect:

```bash
docker compose stop
```

✅ The alert arrives in under 20 seconds. That's one run, not a speed comparison. What I wanted to confirm is that a stopped container gets me a phone notification from Zabbix, without pressing a test button in the UI.

## Try the mobile app

The [official Zabbix app](https://www.zabbix.com/documentation/8.0/en/app) comes out while I'm testing. I install it on Android, add the bridge adapter to the Compose stack and accept the adapter's license. After recreating the stack, I open `Users` > `Devices` in Zabbix, add a device for my user, and scan the QR code with the app.

Now I can see recent problems and create filters by host, severity, or time range. That's a different use from Ntfy. With Ntfy I receive a message about a problem. In the Zabbix app I can open a view of recent problems and decide what to look at.

![Pairing the phone, viewing recent problems and setting a filter in the Zabbix app.](images/zabbix-mobile-app.png)

⚠️ The app connects through Zabbix's hosted Bridge. The monitoring server itself is still self-hosted, and the Ntfy alerts I tested don't go through the Bridge. I used the app to view problems and create filters. The Portainer notification test was through Ntfy, not native app push.

## Conclusion

I now have Zabbix collecting metrics from Proxmox, Docker and UniFi, and it can tell me when Portainer stops. There are several services to bring up before I get to the frontend, but once the Docker template is in place, I can see container metrics without adding a host for every container. That's the part of this test I expect to use every time I change the application VM.
