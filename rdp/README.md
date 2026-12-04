# TP RDP : accès à un bureau distant

**Objectif :** configurer et utiliser RDP pour accéder à une machine à distance.

## Périmètre et adaptations

| Partie de l'énoncé                                | Statut       | Raison                                |
|---------------------------------------------------|--------------|---------------------------------------|
| 1. Activer le Bureau à distance (serveur Windows) | Non réalisée | Aucune machine Windows Pro disponible |
| 2. Connexion depuis un client Windows             | Non réalisée | Idem                                  |
| 3. Connexion depuis un client Linux (Remmina)     | Réalisée     | Contre un serveur xrdp                |
| 4. RDP sous VirtualBox                            | Non réalisée | VirtualBox non utilisé                |

**Adaptation :** le serveur Windows est remplacé par **xrdp**, un serveur RDP pour Linux
installé dans la VM Multipass `server` (10.97.0.87). Le protocole (RDP) et le port (TCP 3389)
sont identiques.

## Serveur : installation de xrdp

​```bash
sudo apt install -y xrdp
sudo systemctl enable --now xrdp
​```

Le service écoute sur le port TCP 3389. Le pare-feu `ufw` est inactif : aucune règle à ajouter
(l'équivalent des règles « Bureau à distance » du pare-feu Windows).

![Service xrdp actif](../img/rdp-01-xrdp.png)

### Utilisateur dédié

Un compte `rdpuser` est créé pour les connexions RDP, avec XFCE comme session
(équivalent de « Sélectionner les utilisateurs pouvant utiliser le Bureau à distance ») :

​```bash
sudo adduser --gecos "" rdpuser
echo xfce4-session | sudo tee /home/rdpuser/.xsession
sudo adduser xrdp ssl-cert
​```

![Création de l'utilisateur](../img/rdp-02-utilisateur.png)

## Client Linux : Remmina

Remmina avec le plugin RDP est utilisé depuis le poste physique. Paramètres de la connexion :
protocole RDP, serveur `10.97.0.87`, utilisateur `rdpuser`.

![Configuration Remmina](../img/rdp-03-remmina.png)

À la première connexion, le certificat auto-signé du serveur doit être accepté
(comme dans l'énoncé, avec le certificat de la machine Windows) :

![Certificat du serveur](../img/rdp-04-certificat.png)

Le bureau distant s'affiche. `hostname` retourne `server` et `whoami` retourne `rdpuser`.

![Bureau distant via RDP](../img/rdp-05-bureau.png)

Côté serveur, `ss` montre la connexion établie depuis le client (`10.97.0.1`) et le journal
`xrdp-sesman` enregistre la session :

![Connexion établie](../img/rdp-06-established.png)
