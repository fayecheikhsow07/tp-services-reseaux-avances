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
Le fichier dora.pcap est joint dans le dossier dhcp/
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

## 8. API REST de contrôle

La bibliothèque `libdhcp_lease_cmds.so` est fournie par le paquet `kea-common`. L'agent de
contrôle (`kea-ctrl-agent`) reçoit les requêtes HTTP sur `127.0.0.1:8000` et les transmet à Kea
par un socket UNIX. Contrairement à Kea 2.4 (cours), la version 2.0.2 installée n'impose pas
de mot de passe pour l'API.

![Bibliothèque lease_cmds](../img/dhcp-16-hooks.png)

![Agent actif sur le port 8000](../img/dhcp-17-ctrl-agent.png)

Deux blocs sont ajoutés à `kea-dhcp4.conf` : le socket de contrôle et le chargement du hook
`lease_cmds`.

![Configuration de l'API](../img/dhcp-18-config-api.png)

Après `kea-dhcp4 -t` et le redémarrage, le socket `/run/kea/kea4-ctrl-socket` existe.

![Validation et socket de contrôle](../img/dhcp-20-kea-api.png)

**Premier essai : échec.** La requête `lease4-get-all` retournait :

```
"result": 1,
"text": "unable to forward command to the dhcp4 service: No such file or directory.
The server is likely to be offline"
```

Kea était pourtant actif et son socket existait. La configuration par défaut de l'agent
(`/etc/kea/kea-ctrl-agent.conf`) pointait vers l'ancien chemin `/tmp/kea4-ctrl-socket` :

```bash
sudo sed -i 's#"/tmp/kea4-ctrl-socket"#"/run/kea/kea4-ctrl-socket"#' /etc/kea/kea-ctrl-agent.conf
sudo systemctl restart kea-ctrl-agent
```

**Requête réussie :**

```bash
curl -s -X POST -H "Content-Type: application/json" \
  -d '{"command":"lease4-get-all","service":["dhcp4"]}' http://127.0.0.1:8000/ | python3 -m json.tool
```

![Réponse de l'API](../img/dhcp-21-lease4-get-all.png)

`"result": 0` indique le succès. Le bail de `192.168.10.50` (MAC `08:00:27:aa:bb:cc`,
`serveur-impression`) est renvoyé depuis la base MariaDB : le backend a bien basculé.

## 9. Difficultés rencontrées

| Problème                                                                        | Cause                                                                  | Solution   |
|---------------------------------------------------------------------------------|------------------------------------------------------------------------|-------------|
| La VM ne démarrait plus (`No route to host`, `dnsmasq: Address already in use`) | Le service `dnsmasq` de mon poste occupait déjà le port 53 sur les ponts de Multipass | Arrêt temporaire du service `dnsmasq` de l'hôte, puis redémarrage de Multipass et de la VM |
| `interface 'veth-srv' doesn't exist` au démarrage de Kea                        | Après le redémarrage de la VM, le namespace et la paire `veth` n'existent plus (objets non persistants) | Relancer `dhcp-ns.sh` avant Kea |
| `unable to forward command to the dhcp4 service`                                | L'agent cherchait le socket dans `/tmp/`, Kea le crée dans `/run/kea/` | Correction du chemin dans `kea-ctrl-agent.conf` |
| `Failed to set DNS configuration: Link 3 not known` avec `dhclient`             | Son script configure `systemd-resolved` pour une interface absente hors du namespace | Sans conséquence : l'adresse et la route sont bien appliquées |

L'échec de Kea après le redémarrage est visible dans le journal :

![Échec de Kea après redémarrage](../img/dhcp-19-redemarrage.png)

## 10. Conclusion

| Objectif du TP                                                            | Réalisé         |
|---------------------------------------------------------------------------|-----------------|
| Installer Kea, configurer un sous-réseau avec pool et réservation par MAC | Sections 1 à 3  |
| Valider la syntaxe (`kea-dhcp4 -t`) et redémarrer le service              | Section 4       |
| Observer le cycle DORA (avec `tcpdump` au lieu de Wireshark)              | Section 5       |
| Vérifier que la MAC réservée reçoit toujours la même adresse              | Section 6       |
| Basculer vers MySQL et interroger les baux via l'API (`lease4-get-all`)   | Sections 7 et 8 |

Kea distribue les adresses du sous-réseau `192.168.10.0/24`, le client dont la MAC est
réservée reçoit toujours `192.168.10.50`, les baux sont stockés dans MariaDB et interrogeables
en SQL comme par l'API REST. Le client est simulé par un namespace réseau : les échanges DHCP
sont réels, mais ils ne touchent pas le réseau de la maison.
