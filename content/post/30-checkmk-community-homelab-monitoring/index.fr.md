---
slug: checkmk-community-homelab-monitoring
title: PoC Checkmk pour superviser mon homelab
description: Je teste Checkmk Community pour superviser mon homelab. Je configure les checks Proxmox, Docker et UniFi, puis j'arrête Portainer pour tester Ntfy.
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

📖 Il m'est déjà arrivé que des services de mon homelab tombent en panne sans la moindre notification. La VM Docker peut très bien tourner alors qu'une application à l'intérieur ne répond plus. Et si un disque se remplit petit à petit, je préfère le voir venir plutôt que de le découvrir quand un service ne peut plus y écrire. J'utilise déjà [Ntfy pour recevoir des notifications sur mon téléphone]({{< ref "post/5-notification-system-gotify-vs-ntfy" >}}). Il me manque un outil qui prévient Ntfy quand ça coince et qui garde assez d'historique pour que je puisse comprendre ce qui s'est passé.

Je veux un seul outil auto-hébergé pour les checks, les métriques et les alertes dans tout le lab. Uptime Kuma est plutôt orienté vérification des endpoints et pages de statut, Dozzle se concentre sur les logs des conteneurs et Beszel sur les métriques des hôtes et des conteneurs. Je les écarte sans les installer. Checkmk Community semble plus facile à prendre en main, et j'ai envie d'apprendre Zabbix parce qu'il est utilisé en entreprise. Les deux semblent pouvoir couvrir tout le lab, alors je fais un proof of concept avec chacun avant de choisir.

Je commence par Checkmk. Je prends un nœud Proxmox, la VM qui héberge mes applications Docker et ses conteneurs, puis un switch et un point d'accès UniFi. Je veux aussi voir si l'arrêt de Portainer déclenche une alerte sur mon téléphone.

## Installation

### Paquet natif

Mon idée de départ est de donner à Checkmk sa propre VM Ubuntu et de l'installer directement dessus. Je télécharge le DEB de Checkmk Community 2.5.0p19, je l'installe, je vérifie la version et je crée un site. Dans Checkmk, un site est une instance qui a sa propre configuration et ses propres données de supervision.

```bash
sudo apt install ./check-mk-community-2.5.0p19_0.noble_amd64.deb
omd version
sudo omd create homelab_poc
```

🔁 L'installation fonctionne, mais je n'ai pas envie de gérer les DEB téléchargés, de suivre la version installée et de m'occuper moi-même des migrations de site. J'envisageais aussi une VM à part pour Zabbix. Ça fait deux VM à maintenir avant même d'avoir choisi mon outil de supervision. Je déplace les tests sur une nouvelle VM avec Docker et j'y fais tourner Checkmk et Zabbix côte à côte dans deux projets Compose, chacun avec son réseau et ses volumes.

### Docker Compose

J'utilise mon [playbook Ansible pour provisionner la VM de supervision partagée]({{< ref "post/28-provision-proxmox-vm-ansible" >}}), avec 2 vCPU, 8 Gio de RAM et un disque système de 50 Gio. Je suis [la documentation Docker pour Ubuntu](https://docs.docker.com/engine/install/ubuntu/) pour installer Docker Engine et le plugin Compose. Cette VM est distincte de la VM Docker qu'elle va superviser, ce qui me permet d'arrêter le moteur qui fait tourner les applications sans arrêter Checkmk avec.

Je crée un répertoire `checkmk` sur la VM de supervision. J'y mets le `docker-compose.yml` et le fichier `.env` côte à côte :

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

[L'image officielle](https://docs.checkmk.com/latest/en/introduction_docker.html) crée un site nommé `cmk`. Le volume nommé monté sur `/omd/sites` conserve l'état du site quand je remplace le conteneur. Le montage `tmpfs` sert aux fichiers temporaires du site, pas à ses données persistantes.

Je renseigne `CMK_PASSWORD` avec mon propre mot de passe dans `.env`, je garde ce fichier hors de Git et je lance cette commande depuis le répertoire `checkmk` :

```bash
sudo docker compose up
```

L'interface web écoute sur le port `8080`, à l'adresse `/cmk/`. Je me connecte avec `cmkadmin` et j'arrive sur une page d'accueil qui m'indique la suite.

![La page d'accueil de Checkmk me guide pour ajouter mon premier hôte.](images/checkmk-welcome-page.png)

## Superviser Proxmox

### Commencer par l'API

Je crée un dossier `Proxmox` et j'y ajoute un nœud. Checkmk ne peut pas joindre le nœud depuis le VLAN d'origine de la VM de supervision, alors je déplace la VM sur le réseau de management. L'assistant peut m'aider à ajouter l'hôte. Il ne peut pas corriger mon choix de VLAN. 😅

Je donne à [l'intégration de l'API Proxmox](https://docs.checkmk.com/latest/en/monitoring_proxmox.html) un compte dédié dans le realm `Proxmox VE authentication server`. L'intégration a besoin du rôle `PVEAuditor` sur `/`.

Dans Checkmk, je vais dans `Setup` > `Agents` > `VM, cloud, container` > `Proxmox VE` > `Add rule`. Je saisis l'identifiant complet de l'utilisateur, avec `@pve`, et son mot de passe. Ensuite, dans `Conditions` > `Folder`, je limite la règle au dossier `Proxmox`. Quand je remplace le nom complet de l'hôte par son nom court dans Checkmk, j'utilise `Specify Proxmox VE host via IP address` dans la règle pour indiquer à l'intégration où se connecter.

💡 Je relance la découverte sur l'hôte et je clique sur `Monitor undecided services`. Ce sont bien deux étapes distinctes : la découverte me montre ce que Checkmk a trouvé, puis je choisis ce que je veux superviser. Il reste un clic avant que les nouveaux checks soient actifs. Dans `Changes`, je sélectionne `Activate pending changes`. Je vois ensuite les checks de l'API remonter des données.

![L'activation est une étape à part, après la découverte des services. La capture est recadrée sur les commandes d'activation.](images/checkmk-activate-pending-changes-crop.webp)

### Ajouter l'agent

Je récupère le DEB dans `Setup` > `Agents` > `Linux` et je l'installe sur le nœud Proxmox. Voici la procédure adaptée avec `monitoring.example` à la place de mon serveur Checkmk :

```bash
curl -fLO http://monitoring.example:8080/cmk/check_mk/agents/check-mk-agent_2.5.0p19-1_all.deb
sudo apt install ./check-mk-agent_2.5.0p19-1_all.deb
```

De retour dans les propriétés du nœud, dans `Monitoring agents`, je règle `Checkmk agent / API integrations` sur `Configured API integrations and Checkmk agent`. Je relance la découverte, j'accepte les nouveaux services et j'active les changements. Le deuxième scan trouve 70 services de plus. L'API me donne la vue de l'hyperviseur. Avec l'agent, je vois aussi ce qui se passe dans le système du nœud.

## Superviser Docker

### Connecter la VM

La VM Docker utilise le RPM, pas le DEB que j'ai installé sur Proxmox. Je le récupère sur la même page de téléchargement des agents et je l'installe sur la VM qui héberge les applications. Là aussi, `monitoring.example` remplace le nom du serveur Checkmk :

```bash
curl -fLO http://monitoring.example:8080/cmk/check_mk/agents/check-mk-agent-2.5.0p19-1.noarch.rpm
sudo dnf install ./check-mk-agent-2.5.0p19-1.noarch.rpm
```

J'autorise la VM de supervision à joindre l'agent sur le port TCP `6556`. Dans Checkmk, je crée un dossier `VM` et je donne au nouvel hôte exactement le même nom que la VM dans Proxmox. Checkmk peut ainsi rattacher les données déjà collectées auprès de l'hyperviseur à la vue des services de la VM. Checkmk appelle ça des données *piggyback*. Si ce nom ne se résout pas sur ton réseau, renseigne l'adresse à part dans les propriétés de l'hôte plutôt que de changer son nom.

### Découvrir les conteneurs

L'agent me donne des informations sur la VM, mais pour les données Docker, il me faut `mk_docker.py`. Sur la page de téléchargement des agents Checkmk, j'ouvre `Plug-ins` et je copie le lien de `mk_docker.py`. Je récupère aussi l'exemple de `docker.cfg` fourni par Checkmk. Voici l'installation adaptée avec un nom de serveur d'exemple et le nom du fichier de destination du plugin indiqué dans la commande :

```bash
sudo curl -fL -o /usr/lib/check_mk_agent/plugins/mk_docker.py http://monitoring.example:8080/cmk/check_mk/agents/plugins/mk_docker.py
sudo chmod 755 /usr/lib/check_mk_agent/plugins/mk_docker.py
sudo curl -fL -o /etc/check_mk/docker.cfg http://monitoring.example:8080/cmk/check_mk/agents/cfg_examples/docker.cfg
sudo dnf install epel-release
sudo dnf install python3-docker
```

ℹ️ Dans `/etc/check_mk/docker.cfg`, je règle `container_id: name` et je retire `docker_node_disk_usage` de la liste des sections ignorées. Ici, le choix des noms compte. Je vais importer les noms que me donne `docker ps`, et les hôtes créés dans Checkmk doivent porter les mêmes noms que ceux remontés par le plugin.

Un nouveau scan découvre maintenant les services Docker de la VM. Pour voir chaque conteneur séparément, je crée un dossier `Docker` et je règle ces paramètres par défaut pour les hôtes que je vais importer :

- **Famille d'adresses IP** : `No IP`.
- **Agent Checkmk et intégrations API** : `No API integrations, no Checkmk agent`.
- **Piggyback** : `Always use and expect piggyback data`.

Pour les checks que je veux, l'agent sur la VM suffit. Je n'ai pas besoin d'en installer un dans chaque conteneur.

![Le dossier Docker attend des données piggyback au lieu de se connecter à un agent ou à une adresse IP pour chaque conteneur.](images/checkmk-host-docker-folder.png)

Je récupère les noms des conteneurs en cours d'exécution sur la VM qui héberge les applications :

```bash
docker ps --format "table {{.Names}}"
```

Dans le dossier `Docker`, j'ouvre `Hosts` > `Import hosts via CSV file` et je colle la sortie de `docker ps`. Je coche `Perform automatic service discovery`, je clique sur `Upload` et je vérifie l'aperçu avant de cliquer sur `Import`. Dans l'écran de découverte en masse, je sélectionne `Monitor undecided services` et je clique sur `Start`. Ensuite, j'active les changements.

![L'action d'import se trouve dans le menu Hosts du dossier Docker.](images/checkmk-host-import-csv.png)

✅ Un seul import me donne 46 hôtes, un par conteneur. Je peux maintenant superviser les conteneurs individuellement, mais je dois toujours ajouter un hôte quand j'en lance un nouveau. L'import automatise **la découverte des services pour les hôtes que je fournis**. Pour créer automatiquement les hôtes à partir des données piggyback, il faut la [gestion dynamique des hôtes](https://docs.checkmk.com/latest/en/monitoring_docker.html), une fonctionnalité des éditions commerciales. J'aimerais aussi regrouper les checks par stack Compose plutôt que de parcourir une liste à plat de conteneurs.

![Checks de santé, d'état et de ressources sur un hôte importé. La capture est recadrée sur les noms et les états des services.](images/checkmk-container-service-states-crop.webp)

Pour que *l'état de l'hôte* suive aussi l'état du conteneur, le [guide Docker de Checkmk](https://docs.checkmk.com/latest/en/monitoring_docker.html#_monitoring_the_host_state) indique la règle à utiliser : régler `Host check command` pour qu'elle s'appuie sur le service `Docker container status`, et la limiter au dossier `Docker`. C'est une étape distincte de la découverte du service lui-même.

## Superviser UniFi

Dans UniFi, j'active SNMPv3 dans `Settings` > `CyberSecure` > `Traffic Logging`. L'interface m'avertit qu'il faut une passerelle UniFi. Je n'en ai pas, mais je peux quand même activer SNMP et ajouter mon switch et mon point d'accès.

Dans Checkmk, je crée un dossier `UniFi` avec `No API integrations, no Checkmk agent`. Je règle `SNMP` sur `SNMPv2 or v3` et je choisis `Credentials for SNMPv3 with authentication and privacy (authPriv)` dans `SNMP credentials`. Je reprends le nom de sécurité et les phrases secrètes que j'ai configurés dans UniFi, avec les mêmes protocoles d'authentification et de chiffrement. Dans mon PoC, j'utilise `SHA-1 (SHA-96)` et `AES-128`.

![Le dossier UniFi utilise SNMPv3 avec authentification et chiffrement. La capture est recadrée pour ne pas montrer les champs d'identification.](images/checkmk-unifi-snmpv3-settings-crop.webp)

Le switch et le point d'accès héritent de ces paramètres. J'ajoute chaque hôte avec sa propre adresse, je découvre ses services et j'active les changements. Je pourrais lancer un scan réseau, mais pour deux équipements, je fais l'effort de saisir les adresses.

## Envoyer une alerte à Ntfy

Il faut un moyen pour Checkmk d'envoyer l'alerte à Ntfy. J'utilise le [paquet communautaire cmk2ntfy](https://exchange.checkmk.com/p/cmk2ntfy). Depuis le répertoire Compose de Checkmk, j'ouvre un shell avec l'utilisateur du site :

```bash
docker compose exec checkmk su - cmk
```

Dans le site, je télécharge la version `1.2.1`, je l'inspecte et je l'active :

```bash
curl -O https://exchange.checkmk.com/packages/cmk2ntfy/2772/cmk2ntfy-1.2.1.mkp
mkp inspect cmk2ntfy-1.2.1.mkp
mkp add cmk2ntfy-1.2.1.mkp
mkp enable cmk2ntfy 1.2.1
```

Côté Ntfy, j'utilise un compte dédié avec un accès en écriture seule au topic `monitoring` et je [crée un token](https://docs.ntfy.sh/config/#tokens-via-the-cli) pour ce compte. Avec mon conteneur Ntfy nommé `ntfy`, voilà les commandes :

```bash
docker exec -it ntfy ntfy user add checkmk
docker exec -it ntfy ntfy access checkmk monitoring wo
docker exec -it ntfy ntfy token add checkmk
```

Dans `Setup` > `Events` > `Notifications` > `Parameters for notification methods`, je sélectionne `cmk2ntfy` et je clique sur `Add parameter`. Je nomme le jeu de paramètres `Homelab` et je renseigne l'URL de mon instance Ntfy, le topic `monitoring` et le token. Je modifie ensuite la règle de notification par défaut pour utiliser `cmk2ntfy` avec `Homelab` plutôt que l'e-mail.

Dans `Test notifications`, je choisis un hôte et je simule un passage de `UP` à `DOWN`. Je sélectionne `Trigger notification for a specific method`, puis `cmk2ntfy` avec `Homelab` pour tester directement l'envoi.

![Un changement d'état simulé, envoyé via la méthode `cmk2ntfy`. La capture est recadrée sur les paramètres du test.](images/checkmk-ntfy-test-configuration-crop.webp)

Je reçois bien un message sur mon téléphone. Reste à voir ce qui se passe quand quelque chose s'arrête vraiment.

### Arrêter Portainer

🚨 Je commence par essayer `docker compose down` dans la stack Portainer. Ça supprime le conteneur, ce qui n'est pas tout à fait la panne que je veux observer. Pour le deuxième essai, je garde le conteneur en place, mais à l'arrêt :

```bash
docker compose stop
```

✅ Cette fois, je reçois deux notifications. L'hôte Portainer passe à `DOWN` et son service Docker container status à `CRITICAL`. Les deux me signalent que le conteneur s'est arrêté. D'autres alertes arrivent aussi, donc il faudra ajuster la règle par défaut si je veux laisser mon téléphone tranquille.

![Les deux alertes Portainer dans Ntfy. La capture est recadrée pour ne montrer que ce test.](images/checkmk-ntfy-portainer-alerts-crop.webp)

## Conclusion

Checkmk me plaît. L'interface est soignée et je vois d'un coup d'œil quand tout est au vert. Cette vue des services me rappelle Centreon, que j'ai déjà utilisé. Le test a donné ce que j'en attendais : je vois mon nœud Proxmox, la VM Docker et les équipements UniFi au même endroit, et j'ai reçu une notification en arrêtant Portainer.

⚠️ C'est avec Docker que ça coince pour moi. Dans Community, je dois importer moi-même les conteneurs et chacun devient un hôte à part. Importer 46 noms une fois, ça va. Maintenir une liste à plat de tous ces hôtes à chaque ajout ou retrait d'application, c'est plus que ce que j'ai envie de gérer. C'est le point que je suivrai de près quand je testerai Zabbix.