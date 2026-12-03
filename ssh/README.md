# TP SSH : Mise en place du protocole SSH

**Objectif :** utiliser SSH pour sécuriser l'accès à une machine distante.

| Rôle        | Machine                                     | Adresse IP |
|-------------|---------------------------------------------|------------|
| Serveur SSH | VM Multipass `server` (Ubuntu 22.04.5 LTS)  | 10.97.0.87 |
| Client SSH- | Poste physique (Ubuntu)                     | 10.97.0.1  |

## 1. Installation du serveur SSH

Sur le serveur :

​```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable ssh
sudo systemctl start ssh
​```

Le paquet `openssh-server` (version 1:8.9p1-3ubuntu0.18) était déjà installé
dans l'image de la VM. Le service est actif (`active (running)`) et activé au démarrage.

![État du service SSH](../img/ssh-01-install.png)

**Vérification du port 22 :** `ss -tlnp` montre `sshd` en écoute sur
`0.0.0.0:22` (IPv4) et `[::]:22` (IPv6).

![Port 22 en écoute et adresse IP du serveur](../img/ssh-02-port22.png)

## 2. Connexion SSH depuis le client

Depuis le poste client :

​```bash
ssh ubuntu@10.97.0.87
​```

À la première connexion, le client affiche l'empreinte (fingerprint) ED25519 du serveur
et demande de la valider : c'est la vérification d'authenticité du serveur. Après
validation (`yes`), l'empreinte est enregistrée dans `~/.ssh/known_hosts`, puis le mot de passe
de l'utilisateur est demandé.

![Connexion SSH du client vers le serveur](../img/ssh-03-connexion.png)

La connexion est établie : le prompt devient `ubuntu@server`, et la commande `who`
côté serveur montre une session ouverte depuis 10.97.0.1 (le client).

## 3. Configuration des clés SSH

### 3.1 Génération d'une paire de clés sur le serveur (selon l'énoncé)

​```bash
ssh-keygen -t ed25519
ls -a ~/.ssh
cat ~/.ssh/id_ed25519.pub
​```

La commande crée `id_ed25519` (clé privée) et `id_ed25519.pub` (clé publique) dans `~/.ssh`.

![Génération de la paire de clés](../img/ssh-04-keygen.png)

La clé publique est copiée vers le client avec `scp` :

​```bash
scp ~/.ssh/id_ed25519.pub faye-cheikh-sow@10.97.0.1:/home/faye-cheikh-sow/
​```

![Copie de la clé publique vers le client](../img/ssh-05-scp.png)

**Observation :** une connexion SSH vers le serveur demande toujours un mot de passe. Copier la clé publique du *serveur* sur le *client* n'active pas l'authentification par clé : le serveur vérifie les clés publiques
listées dans son propre `~/.ssh/authorized_keys`.

### 3.2 Authentification par clé (méthode correcte)

La paire de clés est générée sur le **client**, puis la clé publique est installée sur le **serveur** :

​```bash
ssh-keygen -t ed25519 -f ~/.ssh/id_tp_ssh -C "tp-ssh"
ssh-copy-id -i ~/.ssh/id_tp_ssh.pub ubuntu@10.97.0.87
​```

![Génération de la clé client et ssh-copy-id](../img/ssh-06-copy-id.png)

Test de connexion sans mot de passe (`PasswordAuthentication=no` impose l'usage de la clé) :

​```bash
ssh -i ~/.ssh/id_tp_ssh -o PasswordAuthentication=no ubuntu@10.97.0.87
​```

![Connexion par clé, sans mot de passe](../img/ssh-07-sans-mdp.png)

Le journal `/var/log/auth.log` du serveur confirme l'authentification : `Accepted publickey for ubuntu from 10.97.0.1`.

## 4. Tunnel SSH (redirection de port locale)

Un tunnel SSH fait transiter un autre protocole (HTTP, MySQL) à travers la connexion SSH
chiffrée, sans exposer le service directement sur le réseau.

### 4.1 Mise en place des services sur le serveur

​```bash
sudo apt install -y apache2 mariadb-server
​```

Apache écoute sur le port 80 et MariaDB sur `127.0.0.1:3306` (accessible
uniquement en local).

![Services installés sur le serveur](../img/ssh-08-apache.png)

### 4.2 Tunnel vers le serveur web

​```bash
ssh -i ~/.ssh/id_tp_ssh -L 1024:127.0.0.1:80 ubuntu@10.97.0.87
​```

Le port 1024 du client est redirigé vers le port 80 du serveur. La page d'Apache
est accessible sur `http://localhost:1024`.

![Accès au serveur web via le tunnel](../img/ssh-09-tunnel-web.png)

Dans le journal d'Apache, les requêtes arrivent de `127.0.0.1` : elles ont été
transportées par le tunnel et ressortent localement sur le serveur.

### 4.3 Tunnel vers la base de données

​```bash
ssh -i ~/.ssh/id_tp_ssh -N -L 3307:127.0.0.1:3306 ubuntu@10.97.0.87
mysql -h 127.0.0.1 -P 3307 -u tp -p --skip-ssl tpdb -e "SELECT * FROM notes;"
​```

![Requête MariaDB via le tunnel](../img/ssh-10-tunnel-db.png)

**Remarque :** le client MariaDB 11.8 exige TLS par défaut, alors que MariaDB 10.6 sur le serveur
n'a pas de TLS configuré (erreur `SSL is required, but the server does not support it`).
L'option `--skip-ssl` désactive TLS côté client : le trafic reste chiffré par le tunnel SSH.
La base n'est pas exposée sur le réseau : seul le tunnel authentifié permet de la joindre.
