---
slug: checkmk-community-homelab-monitoring
title: Checkmk PoC to monitor my homelab
description: I test Checkmk Community to monitor my homelab. I set up checks for Proxmox, Docker and UniFi, then stop Portainer to see if Ntfy alerts me.
date: 2026-11-21
draft: false
tags:
  - checkmk
  - docker
  - proxmox
  - ntfy
categories:
  - homelab
image: cover-30.webp
---

## Intro

📖 I've had services in my homelab stop working without a single notification. The Docker VM can be up while an application inside it is down. And if a disk is slowly filling up, I'd rather see it coming than find out when a service can no longer write to it. I already use [Ntfy to get notifications on my phone]({{< ref "post/5-notification-system-gotify-vs-ntfy" >}}). Now I want something that tells Ntfy when there's a problem and keeps enough history for me to work out what happened.

I want one self-hosted tool for health checks, metrics and alerts across the lab. Uptime Kuma is geared towards endpoint checks and status pages, Dozzle towards container logs, and Beszel towards host and container metrics. I set those aside without installing them. Checkmk Community looks easier to get into, and I want to learn Zabbix because it's used in industry. Both look like they could cover the whole lab, so I give each a proof of concept before choosing.

I start with Checkmk. I pick a Proxmox node, the VM running my Docker applications and its containers, a UniFi switch and an access point. I also want to see if stopping Portainer gets an alert to my phone.

## Installation

### Native package

My first plan is to give Checkmk its own Ubuntu VM and install it directly on the guest. I download the Checkmk Community 2.5.0p19 DEB, install it, verify the version and create a site. In Checkmk, a site is an instance with its own configuration and monitoring data.

```bash
sudo apt install ./check-mk-community-2.5.0p19_0.noble_amd64.deb
omd version
sudo omd create homelab_poc
```

🔁 The install works, but I don't want to manage downloaded DEBs, keep track of the installed version and handle site migrations myself. I was also considering a separate VM for Zabbix. That's two guests to maintain before I've even picked a monitor. I move the tests to a new VM with Docker and run Checkmk and Zabbix side by side as separate Compose projects, each with its own network and volumes.

### Docker Compose

I use my [Ansible playbook to provision the shared monitoring VM]({{< ref "post/28-provision-proxmox-vm-ansible" >}}), with 2 vCPUs, 8 GiB of RAM and a 50 GiB OS disk. I follow [Docker's Ubuntu instructions](https://docs.docker.com/engine/install/ubuntu/) to install Docker Engine and the Compose plug-in. This VM is separate from the Docker VM it will monitor, so I can stop the application runtime without stopping Checkmk too.

I create a `checkmk` directory on the monitoring VM. The `docker-compose.yml` and the `.env` file go next to each other in that directory:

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

I set `CMK_PASSWORD` to a password of my own in `.env`, keep that file out of Git and run this from the `checkmk` directory:

```bash
sudo docker compose up
```

The web interface is on port `8080`, at `/cmk/`. I sign in as `cmkadmin` and land on a welcome page that points me to the next step.

![The Checkmk welcome page guides me through adding my first host.](images/checkmk-welcome-page.png)

## Monitor Proxmox

### Start with the API

I create a `Proxmox` folder and add a node. Checkmk can't reach the node from the monitoring VM's original VLAN, so I move the VM to the management network. The welcome wizard can help me add the host. It can't fix my VLAN choice. 😅

I give the [Proxmox API integration](https://docs.checkmk.com/latest/en/monitoring_proxmox.html) a dedicated account in the `Proxmox VE authentication server` realm. The integration needs the `PVEAuditor` role on `/`.

In Checkmk, I go to `Setup` > `Agents` > `VM, cloud, container` > `Proxmox VE` > `Add rule`. I enter the user's full login, including `@pve`, and its password, then use `Conditions` > `Folder` to limit the rule to `Proxmox`. When I switch the Checkmk host entry to a short name, I use `Specify Proxmox VE host via IP address` in the rule to tell the integration where to connect.

💡 I rescan the host and click `Monitor undecided services`. That's two separate steps: discovery tells me what Checkmk found, and I choose what to monitor. There's one more click before the new checks go live. Under `Changes`, I select `Activate pending changes`. After that, I can see the API checks returning data.

![The activation dialog is a separate step after service discovery. Screenshot cropped to the controls.](images/checkmk-activate-pending-changes-crop.webp)

### Add the agent

I get the DEB from `Setup` > `Agents` > `Linux` and install it on the Proxmox node. Here's the setup adapted to use `monitoring.example` in place of my Checkmk server:

```bash
curl -fLO http://monitoring.example:8080/cmk/check_mk/agents/check-mk-agent_2.5.0p19-1_all.deb
sudo apt install ./check-mk-agent_2.5.0p19-1_all.deb
```

Back in the node's host properties, under `Monitoring agents`, I set `Checkmk agent / API integrations` to `Configured API integrations and Checkmk agent`. I rescan, accept the new services and activate the changes. The second scan finds another 70 services. The API gives me the hypervisor's view. With the agent, I can also see what the operating system on the node is doing.

## Monitor Docker

### Connect the VM

The Docker VM uses the RPM, not the DEB I installed on Proxmox. I get it from the same agent download page and install it on the application VM. Again, `monitoring.example` stands in for the Checkmk server:

```bash
curl -fLO http://monitoring.example:8080/cmk/check_mk/agents/check-mk-agent-2.5.0p19-1.noarch.rpm
sudo dnf install ./check-mk-agent-2.5.0p19-1.noarch.rpm
```

I allow the monitoring VM to reach the agent on TCP `6556`. I create a `VM` folder in Checkmk and give the new host exactly the same name as the guest has in Proxmox. That lets Checkmk attach data it already collected from the hypervisor to the VM's own service view. Checkmk calls this *piggyback* data. If the matching name doesn't resolve on your network, set the address separately in the host properties rather than changing the name.

### Discover containers

The agent can report on the VM, but I need `mk_docker.py` to get Docker data. On the Checkmk agent download page, I open `Plug-ins` and copy the link for `mk_docker.py`. I also get the example `docker.cfg` from Checkmk. Here's the installation adapted to use a placeholder server and an explicit destination filename for the plug-in:

```bash
sudo curl -fL -o /usr/lib/check_mk_agent/plugins/mk_docker.py http://monitoring.example:8080/cmk/check_mk/agents/plugins/mk_docker.py
sudo chmod 755 /usr/lib/check_mk_agent/plugins/mk_docker.py
sudo curl -fL -o /etc/check_mk/docker.cfg http://monitoring.example:8080/cmk/check_mk/agents/cfg_examples/docker.cfg
sudo dnf install epel-release
sudo dnf install python3-docker
```

ℹ️ In `/etc/check_mk/docker.cfg`, I set `container_id: name` and remove `docker_node_disk_usage` from the skip list. Using names matters here. I'm about to import names from `docker ps`, and the imported Checkmk hosts need to match what the plug-in reports.

A rescan now finds Docker services on the VM. To make each container visible on its own, I create a `Docker` folder and set these defaults for the hosts I'll import:

- **IP address family**: `No IP`.
- **Checkmk agent / API integrations**: `No API integrations, no Checkmk agent`.
- **Piggyback**: `Always use and expect piggyback data`.

For the checks I want, the agent on the VM is enough. I don't need one inside every container.

![The Docker folder expects piggyback data instead of connecting to an agent or an IP for each container.](images/checkmk-host-docker-folder.png)

I get the running container names from the application VM:

```bash
docker ps --format "table {{.Names}}"
```

In the `Docker` folder, I open `Hosts` > `Import hosts via CSV file` and paste the output from `docker ps`. I enable `Perform automatic service discovery`, click `Upload` and check the preview before clicking `Import`. In the bulk discovery screen I select `Monitor undecided services` and click `Start`. Then I activate the changes.

![The import action lives in the Docker folder's Hosts menu.](images/checkmk-host-import-csv.png)

✅ One import gives me 46 container hosts. I can check the individual containers now, but I still have to add a host when I launch a new one. The import automates **service discovery for the hosts I supply**. Automatically creating those hosts from the piggyback data is [dynamic host management](https://docs.checkmk.com/latest/en/monitoring_docker.html), which is a commercial feature. I'd also prefer to group these checks by Compose stack rather than browse a flat list of containers.

![Health, status and resource checks on one imported container host. Screenshot cropped to the service names and states.](images/checkmk-container-service-states-crop.webp)

If you also want the container's *host state* to follow its Docker status, the [Checkmk Docker guide](https://docs.checkmk.com/latest/en/monitoring_docker.html#_monitoring_the_host_state) explains the rule to use: set `Host check command` to use the `Docker container status` service and scope the rule to the `Docker` folder. This is separate from discovering the service itself.

## Monitor UniFi

In UniFi I enable SNMPv3 under `Settings` > `CyberSecure` > `Traffic Logging`. The interface warns that it requires a UniFi gateway. I don't have one, but I can still enable SNMP and add my switch and access point.

In Checkmk, I create a `UniFi` folder with `No API integrations, no Checkmk agent`. I set `SNMP` to `SNMPv2 or v3` and choose `Credentials for SNMPv3 with authentication and privacy (authPriv)` under `SNMP credentials`. I use the security name and passphrases I set in UniFi and match the authentication and privacy protocols. In my PoC those are `SHA-1 (SHA-96)` and `AES-128`.

![The UniFi folder uses SNMPv3 with authentication and encryption. Screenshot cropped to exclude the credential fields.](images/checkmk-unifi-snmpv3-settings-crop.webp)

The switch and access point inherit those settings. I add each host with its own address, discover its services and activate the changes. A network scan is an option, but for two devices I go to the trouble of typing them in.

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

On the Ntfy side, I use a dedicated user with write-only access to the `monitoring` topic and [create a token](https://docs.ntfy.sh/config/#tokens-via-the-cli) for that user. With my Ntfy container named `ntfy`, the commands look like this:

```bash
docker exec -it ntfy ntfy user add checkmk
docker exec -it ntfy ntfy access checkmk monitoring wo
docker exec -it ntfy ntfy token add checkmk
```

In `Setup` > `Events` > `Notifications` > `Parameters for notification methods`, I select `cmk2ntfy` and click `Add parameter`. I name the parameter set `Homelab` and enter my Ntfy instance URL, the `monitoring` topic and the token. Then I edit the default notification rule to use `cmk2ntfy` with `Homelab` instead of email.

In `Test notifications`, I pick a host and simulate a change from `UP` to `DOWN`. I select `Trigger notification for a specific method` and choose `cmk2ntfy` with `Homelab` to test delivery directly.

![A simulated host state change sent through the `cmk2ntfy` method. Screenshot cropped to the test settings.](images/checkmk-ntfy-test-configuration-crop.webp)

That gets a message to my phone. Now I want to see what happens when something actually stops.

### Stop Portainer

🚨 I first try `docker compose down` in the Portainer stack. That removes the container, which isn't quite the failure I'm trying to observe. For the next attempt I leave the container around in the stopped state:

```bash
docker compose stop
```

✅ This time I get two notifications. The Portainer host is `DOWN` and its Docker container status is `CRITICAL`. Both tell me the container exited. Other alerts are coming through too, so the default rule will need some tuning if I want to keep my phone quiet.

![The two Portainer alerts in Ntfy. The screenshot is cropped to show only this test.](images/checkmk-ntfy-portainer-alerts-crop.webp)

## Conclusion

I like Checkmk. The UI is sleek, and I can tell at a glance when everything is green. That service view feels familiar from my time using Centreon. The test did what I wanted: I could see my Proxmox node, the Docker VM and the UniFi gear in one place, and I got a notification when I stopped Portainer.

⚠️ Docker is where it falls down for me. In Community, I have to import the containers myself, and each one becomes a separate host. Importing 46 names once is fine. Keeping a flat list of container hosts up to date as I add and remove applications is more than I want to manage. That's the part I'll pay closest attention to when I try Zabbix.
