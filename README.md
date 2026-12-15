## Environnement de test

| Rôle | Machine | Système | Adresse IP |
|---|---|---|---|
| Client | Poste physique | Ubuntu (hôte) | 10.97.0.1 (passerelle Multipass) |
| Serveur | VM Multipass `server` | Ubuntu 22.04 LTS | 10.97.0.87 |

La VM a été créée avec : `multipass launch 22.04 --name server --cpus 2 --memory 2G --disk 8G`


# TP Services Réseaux Avancés (L3 GLSI, DGI-ESP, 2026-2027)

Dr GUEYE. Étudiant : Faye Cheikh Sow.

## Sommaire

| TP | Dossier | Statut |
|---|---|---|
| SSH (serveur, clés, tunnels web et base de données) | [ssh/](ssh/README.md) | Réalisé |
| VNC et noVNC (installation, tunnel SSH, services systemd) | [vnc-novnc/](vnc-novnc/README.md) | Réalisé |
| RDP | [rdp/](rdp/README.md) | Partiel : parties Windows non réalisées |
| DHCP (Kea, réservation par MAC, MariaDB, API REST) | [dhcp/](dhcp/README.md) | Réalisé, client simulé par un namespace |
| DNS (BIND9, zones directe et inverse, Kea, secondaire, TSIG, pare-feu) | [dns/](dns/README.md) | Réalisé, machines simulées par des namespaces |

## Adaptations et limites

- **RDP :** pas de machine Windows disponible. Le serveur Windows est remplacé par xrdp
  (Linux) ; seule la partie 3 (client Linux Remmina) a été réalisée.
- **Environnement :** le serveur est une VM Multipass (Ubuntu 22.04), le client est le poste
  physique (Ubuntu).
- **Écarts avec les énoncés :** documentés dans chaque rapport (clé SSH générée sur le client,
  `xstartup` corrigé pour TigerVNC 1.12, option `--skip-ssl` pour le client MariaDB).
- **DNS :** les cinq machines sont des namespaces d'une seule VM ; le binôme n'est pas simulé.

## Remarque sur les secrets

Les mots de passe cités (`tp1234`, compte `rdpuser`) sont des mots de passe de labo sur une VM
privée. Aucune clé privée n'est versionnée (voir `.gitignore`).
Le secret de la clé TSIG n'est ni versionné ni affiché dans les rapports.
