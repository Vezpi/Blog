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

I already have [Ntfy sending notifications to my phone]({{< ref "post/5-notification-system-gotify-vs-ntfy" >}}). What's missing is one self-hosted tool to notice when something breaks and keep enough history for me to see what happened. Checkmk Community looks easier to get into, and I want to learn Zabbix because it's used in industry. I try both before picking one.

I run Checkmk Community 2.5.0p19 and Zabbix 8.0 as separate Compose projects on the same VM. I give them the same targets: a Proxmox node, the VM running my Docker applications, its containers, and a UniFi switch and access point. I also stop Portainer in each test to see whether I get a real alert on my phone.

## What I tested

### First checks

Checkmk gets me to the first check with less setup. One container gives me a site, and the welcome page shows me where to add my first host. Once I've discovered services and selected the ones I want, I still need to activate the pending changes. That extra step gives me a chance to review what will go live.

Zabbix takes more work to start: PostgreSQL, a one-off database initialization service, a server and a frontend. Once it's running, I attach the Proxmox HTTP template and get a cluster dashboard without building one myself. Both tools give me API and agent data. In Checkmk, I can see what Proxmox knows about a VM right on that VM's service page. In my Zabbix setup, I keep the API view of the cluster separate from the node's Linux metrics.

On the shared VM, I see the Checkmk container using more resources than the Zabbix containers combined. I didn't measure them under a controlled load, so I wouldn't use that observation to size either platform.

### New containers

With Checkmk Community, the Docker plug-in can collect data for individual containers, but I need a Checkmk host to display each one. The CSV import gets 46 container hosts in at once and discovers services for them. The next time I add a container, though, this setup won't create its host for me. That's what [dynamic host management](https://docs.checkmk.com/latest/en/monitoring_docker.html) does in the commercial editions.

In Zabbix, `Docker by Zabbix agent 2` discovers the containers for the VM I've already added. The template creates items and triggers under that host. I can filter by container without doing another import. A longer Compose file is a one-time job. Keeping a second list of containers is something I'd have to do whenever a stack changes.

### Phone alerts

✅ Both tools get a real Portainer alert to my phone through Ntfy. With Checkmk I get two notifications for the same stop: the Portainer host is `DOWN` and its container status is `CRITICAL`. The default rule sends other alerts too, so I'd tune it before relying on it every day. Zabbix delivers its alert in under 20 seconds in one run. I don't have timings for both tools under the same conditions, so that's not a speed comparison.

I also try the [Zabbix Android app](https://www.zabbix.com/documentation/8.0/en/app). I can look at recent problems and filter them without opening the full web interface.

⚠️ The app uses Zabbix's hosted Bridge. That's a dependency for the app, not for the self-hosted server or for the Ntfy alerts I tested.

## What I checked in the docs

The tests tell me how both tools behave on a few hosts. Before picking one, I also look up the jobs I'd be doing after the initial setup. I didn't test these workflows in either proof of concept.

- **New hosts**: My provisioning playbook could use the [Checkmk REST API](https://docs.checkmk.com/latest/en/rest_api.html) to create a host, discover its services and activate the changes. With [Zabbix active agent autoregistration](https://www.zabbix.com/documentation/8.0/en/manual/discovery/auto_registration), the agent can send metadata that a rule uses to assign templates and host groups. This is separate from the Docker discovery I tested.
- **Planned downtime**: Checkmk Community can [schedule downtime](https://docs.checkmk.com/latest/en/basics_downtimes.html), but built-in automatic recurrence requires a commercial edition. Zabbix can [repeat a maintenance window](https://www.zabbix.com/documentation/8.0/en/manual/events/maintenance), keep collecting data and limit which problems it suppresses by tag.
- **AI access**: Checkmk Community has a REST API, but the [official Checkmk MCP server](https://docs.checkmk.com/latest/en/mcp.html) requires a commercial edition. Zabbix 8.0 has a [self-hosted MCP server](https://www.zabbix.com/documentation/8.0/en/manual/concepts/mcp_server). I'd restrict its tools and API permissions before using it for read-only troubleshooting.
- **Docker upgrades**: Checkmk can [update the site at startup](https://docs.checkmk.com/latest/en/update.html) when a replacement container gets the existing site volume. With a [Zabbix container upgrade](https://www.zabbix.com/documentation/8.0/en/manual/installation/upgrade/containers), I'd need to coordinate the server and frontend images and check for a database schema upgrade.

## Conclusion

Both tools monitor the gear I picked and get an alert to my phone when I stop Portainer. I'm going with **Zabbix** because I get more of the features I want without a commercial edition. Docker discovery is the one I can already see myself using every time I add an application. The mobile app is a bonus if I'm happy to use the Bridge.

For production, I plan to install Zabbix from its official packages on a new, dedicated VM. I'll start with a clean installation and leave the Docker PoC data behind. The point of the two stacks was to help me choose what to run, not to give me two more things to maintain.
