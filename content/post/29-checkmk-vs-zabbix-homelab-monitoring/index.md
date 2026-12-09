---
slug: checkmk-vs-zabbix-homelab-monitoring
title: Checkmk vs Zabbix for my homelab monitoring
description: I tested Checkmk Community and Zabbix on the same homelab gear, compared Docker discovery and phone alerts, and picked Zabbix for production.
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

I already have [Ntfy sending notifications to my phone]({{< ref "post/5-notification-system-gotify-vs-ntfy" >}}). Now I want something that can tell Ntfy when a container has stopped, a host is down, or a switch is reporting errors. I also want to see what happened before the alert. A graph of the last few hours gives me more to work with than a message that says something is broken now.

I'd like one self-hosted tool to monitor the lab without a subscription or a required cloud service. I want to learn **Zabbix** because it's used in industry, and **Checkmk Community** looks easier to get into. I set them both up and give them the same targets: a Proxmox node, the VM running my Docker applications, its containers, and a UniFi switch and access point.

## Prepare the VM

### Checkmk from a package

I start with a dedicated Ubuntu VM and install the Checkmk Community 2.5.0p19 DEB. Once the package is on the VM, I check the installed version and create a site. A site is an independent Checkmk instance with its own configuration and monitoring data.

```bash
sudo apt install ./check-mk-community-2.5.0p19_0.noble_amd64.deb
omd version
sudo omd create homelab_poc
```

The install works. What puts me off is having to track the DEBs and deal with site migrations myself. I'd considered a separate VM for Zabbix too. That's two guests to maintain before I've even picked a monitor. One VM with two Compose projects will do.

### Docker on a shared VM

I use my [Ansible playbook to provision a new VM]({{< ref "post/28-provision-proxmox-vm-ansible" >}}), with 2 vCPUs, 8 GiB of RAM, and a 50 GiB OS disk. I follow [Docker's Ubuntu instructions](https://docs.docker.com/engine/install/ubuntu/) to install Docker Engine and the Compose plug-in.

The monitoring VM has its own Docker runtime. Stopping Docker on my application VM won't stop the monitors. Checkmk and Zabbix each get their own Compose network and persistent storage, but they still share a VM and the underlying Proxmox cluster. If that VM goes down, I lose both monitors.

## Checkmk Community

### Installation

I put this `docker-compose.yml` in a `checkmk` directory on the monitoring VM. The [official Checkmk image](https://docs.checkmk.com/latest/en/introduction_docker.html) starts a site called `cmk`. I keep its data in a named volume mounted at `/omd/sites`, so replacing the container doesn't mean starting the site from scratch.

```yaml
name: checkmk-poc

services:
  checkmk:
    image: checkmk/check-mk-community:2.5.0p19
    environment:
      - TZ=Europe/Paris
      - CMK_PASSWORD=${CMK_PASSWORD}
    ports:
      - "8080:5000"
    volumes:
      - checkmk_sites:/omd/sites
    tmpfs:
      - /opt/omd/sites/cmk/tmp:uid=1000,gid=1000
    restart: unless-stopped

volumes:
  checkmk_sites:
    name: checkmk-poc-sites
```

I set `CMK_PASSWORD` in a local `.env` next to the Compose file, then start the container:

```bash
sudo docker compose up
```

The web interface is on port `8080`, with the site at `/cmk/`. I sign in as `cmkadmin` and Checkmk shows me what to do next.

![The Checkmk welcome page guides me through adding my first host.](images/checkmk-welcome-page.png)

### Proxmox

I create a `Proxmox` folder in Checkmk and add my first node. The monitoring VM can't reach it from the original VLAN, so I move the VM to the management network. The welcome wizard is helpful, but it can't fix my VLAN choice. 😅

For the [Proxmox API integration](https://docs.checkmk.com/latest/en/monitoring_proxmox.html), I create a dedicated account with the `PVEAuditor` role. Back in Checkmk, I add a Proxmox VE rule under `Setup` > `Agents` > `VM, cloud, container`. I rescan the host and tell Checkmk to monitor the services it found.

One detail I have to get used to: adding a service to the configuration doesn't make it live yet. I still have to click `Activate pending changes`. Once I do, the API checks start returning data. I then install the Checkmk agent on the node and select `Configured API integrations and Checkmk agent`. The next scan finds another 70 services, this time about the node itself.

### Docker containers

I install the Checkmk agent on my Docker VM too. I give the host the same name it has in Proxmox, so Checkmk can attach the metrics it already collected from the hypervisor. Checkmk calls this *piggyback* data.

To see inside Docker, I add the `mk_docker.py` agent plug-in and its Python Docker dependency. I configure it to use container names instead of IDs. A rescan gives me Docker stats on the VM, but to see each container's status I need to add the containers as Checkmk hosts.

I grab their names with:

```bash
docker ps --format "table {{.Names}}"
```

I paste the list into `Import hosts via CSV file` in my `Docker` folder and enable automatic **service discovery** for the imported hosts. One import gives me 46 container hosts. I can monitor all of them after activating the changes, but running a new container won't add another host to that list. Checkmk's [dynamic host management](https://docs.checkmk.com/latest/en/monitoring_docker.html) can do that in the commercial editions. I'm testing Community.

### UniFi

I enable SNMPv3 in UniFi and put the SNMP settings on a `UniFi` folder in Checkmk. I only have a switch and an access point to add, so I enter the two devices by hand instead of running a network scan.

### Ntfy alerts

I install [cmk2ntfy](https://exchange.checkmk.com/p/cmk2ntfy) with `mkp` inside the Checkmk site. In Ntfy I give Checkmk its own token and write access to the `monitoring` topic. Back in `Setup` > `Events` > `Notifications`, I add the `cmk2ntfy` parameters and change the default rule to use it instead of email.

A test notification arrives on my phone. For the real test, I stop Portainer on the application VM. I first use `docker compose down`, which removes the containers. That's not quite the test I want, so I use `docker compose stop` instead. Now the container is still there for Checkmk to report as exited.

✅ This time I get two notifications. The Portainer host is `DOWN` and its Docker container status is `CRITICAL`. Other alerts are coming through too, so the default rule will need some tuning if I want to keep my phone quiet.

![The two Portainer alerts in Ntfy. The screenshot is cropped to show only this test.](images/checkmk-ntfy-portainer-alerts-crop.webp)

## Zabbix

### Installation

I keep Checkmk running and create a separate `zabbix` directory on the same VM. With [Zabbix 8.0 in Docker](https://www.zabbix.com/documentation/8.0/en/manual/installation/install/containers), there are a few more pieces to start. PostgreSQL has to be ready before `db-init` creates the schema. The server and web frontend both wait for that job to finish successfully.

Here's the `docker-compose.yml` from the PoC:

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

I set `POSTGRES_DB`, `POSTGRES_USER`, and `POSTGRES_PASSWORD` in a local `.env` in the Zabbix directory and run `sudo docker compose up` there. PostgreSQL keeps its data in `postgres_data` and doesn't publish a port on the VM. The web frontend does, so I can sign in on `8081` without moving Checkmk off `8080`.

![The Zabbix web frontend is reachable on port 8081, while Checkmk keeps port 8080.](images/zabbix-login-page.png)

### Proxmox

I give Zabbix its own Proxmox API token and create a host with the [Proxmox VE by HTTP template](https://www.zabbix.com/integrations/proxmox). I fill in the API settings in the host's macros. When I open `Monitoring` > `Latest data`, I can see that a lot of what comes back describes the whole cluster. I switch the API entry to my cluster endpoint and use a separate host entry for the node itself.

![The Proxmox template gives me a cluster dashboard with quorum, node status and resource usage.](images/zabbix-proxmox-dashboard.png)

For the node entry, I install `zabbix-agent2` from the Zabbix repository. I set `Server` and `Hostname` in `/etc/zabbix/zabbix_agent2.conf`, then restart the agent. I can now look at the node's Linux metrics separately from the cluster dashboard.

### Docker discovery

I install Agent 2 on the Docker VM as well. To read container metrics, it needs access to the Docker socket. For this PoC, I add the `zabbix` user to the `docker` group. That grants broad access to the host through Docker, so I wouldn't treat it as a read-only permission.

I check that Agent 2 can talk to Docker before configuring anything in the frontend:

```bash
sudo -u zabbix zabbix_agent2  -t docker.ping
```

```text
docker.ping                                   [s|1]
```

I attach `Docker by Zabbix agent 2` to the Docker VM and run `Containers discovery`. This time there's no list of names to copy. I can open `Monitoring` > `Latest data`, select the VM, and filter by container. When I add a container later, the template can pick it up on a discovery run.

![I run the container discovery rule on the Docker VM instead of creating a host per container.](images/zabbix-host-docker-discovery.png)

### UniFi

I reuse the SNMPv3 setup on the same switch and access point. In Zabbix, I create a `UniFi` host group and attach `Network Generic Device by SNMP` to the switch. I clone that host entry for the access point and change its interface settings.

### Ntfy alerts

In Zabbix, I [import an Ntfy media type](https://github.com/PaulSorensen/zabbix-ntfy) under `Alerts` > `Media types`. I give Zabbix its own Ntfy token for the same topic and use the `{$NTFY_ZABBIX_TOKEN}` macro to reference it in the media type. For the built-in media test I enter the token directly, because the macro doesn't expand in that test.

Then I add the media type to my user and configure the trigger action to send problems to Ntfy. I stop Portainer again with `docker compose stop`.

✅ The alert arrives in under 20 seconds. That's one run, not a speed comparison. What I wanted to confirm is that a stopped container gets me a phone notification from either tool.

### Mobile app

The [official Zabbix app](https://www.zabbix.com/documentation/8.0/en/app) comes out while I'm testing. I install it on Android, add the bridge adapter to the Compose stack and pair the device by scanning a QR code from Zabbix. I can see recent problems and create my own filters.

![Pairing the phone, viewing recent problems and setting a filter in the Zabbix app.](images/zabbix-mobile-app.png)

⚠️ The app connects through Zabbix's hosted Bridge. The monitoring server itself is still self-hosted, and my Ntfy alerts don't go through the Bridge. The app is useful, but I can leave it out if I want the monitoring setup to stay independent of that service.

## Comparison

### Setup and discovery

Checkmk gets me to the first check with less setup. One container is enough, and the welcome page points me to the right places. The work shifts once the tools are running. Zabbix makes me set up a database and a frontend, but it doesn't need a fresh list from me every time I add containers.

On the shared VM I see the Checkmk container using more resources than the Zabbix containers combined. I didn't measure them under a controlled load, so I wouldn't use that observation to size either platform.

### Onboarding and maintenance

The PoCs cover my first few hosts. Before picking a tool, I also check the docs for things I haven't tried yet:

- **New hosts**: My provisioning playbook could use the [Checkmk REST API](https://docs.checkmk.com/latest/en/rest_api.html) to create a host, discover its services and activate the changes. With [Zabbix active agent autoregistration](https://www.zabbix.com/documentation/8.0/en/manual/discovery/auto_registration), the agent can send metadata that a rule uses to assign templates and host groups. This is separate from the Docker discovery I tested.
- **Planned downtime**: Checkmk Community can [schedule downtime](https://docs.checkmk.com/latest/en/basics_downtimes.html), but built-in automatic recurrence requires a commercial edition. Zabbix can [repeat a maintenance window](https://www.zabbix.com/documentation/8.0/en/manual/events/maintenance), keep collecting data and limit which problems it suppresses by tag.
- **AI access**: Checkmk Community has a REST API, but the [official Checkmk MCP server](https://docs.checkmk.com/latest/en/mcp.html) requires a commercial edition. Zabbix 8.0 has a [self-hosted MCP server](https://www.zabbix.com/documentation/8.0/en/manual/concepts/mcp_server). I'd restrict its tools and API permissions before using it for read-only troubleshooting. I didn't connect either tool to an assistant during the PoC.
- **Docker upgrades**: Checkmk can [update the site at startup](https://docs.checkmk.com/latest/en/update.html) when a replacement container gets the existing site volume. With a [Zabbix container upgrade](https://www.zabbix.com/documentation/8.0/en/manual/installation/upgrade/containers), I'd need to coordinate the server and frontend images and check for a database schema upgrade.

## Conclusion

Both tools monitor the gear I picked and get an alert to my phone when I stop Portainer. I'm going with **Zabbix** because I get more of the features I want without a commercial edition. Docker discovery is the one I can already see myself using every time I add an application. The mobile app is a bonus if I'm happy to use the Bridge.

For production, I plan to install Zabbix from its official packages on a new, dedicated VM. I'll start with a clean installation and leave the Docker PoC data behind. The point of the two stacks was to help me choose what to run, not to give me two more things to maintain.
