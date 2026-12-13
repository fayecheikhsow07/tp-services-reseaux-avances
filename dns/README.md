# TP DNS : BIND9, z  ones directe et inverse, secondaire, sécurisation

**Domaine :** `groupeX.lab` · **Réseau :** `192.168.X.0/24`

## Environnement et adaptation

| Machine | Rôle                 | Adresse            |
|---------|----------------------|--------------------|
| ns1     | DNS primaire (BIND9) | 192.168.30.10      |
| ns2     | DNS secondaire       | 192.168.30.11      |
| dhcp    | Kea                  | 192.168.30.5       |
| srv-web | SSH + noVNC          | 192.168.30.20      |
| client1 | client DHCP          | attribuée par DHCP |

**Adaptation :** le TP est prévu en binôme avec plusieurs machines. Je dispose d'une seule
VM (Multipass, Ubuntu 22.04) : chaque machine est simulée par un *namespace réseau*,
relié aux autres par un pont virtuel `br-lab`. Les échanges DNS et DHCP sont réels mais restent
dans la VM. Un NAT permet à `ns1` de joindre Internet (redirecteur).

## 1. Création du laboratoire

Un script crée le pont, les cinq namespaces et leurs adresses.

![Topologie du laboratoire](../img/dns-01-topologie.png)

## 2. Cache récursif sur ns1

BIND9 est installé dans la VM, puis le `named` de la VM elle-même est désactivé : chaque
machine du laboratoire lance sa propre instance dans son namespace, avec sa configuration dans
`/etc/bind/<machine>/`.

![Installation de BIND9](../img/dns-02-install-bind.png)

### Configuration (`named.conf.options` de ns1)

| Option                            | Rôle                                                            |
|-----------------------------------|-----------------------------------------------------------------|
| `acl "lan"`                       | réseau local et machine elle-même                               |
| `listen-on`                       | adresses sur lesquelles ns1 écoute (127.0.0.1 et 192.168.30.10) |
| `allow-query` / `allow-recursion` | seul le LAN peut interroger ns1 et utiliser son cache           |
| `forwarders`, `forward only`      | les noms extérieurs sont demandés à 1.1.1.1 et 8.8.8.8          |
| `dnssec-validation auto`          | validation DNSSEC avec les clés de la racine                    |

![Configuration de ns1](../img/dns-03-config-ns1.png)

### Démarrage dans le namespace

Un service `systemd` modèle (`named-lab@.service`) lance `named` dans le namespace voulu
avec `NetworkNamespacePath`. Il vérifie la configuration (`named-checkconf`) avant de démarrer.

![ns1 actif et en écoute sur le port 53](../img/dns-04-ns1-actif.png)

### Test du cache

La même requête est lancée deux fois depuis `srv-web` :

![Deux requêtes identiques](../img/dns-05-query-time.png)

| Requête | Query time | Explication                        |
|---------|------------|------------------------------------|
| 1re     | 203 msec   | ns1 doit interroger le redirecteur |
| 2de     | 0 msec     | réponse servie par le cache de ns1 |

### Test de l'ACL

Une requête dont l'adresse source est hors du LAN est refusée (`REFUSED`) :

![Requête refusée par l'ACL](../img/dns-06-acl-refused.png)
