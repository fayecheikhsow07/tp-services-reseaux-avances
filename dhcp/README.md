# TP DHCP : serveur Kea

**Objectif :** déployer un serveur DHCP avec Kea (successeur d'isc-dhcp-server), configurer un
sous-réseau avec un pool et une réservation par adresse MAC, observer le cycle DORA, puis
stocker les baux dans MySQL/MariaDB et les interroger via l'API REST.

## Environnement et adaptation

| Élément | Valeur |
|---|---|
| Serveur | VM Multipass `server` (Ubuntu 22.04.5 LTS), Kea 2.0.2 |
| Client | Poste simulé par un *network namespace* `client` dans la même VM |
| Câble virtuel | paire `veth` : `veth-srv` (192.168.10.1/24) côté serveur, `veth-cli` côté client |
| MAC du client | 08:00:27:aa:bb:cc |

**Adaptation :** je n'ai pas de seconde machine isolée du réseau domestique. Un serveur DHCP
sur le réseau réel entrerait en concurrence avec le routeur. Le client est donc simulé
par un namespace réseau, relié au serveur par une paire `veth` : les échanges DHCP sont
réels, mais ils restent dans la VM. Les captures sont faites avec `tcpdump` (équivalent
du filtre `bootp` de Wireshark).

## 1. Installation

​```bash
sudo apt install kea-dhcp4-server kea-admin
​```

![Installation de Kea](../img/dhcp-01-install.png)

## 2. Client simulé

Un script crée le namespace, la paire `veth` et fixe la MAC du client :

​```bash
sudo ~/dhcp-ns.sh
​```

![Réseau du client simulé](../img/dhcp-02-reseau-client.png)

## 3. Configuration de Kea

Le fichier `/etc/kea/kea-dhcp4.conf` définit : l'interface d'écoute `veth-srv`, le sous-réseau
`192.168.10.0/24`, le pool `192.168.10.100 - 192.168.10.200`, les options (passerelle, DNS,
domaine) et une réservation `08:00:27:aa:bb:cc` → `192.168.10.50`, hors du pool.

![Configuration](../img/dhcp-03-config.png)

## 4. Validation et démarrage

​```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
​```

![Validation de la configuration](../img/dhcp-04-validation.png)

![Service actif](../img/dhcp-05-service.png)
