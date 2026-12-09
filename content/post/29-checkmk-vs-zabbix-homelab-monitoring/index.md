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

## Why two PoCs?

I already have [Ntfy for notifications]({{< ref "post/5-notification-system-gotify-vs-ntfy" >}}). That gives me a way to receive a message on my phone, but I still need something to notice when a container stops, a host goes down, or a switch starts reporting errors. I also want to look back at the metrics afterwards. The idea is to have one self-hosted monitoring platform for the lab without needing a subscription or a vendor cloud to run it.

Zabbix was on my list because I wanted to learn a tool used in industry. Checkmk caught my eye because its interface looked friendlier. Rather than pick one from the screenshots, I set up both and pointed them at the same gear: Proxmox, my Docker VM and its containers, and a UniFi switch and access point.

## One VM for both

I started with a native install of Checkmk Community 2.5.0p19. The package installed and I could create a Checkmk site, but keeping track of downloaded DEBs and site migrations didn't appeal to me for this experiment. I switched to the [official Checkmk Docker image](https://docs.checkmk.com/latest/en/introduction_docker.html) and used my [Ansible provisioning playbook]({{< ref "post/28-provision-proxmox-vm-ansible" >}}) to create a VM for both PoCs.

The VM had 2 vCPUs and 8 GiB of RAM. It ran outside my application Docker VM and Kubernetes, with a separate Compose project and persistent storage for each tool. If I stopped the application Docker runtime, I wouldn't take the monitoring runtime down with it. Both PoCs still shared a guest and the underlying Proxmox cluster though. This was isolation for testing, not high availability.

## Checkmk Community

### Hosts and services

Checkmk opens with a welcome page that walks you through adding a host. I started with a Proxmox node. The VM couldn't reach it from its original VLAN, so I moved the monitoring VM to my management network. The wizard can help me add a host, but it can't make my network decisions for me. 😅

![Checkmk's welcome page walks through folders, hosts, and the first configuration changes.](images/checkmk-welcome-page.png)

I added the Proxmox API integration, ran service discovery, selected the checks I wanted to monitor, then activated the pending changes. Installing the Checkmk agent on the same node surfaced another 70 services. The API and agent gave me different views, so I kept both. By matching the Docker VM's Checkmk hostname to its name in Proxmox, I could also see hypervisor data on the VM's own page. Checkmk calls that *piggyback* data.

### Docker containers

The Docker agent plug-in gave me some stats on the VM itself. For per-container checks, I had to create a Checkmk host for each container. I got 46 of them into Checkmk with one CSV import, ran discovery, and activated the changes. That got me the checks I wanted, but the next container I launched wouldn't be added by this setup. Checkmk can [create those hosts automatically](https://docs.checkmk.com/latest/en/monitoring_docker.html) through dynamic host management in its commercial editions. I was testing Community.

## Zabbix

### Cluster and node data

I ran Zabbix 8.0 on the same VM with a server, a web frontend, and PostgreSQL. I started with the [Proxmox VE by HTTP template](https://www.zabbix.com/integrations/proxmox). I originally attached it to a node, but much of the data described the whole cluster. I moved the API monitoring to a cluster entry and kept the individual node as a separate host with Zabbix Agent 2. The template came with a dashboard for the cluster, including its quorum and resource usage.

![The Zabbix Proxmox template shows quorum, node status, and resource usage together.](images/zabbix-proxmox-dashboard.png)

### Docker discovery

I installed Agent 2 on the Docker VM too, gave it access to the Docker socket, and attached `Docker by Zabbix agent 2`. The template discovered containers and added metrics and triggers under the Docker host. I could filter the latest data by container without creating a host entry for each one. That saves me from keeping a separate list of containers just to get them into monitoring.

![The Zabbix Docker template discovers containers directly under the Docker VM.](images/zabbix-host-docker-discovery.png)

I added the same UniFi switch and access point over SNMPv3 in both tools. In Checkmk I put the shared settings on a folder. In Zabbix I used the generic network device template and cloned the switch's host entry for the access point. Neither needed a separate agent on the network gear.

## Alerts on my phone

I used the same Ntfy topic for both tools. Checkmk got the [cmk2ntfy plug-in](https://exchange.checkmk.com/p/cmk2ntfy) and a notification rule. In Zabbix, I [imported an Ntfy media type](https://github.com/PaulSorensen/zabbix-ntfy), added it to my user, and set up a trigger action to send problems to it.

My first attempt in Checkmk used `docker compose down`, which removed the containers I was trying to check. I switched to `docker compose stop` for both tests so the container would still be there for the monitor to report as exited.

✅ Both tools got the alert to my phone. Checkmk sent two messages: the Portainer host was `DOWN` and its container status was `CRITICAL`. The rule was sending other alerts too, so it still needed tuning. Zabbix delivered its alert in under 20 seconds in this test. I didn't run a timed comparison.

### The Zabbix app

The [official Zabbix app](https://www.zabbix.com/documentation/8.0/en/app) came out while I was comparing the tools. I installed it on Android, added the bridge adapter to the PoC, and paired the phone with a QR code. I could see recent problems and set up my own filters.

![Pairing the phone, checking recent problems, and setting up a filter in the Zabbix app.](images/zabbix-mobile-app.png)

⚠️ The app connects through Zabbix's hosted Bridge, not directly to my server. That's an optional dependency for the app. The monitoring server itself is self-hosted, and the Ntfy route I tested doesn't use the Bridge.

## Day-to-day operations

Checkmk gave me the better starting point with its welcome wizard. Zabbix had more moving parts, but with the Docker template in place, the discovery rule did the work I'd done by hand in Checkmk. I saw the single Checkmk container using more resources than the Zabbix containers combined on this VM. I didn't run a controlled resource comparison, so I wouldn't use that to size another installation.

I read up on a few things I didn't exercise in either PoC:

- **Onboarding**: I could call the [Checkmk REST API](https://docs.checkmk.com/latest/en/rest_api.html) from my provisioning playbook to create a host, discover services, and activate the changes. Zabbix's [active agent autoregistration](https://www.zabbix.com/documentation/8.0/en/manual/discovery/auto_registration) could instead assign groups and templates based on metadata the agent sends.
- **Maintenance**: Checkmk Community can schedule downtime, but [built-in recurrence](https://docs.checkmk.com/latest/en/basics_downtimes.html) requires a commercial edition. Zabbix has [recurring maintenance windows](https://www.zabbix.com/documentation/8.0/en/manual/events/maintenance) and can keep collecting data while suppressing selected problems.
- **AI access**: Checkmk Community has the REST API, but the [official Checkmk MCP server](https://docs.checkmk.com/latest/en/mcp.html) requires a commercial edition. Zabbix 8.0 has an [official self-hosted MCP server](https://www.zabbix.com/documentation/8.0/en/manual/concepts/mcp_server). I'd want to restrict its tools and API permissions before using it for read-only troubleshooting. I didn't connect either tool to an assistant in the PoC.
- **Docker upgrades**: Checkmk can [update the site at startup](https://docs.checkmk.com/latest/en/update.html) when a replacement container mounts the existing site volume. A [Zabbix container upgrade](https://www.zabbix.com/documentation/8.0/en/manual/installation/upgrade/containers) means coordinating the server and frontend versions and accounting for any database schema upgrade.

## Why I picked Zabbix

Both tools monitored the gear I wanted and got a Portainer alert to my phone. I picked **Zabbix** because it gives me more of the features I want without a commercial edition. Docker discovery made the difference concrete: when I add a container, I don't want to remember to add it in my monitoring tool too. The mobile app is a bonus, even with its Bridge requirement.

For production, I'm going to install Zabbix from its official packages on a new, dedicated VM. The two Docker stacks were there to help me decide. I'm starting fresh rather than migrating the Zabbix PoC data.
