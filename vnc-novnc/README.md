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
