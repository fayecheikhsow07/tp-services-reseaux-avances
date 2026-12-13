# TP DHCP : serveur Kea

**Objectif :** déployer un serveur DHCP avec Kea (successeur d'isc-dhcp-server), configurer un
sous-réseau avec un pool et une réservation par adresse MAC, observer le cycle DORA, puis
stocker les baux dans MySQL/MariaDB et les interroger via l'API REST.

## Environnement et adaptation

| Élément       | Valeur                                                                           |
|---------------|----------------------------------------------------------------------------------|
| Serveur       | VM Multipass `server` (Ubuntu 22.04.5 LTS), Kea 2.0.2                            |
| Client        | Poste simulé par un *network namespace* `client` dans la même VM                 |
| Câble virtuel | paire `veth` : `veth-srv` (192.168.10.1/24) côté serveur, `veth-cli` côté client |
| MAC du client | 08:00:27:aa:bb:cc                                                                |

**Adaptation :** je n'ai pas de seconde machine isolée du réseau domestique. Un serveur DHCP
sur le réseau réel entrerait en concurrence avec le routeur. Le client est donc simulé
par un namespace réseau, relié au serveur par une paire `veth` : les échanges DHCP sont
réels, mais ils restent dans la VM. Les captures sont faites avec `tcpdump` (équivalent
du filtre `bootp` de Wireshark).

## 1. Installation

```bash
sudo apt install kea-dhcp4-server kea-admin
```

![Installation de Kea](../img/dhcp-01-install.png)

## 2. Client simulé

Un script crée le namespace, la paire `veth` et fixe la MAC du client :

```bash
sudo ~/dhcp-ns.sh
```

![Réseau du client simulé](../img/dhcp-02-reseau-client.png)

## 3. Configuration de Kea

Le fichier `/etc/kea/kea-dhcp4.conf` définit : l'interface d'écoute `veth-srv`, le sous-réseau
`192.168.10.0/24`, le pool `192.168.10.100 - 192.168.10.200`, les options (passerelle, DNS,
domaine) et une réservation `08:00:27:aa:bb:cc` → `192.168.10.50`, hors du pool.

![Configuration](../img/dhcp-03-config.png)

## 4. Validation et démarrage

```bash
sudo kea-dhcp4 -t /etc/kea/kea-dhcp4.conf
sudo systemctl restart kea-dhcp4-server
```

![Validation de la configuration](../img/dhcp-04-validation.png)

![Service actif](../img/dhcp-05-service.png)
## 5. Observation du cycle DORA

La capture est lancée sur l'interface du serveur avec `tcpdump` (équivalent du filtre
`bootp` de Wireshark) et enregistrée dans un fichier `.pcap` :

```bash
sudo tcpdump -i veth-srv -n -c 4 -w ~/dora.pcap 'port 67 or port 68'
```

![Capture en cours](../img/dhcp-06-capture.png)

Le client simulé demande ensuite une adresse :

```bash
sudo ip netns exec client dhclient -v veth-cli
```

![Côté client](../img/dhcp-07-dhclient.png)

La lecture du fichier montre les quatre messages du cycle :

![Lecture de la capture](../img/dhcp-08-pcap.png)

| Étape    | Émetteur → destinataire      | Rôle                                     |
|----------|------------------------------|------------------------------------------|
| Discover | client (0.0.0.0) → broadcast | le client cherche un serveur DHCP        |
| Offer    | 192.168.10.1 → client        | le serveur propose 192.168.10.50         |
| Request  | client → broadcast           | le client accepte l'offre                |
| ACK      | 192.168.10.1 → client        | le serveur confirme, le bail commence    |

Le client reçoit **192.168.10.50**, l'adresse réservée pour sa MAC, et non une adresse du pool.

## 6. Vérification de la réservation

**Trois cycles de libération et de nouvelle demande :** à chaque fois, le client reçoit
`192.168.10.50`, l'adresse réservée pour sa MAC.

![Trois renouvellements successifs](../img/dhcp-09-renouvellements.png)

Le fichier de baux de Kea confirme l'association MAC → adresse :

![Baux enregistrés](../img/dhcp-10-baux-csv.png)

**Contre-épreuve :** avec une autre adresse MAC (08:00:27:11:22:33), non réservée, le client reçoit une adresse du pool
(`192.168.10.100` à `.200`). En remettant la MAC d'origine, il retrouve `192.168.10.50`.

![Contre-épreuve avec une MAC non réservée](../img/dhcp-11-contre-epreuve.png)

**Remarque :** `dhclient` affiche `Failed to set DNS configuration: Link 3 not known`. Son script
essaie de configurer `systemd-resolved` pour une interface qui n'existe pas en dehors du namespace.
Sans conséquence : le client a bien reçu son adresse et sa route.

## 7. Basculement du stockage des baux vers MariaDB

Par défaut, Kea enregistre ses baux dans un fichier CSV (backend `memfile`). Ils sont stockés ici dans MariaDB, ce qui permet de les interroger en SQL et de les partager entre plusieurs serveurs.

**Sécurité :** MariaDB reste en écoute sur `127.0.0.1:3306` uniquement : seul Kea, sur la même machine, y accède.

### 7.1 Création de la base et de l'utilisateur

```bash
sudo mariadb <<'EOF'
CREATE DATABASE kea;
CREATE USER 'kea'@'localhost' IDENTIFIED BY 'PASSER123_EXEMPLE_LABORATOIRE';
CREATE USER 'kea'@'127.0.0.1' IDENTIFIED BY 'PASSER123_EXEMPLE_LABORATOIRE';
GRANT ALL PRIVILEGES ON kea.* TO 'kea'@'localhost';
GRANT ALL PRIVILEGES ON kea.* TO 'kea'@'127.0.0.1';
FLUSH PRIVILEGES;
EOF
```

![Base et utilisateur](../img/dhcp-12-mariadb.png)

### 7.2 Initialisation du schéma

```bash
kea-admin db-init mysql -u kea -p PASSER123_EXEMPLE_LABORATOIRE -n kea
```

La commande retourne `status code 0` et crée les tables, dont `lease4` qui contient les baux IPv4.

![Initialisation du schéma](../img/dhcp-13-db-init.png)

### 7.3 Configuration de Kea

Le bloc `lease-database` de type `memfile` est remplacé par un bloc `mysql` :

```json
"lease-database": {
  "type": "mysql", "name": "kea", "user": "kea",
  "password": "PASSER123_EXEMPLE_LABORATOIRE", "host": "127.0.0.1", "port": 3306
}
```

L'hôte est donné sous la forme `127.0.0.1` pour que la connexion passe par TCP et non par le socket local.

![Configuration MySQL](../img/dhcp-14-config-mysql.png)

### 7.4 Vérification

Après `kea-dhcp4 -t` et le redémarrage, le client redemande une adresse. Le bail est lu directement dans la table :

![Bail dans la table lease4](../img/dhcp-15-lease-sql.png)
