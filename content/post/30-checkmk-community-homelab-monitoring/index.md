---
slug: checkmk-community-homelab-monitoring
title: Checkmk PoC to monitor my homelab
description: I test Checkmk Community on Proxmox, Docker and UniFi, from a native install to a Compose stack that sends real Portainer alerts through Ntfy.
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

I already have [Ntfy sending notifications to my phone]({{< ref "post/5-notification-system-gotify-vs-ntfy" >}}). What's missing is something to tell it that a host is down or a container has stopped, and a place to look at the metrics afterwards.

I want to compare Checkmk Community and Zabbix before I pick a monitoring tool for my homelab. I start with Checkmk because its interface looks easier to get into.

For this proof of concept, I pick a Proxmox node, the VM running my Docker applications, a UniFi switch and an access point. I also want to see whether Checkmk can tell me about an individual container. The Docker VM can be perfectly healthy while Portainer is doing absolutely nothing.

## Installation

### Native package

I first try Checkmk Community 2.5.0p19 on a dedicated Ubuntu VM. After downloading the DEB, I install it, verify the version and create a site. In Checkmk, a site is an instance with its own configuration and monitoring data.

```bash
sudo apt install ./check-mk-community-2.5.0p19_0.noble_amd64.deb
omd version
sudo omd create homelab_poc
```

The install works. What puts me off is having to track the DEBs and deal with site migrations myself. I'd considered a separate VM for Zabbix too. That's two guests to maintain before I've even picked a monitor. One VM with two Compose projects will do.

### Docker Compose

I use my [Ansible playbook to provision a new VM]({{< ref "post/28-provision-proxmox-vm-ansible" >}}), with 2 vCPUs, 8 GiB of RAM and a 50 GiB OS disk. I follow [Docker's Ubuntu instructions](https://docs.docker.com/engine/install/ubuntu/) to install Docker Engine and the Compose plug-in. This VM is separate from the Docker VM it will monitor, so I can stop the application runtime without stopping Checkmk too.

I put this `docker-compose.yml` in a `checkmk` directory on the monitoring VM:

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

The [official image](https://docs.checkmk.com/latest/en/introduction_docker.html) creates a site called `cmk`. The named volume at `/omd/sites` keeps its state when I replace the container. The `tmpfs` mount is for the site's temporary files, not its persistent data.

I set `CMK_PASSWORD` in a local `.env` next to the file and start the container:

```bash
sudo docker compose up
```

The web interface is on port `8080`, at `/cmk/`. I sign in as `cmkadmin` and land on a welcome page that points me to the next step.

![The Checkmk welcome page guides me through adding my first host.](images/checkmk-welcome-page.png)

## Monitor Proxmox

### Start with the API

I create a `Proxmox` folder and add a node. Checkmk can't reach the node from the monitoring VM's original VLAN, so I move the VM to the management network. The welcome wizard can help me add the host. It can't fix my VLAN choice. 😅

I give the [Proxmox API integration](https://docs.checkmk.com/latest/en/monitoring_proxmox.html) a dedicated account with the `PVEAuditor` role. In Checkmk, under `Setup` > `Agents` > `VM, cloud, container` > `Proxmox VE`, I add a rule for the node. When I switch the Checkmk host entry to a short name, I set the API address explicitly in the rule.

I rescan the host and click `Monitor undecided services`. That's two separate steps: discovery tells me what Checkmk found, and I choose what to monitor. There's one more click before the new checks go live. Under `Changes`, I select `Activate pending changes`. After that, I can see the API checks returning data.

### Add the agent

I get the Linux agent package from Checkmk and install it on the Proxmox node. In the host settings, I switch to `Configured API integrations and Checkmk agent` and run service discovery again. The second scan finds another 70 services. The API gives me the hypervisor's view. With the agent, I can also see what the operating system on the node is doing.

## Monitor Docker

### Connect the VM

I install the Checkmk agent on the application VM and allow the monitoring VM to reach it on TCP `6556`. I use the same host name in Checkmk as the VM has in Proxmox. That lets Checkmk attach data it already collected from the hypervisor to the VM's own service view. Checkmk calls this *piggyback* data.

### Discover containers

The agent can report on the VM, but I need the `mk_docker.py` plug-in to get Docker data. I take it from the Checkmk agent download page, place it in `/usr/lib/check_mk_agent/plugins/` and make it executable. I install the Python Docker module and use `/etc/check_mk/docker.cfg` to identify containers by name instead of ID. I also remove `docker_node_disk_usage` from the configuration's skip list.

A rescan now finds Docker services on the VM. To make each container visible on its own, I create a `Docker` folder with no IP or agent and tell it to expect piggyback data. The agent runs on the VM. I don't need one inside every container.

![The Docker folder expects piggyback data instead of connecting to an agent or an IP for each container.](images/checkmk-host-docker-folder.png)

I get the running container names from the application VM:

```bash
docker ps --format "table {{.Names}}"
```

In the `Docker` folder, I open `Hosts` > `Import hosts via CSV file`, paste the names, and enable `Perform automatic service discovery`. I review the import, choose `Monitor undecided services`, then activate the changes.

![The import action lives in the Docker folder's Hosts menu.](images/checkmk-host-import-csv.png)

✅ One import gives me 46 container hosts. I can check the individual containers now, but I still have to add a host when I launch a new one. The import automates **service discovery for the hosts I supply**. Automatically creating those hosts from the piggyback data is [dynamic host management](https://docs.checkmk.com/latest/en/monitoring_docker.html), which is a commercial feature. I'd also prefer to group these checks by Compose stack rather than browse a flat list of containers.

## Monitor UniFi

In UniFi I enable SNMPv3 under `Settings` > `CyberSecure` > `Traffic Logging`. The interface warns that it requires a UniFi gateway. I don't have one, but I can still enable SNMP and add my switch and access point.

I set the shared SNMPv3 settings on a `UniFi` folder in Checkmk. The two hosts inherit those settings, so I only have to enter their addresses separately. A network scan is an option, but for two devices I go to the trouble of typing them in.

## Send an alert to Ntfy

Checkmk needs a way to send the alert to Ntfy. I use the community [cmk2ntfy package](https://exchange.checkmk.com/p/cmk2ntfy). From the Checkmk Compose directory I open a shell as the site user:

```bash
docker compose exec checkmk su - cmk
```

Inside the site, I download version `1.2.1`, inspect it and enable it:

```bash
curl -O https://exchange.checkmk.com/packages/cmk2ntfy/2772/cmk2ntfy-1.2.1.mkp
mkp inspect cmk2ntfy-1.2.1.mkp
mkp add cmk2ntfy-1.2.1.mkp
mkp enable cmk2ntfy 1.2.1
```

I give Checkmk its own Ntfy token with write access to the `monitoring` topic. In `Setup` > `Events` > `Notifications`, I add the `cmk2ntfy` parameters and change the default notification rule to use them instead of email. `Test notifications` gets a message to my phone. Now I want to see what happens when something actually stops.

### Stop Portainer

I first try `docker compose down` in the Portainer stack. That removes the container, which isn't quite the failure I'm trying to observe. For the next attempt I leave the container around in the stopped state:

```bash
docker compose stop
```

✅ This time I get two notifications. The Portainer host is `DOWN` and its Docker container status is `CRITICAL`. Both tell me the container exited. Other alerts are coming through too, so the default rule will need some tuning if I want to keep my phone quiet.

![The two Portainer alerts in Ntfy. The screenshot is cropped to show only this test.](images/checkmk-ntfy-portainer-alerts-crop.webp)

## Conclusion

Checkmk Community gets me from an empty site to a real phone alert. I can bring Proxmox's view of a guest together with what its own agent sees, and put the switch and access point in the same tool. The difference between discovering services and activating them takes a moment to learn, but I like being able to review what I've added before it goes live.

The part I'd want to revisit is Docker. Importing 46 names once is manageable. Remembering to update the list every time I change the lab is a different job. That's the workflow I want to pay attention to in the next proof of concept.
