# TP VNC et noVNC : prise de contrôle distante

**Objectif :** configurer un serveur VNC sur Linux et l'utiliser de façon sécurisée.

| Rôle        |                 Machine                    | Adresse IP |
|-------------|--------------------------------------------|------------|
| Serveur VNC | VM Multipass `server` (Ubuntu 22.04.5 LTS) | 10.97.0.87 |
| Client VNC  | Poste physique (Ubuntu)                    | 10.97.0.1  |

## Partie 1 : installation et configuration du serveur VNC

### 1. Mise à jour et installation

​```bash
sudo apt update && sudo apt upgrade -y
sudo apt install -y tigervnc-standalone-server xfce4 dbus-x11
​```

Le serveur VNC utilisé est TigerVNC. L'environnement de bureau léger XFCE est installé
car la VM n'a pas d'interface graphique. Le paquet `xfce4-goodies` n'a pas été installé
pour économiser de l'espace disque.

![Paquets installés](../img/vnc-01-install.png)

### 2. Initialisation du serveur

​```bash
vncserver :1
​```

Au premier lancement, un mot de passe VNC est demandé. L'affichage `:1` correspond au
port TCP 5901 (5900 + numéro d'affichage).

![Initialisation du serveur VNC](../img/vnc-02-init.png)


### 3. Fichier de démarrage `~/.vnc/xstartup`

Le serveur est arrêté (`vncserver -kill :1`), puis `xstartup` est configuré
comme dans l'énoncé :

​```bash
#!/bin/bash
xrdb $HOME/.Xresources
startxfce4 &
​```

**Problème rencontré :** avec cette version (TigerVNC 1.12.0, Ubuntu 22.04), le serveur
affiche `Session startup via '/home/ubuntu/.vnc/xstartup' cleanly exited too early (< 3
seconds)!` et la session est tuée. La session VNC ne vit que tant que `xstartup`
s'exécute : avec `startxfce4 &`, XFCE passe en arrière-plan et le script se
termine immédiatement. Le journal signale aussi l'absence de `~/.Xresources`.

![Échec du démarrage de la session](../img/vnc-03-erreur.png)

**Correction :** création du fichier `~/.Xresources`, suppression du `&` et utilisation de
`exec` pour que `xstartup` reste actif tant que la session XFCE tourne.

​```bash
touch ~/.Xresources
cat > ~/.vnc/xstartup <<'EOF'
#!/bin/bash
unset SESSION_MANAGER
unset DBUS_SESSION_BUS_ADDRESS
xrdb $HOME/.Xresources
exec startxfce4
EOF
chmod +x ~/.vnc/xstartup
vncserver :1
​```

La session `:1` reste active (`vncserver -list`) et `ss` montre le port 5901 en écoute.

![Session VNC fonctionnelle](../img/vnc-04-xstartup-corrige.png)

**Remarque :** TigerVNC 1.12 écoute par défaut uniquement sur `127.0.0.1:5901`. Le serveur n'est
donc pas joignable directement depuis le réseau : il faudra soit l'option
`-localhost no` (partie 2), soit un tunnel SSH (partie 3).

## Partie 2 : connexion depuis une machine cliente

### 1. Ouverture du serveur au réseau

Par défaut, TigerVNC 1.12 n'écoute que sur `127.0.0.1:5901`. Pour autoriser la connexion
depuis le client, le serveur est relancé avec l'option `-localhost no` :

​```bash
vncserver -kill :1
vncserver -localhost no :1
ss -tlnp | grep 5901
​```

Le port 5901 écoute désormais sur toutes les interfaces (`0.0.0.0:5901`).

![Serveur VNC en écoute sur toutes les interfaces](../img/vnc-05-ecoute.png)

### 2. Client VNC et connexion

Le client utilisé est TigerVNC Viewer, installé sur le poste physique :

​```bash
sudo apt install tigervnc-viewer
xtigervncviewer 10.97.0.87:1
​```

L'adresse `10.97.0.87:1` désigne le serveur et l'affichage `:1` (port 5901). Le mot de passe
défini lors de l'initialisation est demandé.

![Connexion avec le client VNC](../img/vnc-06-connexion.png)

### 3. Test de la connexion

Le bureau XFCE du serveur s'affiche. Dans le terminal distant, `hostname` retourne `server`
et l'adresse IP est `10.97.0.87`, ce qui confirme qu'on contrôle bien la VM.

![Bureau distant XFCE](../img/vnc-07-bureau.png)

Côté serveur, `ss -tnp` montre la connexion établie depuis le client (`10.97.0.1`) :

![Connexion établie côté serveur](../img/vnc-08-established.png)

**Limite de sécurité :** ici le trafic VNC n'est pas chiffré (seule l'authentification
par mot de passe est utilisée). La partie 3 utilise un tunnel SSH pour sécuriser la connexion.

## Partie 3 : sécurisation de la connexion VNC avec un tunnel SSH

### Constat : le trafic de la partie 2 n'est pas chiffré

Le journal du client TigerVNC indique `Choosing security type VncAuth (2)` : seul le mot de passe
est protégé à l'authentification, les données de la session ne sont pas chiffrées.

### 1. Fermeture du port VNC

Le serveur est relancé avec sa configuration par défaut (écoute locale) :

​```bash
vncserver -kill :1
vncserver :1
​```

Sans tunnel, la connexion directe est refusée :

![Accès direct refusé](../img/vnc-09-acces-direct-refuse.png)

### 2. Création du tunnel SSH

​```bash
ssh -i ~/.ssh/id_tp_ssh -L 5901:localhost:5901 ubuntu@10.97.0.87
​```

Le port 5901 du client est redirigé, à travers la connexion SSH chiffrée, vers le port 5901 du serveur.

![Création du tunnel](../img/vnc-10-tunnel.png)

### 3. Connexion VNC via le tunnel

​```bash
xtigervncviewer localhost:5901
​```

Le client se connecte à `localhost:5901` et non à l'adresse du serveur :

![Bureau distant via le tunnel](../img/vnc-11-bureau-tunnel.png)

### 4. Vérification

- **Client :** le journal du viewer indique `Connecté à l'hôte localhost par le port 5901` avec
  `VncAuth(2)`. `ss -tnp` montre que le processus `ssh` (pid 837810) écoute sur
  `127.0.0.1:5901` et que `xtigervncviewer` est connecté à lui. C'est ce processus
  `ssh` qui ouvre l'unique flux vers `10.97.0.87:22` (port source 60320) portant le tunnel.
- **Serveur :** la connexion vers `5901` provient du loopback (`[::1]`) : sshd la retransmet en
  local. Le journal `auth.log` confirme la session SSH ouverte par le client.

![Vérification côté client et serveur](../img/vnc-12-verification.png)

- **Capture réseau :** `tcpdump -i mpqemubrzone1 -nn 'host 10.97.0.87 and port 22'`
  pendant l'utilisation du bureau distant ne montre que des paquets SSH (flux `10.97.0.1.60320`
  ↔ `10.97.0.87.22`), dont le contenu est chiffré.

![Capture tcpdump](../img/vnc-13-tcpdump.png)

**Conclusion :** le tunnel chiffre tout le trafic VNC et permet de ne laisser aucun port VNC
ouvert sur le réseau.

# TP noVNC : accès VNC depuis un navigateur web

**Objectif :** accéder au serveur VNC depuis un navigateur, sans installer de client.

## Étape 1 : installation de noVNC et de Websockify

​```bash
sudo apt install -y git python3-pip
cd /opt && sudo git clone https://github.com/novnc/noVNC.git
sudo pip3 install websockify
​```

noVNC fournit le client web (HTML/JavaScript). Websockify fait le pont entre les
WebSockets du navigateur et le protocole TCP de VNC.

![Installation de noVNC et Websockify](../img/novnc-01-install.png)

## Étape 2 : serveur VNC

Le serveur TigerVNC est déjà installé et configuré (voir le TP VNC) : la session `:1`
écoute sur `localhost:5901`.

## Étape 3 : lancement de noVNC

​```bash
cd /opt/noVNC
./utils/novnc_proxy --vnc localhost:5901
​```

Le proxy écoute sur le port 6080 et retransmet vers `localhost:5901`. Il indique `No SSL/TLS
support (no cert file)` : la connexion web n'est pas chiffrée.

![Lancement du proxy noVNC](../img/novnc-02-proxy.png)

Depuis le navigateur du poste client : `http://10.97.0.87:6080/vnc.html`, puis **Connecter**
et saisie du mot de passe VNC.

![Accès au bureau distant dans le navigateur](../img/novnc-03-navigateur.png)

## Étape 5 : sécurisation avec un tunnel SSH

### Constat

Le proxy noVNC lancé à l'étape 3 écoute sur toutes les interfaces et affiche
`Plain non-SSL (ws://) WebSocket connection` : la connexion entre le navigateur et le
serveur n'est pas chiffrée.

### 1. Proxy en écoute locale uniquement

​```bash
./utils/novnc_proxy --listen localhost:6080 --vnc localhost:5901
​```

Le port 6080 n'est plus joignable directement depuis le réseau :

![Accès direct refusé](../img/novnc-04-acces-direct-refuse.png)

### 2. Création du tunnel

​```bash
ssh -i ~/.ssh/id_tp_ssh -L 6080:localhost:6080 ubuntu@10.97.0.87
​```

![Création du tunnel](../img/novnc-05-tunnel.png)

### 3. Accès via le tunnel

Le navigateur accède à `http://localhost:6080/vnc.html`. Le trafic traverse le tunnel SSH chiffré.

![noVNC via le tunnel](../img/novnc-06-navigateur-tunnel.png)

Dans le journal du proxy, les connexions proviennent désormais de `127.0.0.1` :
sshd les retransmet en local.

![Journal du proxy](../img/novnc-07-log-proxy.png)

## Étape 6 : stabilité du service (redémarrage)

### Test 1 : sans configuration particulière

Après `multipass restart server`, `vncserver -list` ne montre aucune session et `ss` n'affiche
aucun port 5901 ni 6080 : VNC et noVNC ne sont pas des services système, ils ne redémarrent pas seuls.

![Après redémarrage : aucun service actif](../img/novnc-08-reboot.png)

### Test 2 : démarrage automatique avec systemd

Deux unités sont créées dans `/etc/systemd/system/` :

- `vncserver@.service` : lance `vncserver :%i -fg` avec l'utilisateur `ubuntu` (instance
  `vncserver@1` pour l'affichage `:1`)
- `novnc.service` : lance `novnc_proxy --listen localhost:6080 --vnc localhost:5901`,
  avec `Requires=vncserver@1.service` pour démarrer après le serveur VNC

​```bash
sudo systemctl daemon-reload
sudo systemctl enable --now vncserver@1 novnc
​```

![Services actifs](../img/novnc-09-services.png)

Après un nouveau redémarrage, les deux services sont `active` sans intervention : l'accès noVNC via
le tunnel SSH fonctionne immédiatement.

![noVNC après redémarrage](../img/novnc-10-apres-reboot.png)
