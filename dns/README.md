# TP DNS : BIND9, zones directe et inverse, secondaire, sécurisation

**Domaine :** `groupe30.lab` · **Réseau :** `192.168.30.0/24`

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

## 3. Zone directe `groupe30.lab`

`client1` reçoit provisoirement l'adresse 192.168.30.50 et utilise `ns1` comme résolveur
(`/etc/netns/client1/resolv.conf`). L'adresse définitive viendra de Kea à la partie 4.

### Fichier de zone

| Type  | Nom                             | Valeur                                           | Rôle                                     |
|-------|---------------------------------|--------------------------------------------------|------------------------------------------|
| SOA   | `@`                             | `ns1.groupe30.lab.` / `hostmaster.groupe30.lab.` | identité de la zone, serial `2026121301` |
| NS    | `@`                             | `ns1`, `ns2`                                     | serveurs faisant autorité                |
| A     | `ns1`, `ns2`, `dhcp`, `srv-web` | 192.168.30.10, .11, .5, .20                      | machines fixes                           |
| CNAME | `ssh`, `novnc`                  | `srv-web.groupe30.lab.`                          | alias de service                         |
| MX    | `@`                             | `10 srv-web.groupe30.lab.`                       | serveur de courrier                      |
| TXT   | `@`                             | `"v=spf1 mx -all"`                               | politique SPF                            |

`client1` n'a pas d'enregistrement A : son adresse est dynamique (DHCP).
Les durées du SOA sont courtes (refresh 3600 s, retry 600 s) pour que la propagation vers le
secondaire soit visible à la partie 5.

![Fichier de zone](../img/dns-07-zone.png)

La zone est déclarée dans `named.conf.local` (`type primary`).

### Validation

![named-checkzone et rechargement](../img/dns-08-checkzone.png)

### Tests avec `dig` depuis client1

Le drapeau `aa` prouve que `ns1` fait autorité pour la zone :

![Réponse avec drapeau aa](../img/dns-09-dig-aa.png)

![Tous les enregistrements](../img/dns-10-dig-records.png)

## 4. Connexion par nom : SSH et noVNC

Trois services sont lancés dans le namespace `srv-web` avec `systemd-run` (propriété
`NetworkNamespacePath`) : un serveur SSH, une session VNC (affichage `:2`) et le proxy noVNC
(port 6080). Ils héritent des configurations des TP précédents.

![Services de srv-web](../img/dns-11-services-srvweb.png)

### SSH par nom

Depuis `client1`, les alias `ssh` et `novnc` résolvent vers `srv-web` (192.168.30.20).
La connexion se fait avec le nom `ssh.groupe30.lab` :

![Connexion SSH par nom](../img/dns-12-ssh-par-nom.png)

`ip -br a` dans la session montre uniquement l'adresse 192.168.30.20 : la connexion atterrit
bien sur `srv-web`.
L'empreinte du serveur est celle de la VM, car le sshd du namespace utilise les mêmes clés d'hôte.
### noVNC par nom

Depuis `client1`, la page noVNC répond à `http://novnc.groupe30.lab:6080/vnc.html`
(`HTTP/1.1 200 OK`). Pour l'affichage dans le navigateur de mon poste, un tunnel SSH
(`ssh -L 6080:192.168.30.20:6080`) relie mon poste à `srv-web`, et le navigateur traduit
`novnc.groupe30.lab` vers ce tunnel (règle `--host-resolver-rules` limitée à cette
fenêtre). La résolution par `ns1` est donc prouvée par le test de `client1`, et le tunnel ne sert
qu'à afficher la page.

![noVNC par nom](../img/dns-13-novnc-par-nom.png)

## 5. Zone inverse `30.168.192.in-addr.arpa`

Pour le réseau 192.168.30.0/24, la zone inverse s'appelle `30.168.192.in-addr.arpa` (les trois
premiers octets dans l'ordre inverse). Elle contient un enregistrement PTR par machine fixe : dans un
PTR, seul le dernier octet est écrit à gauche. `client1`, dont l'adresse est dynamique, n'en a pas.

| Dernier octet | PTR                     |
|---------------|-------------------------|
| 5             | `dhcp.groupe30.lab.`    |
| 10            | `ns1.groupe30.lab.`     |
| 11            | `ns2.groupe30.lab.`     |
| 20            | `srv-web.groupe30.lab.` |

![Zone inverse et déclaration](../img/dns-14-zone-inverse.png)

### Validation

![named-checkzone de la zone inverse](../img/dns-15-checkzone-inverse.png)

### Tests avec `dig -x` depuis client1

Le drapeau `aa` montre que `ns1` fait autorité pour la zone inverse :

![dig -x](../img/dns-16-dig-x.png)

Un aller-retour nom → adresse → nom retombe sur le même nom pour les quatre machines. Pour
l'adresse de `client1` (192.168.30.50), la réponse est `NXDOMAIN` : le serveur fait autorité
sur la zone mais aucun PTR n'existe pour cette adresse dynamique.

![Cohérence directe et inverse](../img/dns-17-coherence.png)

## 6. Intégration de Kea

Kea (le même logiciel que dans le TP DHCP) tourne dans le namespace `dhcp` (192.168.30.5)
avec une configuration dédiée (`/etc/kea/kea-dhcp4-lab.conf`, service temporaire `lab-kea`) :

| Option distribuée                    | Valeur                                   |
|--------------------------------------|------------------------------------------|
| Pool                                 | 192.168.30.100 à 192.168.30.200          |
| Routeur (`routers`)                  | 192.168.30.1                             |
| Serveurs DNS (`domain-name-servers`) | 192.168.30.10 (ns1), 192.168.30.11 (ns2) |
| Domaine (`domain-name`)              | groupe30.lab                             |

![Configuration et démarrage de Kea](../img/dns-18-kea-lab.png)

### Demande d'adresse par client1

`client1` perd son adresse provisoire et demande la sienne :

![dhclient sur client1](../img/dns-19-dhclient.png)

`client1` reçoit 192.168.30.100/24, la route par défaut, les deux serveurs DNS et le domaine
`groupe30.lab`, comme le montre le fichier de bail de `dhclient` :

![Options reçues](../img/dns-20-options-recues.png)

**Remarque :** sur ce laboratoire, le script de `dhclient` ne met pas à jour le `resolv.conf` du
namespace (il s'adresse au `systemd-resolved` de la VM : `Link ... not known`). Les options reçues
(`domain-name-servers` et `domain-name`) ont donc été recopiées à la main dans
`/etc/netns/client1/resolv.conf`, ce que fait normalement `dhclient-script`.

### Test du nom court

Avec `search groupe30.lab`, `ping srv-web` résout le nom court :

![ping srv-web](../img/dns-21-ping-nom-court.png)

## 7. Serveur secondaire ns2

### Configuration

| Machine          | Zone                      | Directives                                                                          |
|------------------|---------------------------|-------------------------------------------------------------------------------------|
| ns1 (primaire)   | `groupe30.lab` et inverse | `notify yes`, `also-notify { 192.168.30.11; }`, `allow-transfer { 192.168.30.11; }` |
| ns2 (secondaire) | idem                      | `type secondary`, `primaries { 192.168.30.10; }`, `allow-transfer { none; }`        |

`ns2` garde la récursivité et les redirecteurs de `ns1`, car Kea le distribue aussi comme
serveur DNS. Ses fichiers de zone sont enregistrés dans `/var/cache/bind/ns2/`.

![Configuration du primaire et du secondaire](../img/dns-22-config-secondaire.png)

### Transfert initial

Au démarrage, `ns2` obtient les deux zones par transfert depuis `ns1` (serial 2026121301).
Les deux serveurs ont le même serial et `ns2` répond avec le drapeau `aa`.

![Transfert initial](../img/dns-23-transfert-initial.png)

### Propagation d'une modification

Sur `ns1`, le serial passe à `2026121302` et l'enregistrement `test` est ajouté.
`ns1` notifie `ns2`, qui transfère la zone : l'enregistrement est ensuite servi par `ns2`.

![Propagation](../img/dns-24-propagation.png)

Sans incrément du serial, le secondaire ne recopierait pas la zone.

### Tentative d'AXFR

`client1` ne peut pas transférer la zone (ni depuis `ns1`, ni depuis `ns2`) : le transfert est
réservé à l'adresse de `ns2`, qui l'obtient sans problème.

![AXFR refusé au client, autorisé à ns2](../img/dns-25-axfr.png)

### Arrêt de ns1

Avec `ns1` arrêté, l'interrogation de son adresse échoue (`connection refused`), mais
`client1` continue de résoudre les noms de la zone et les noms extérieurs : le résolveur bascule
sur `ns2`, deuxième serveur reçu par DHCP.

![Résolution avec ns1 arrêté](../img/dns-26-ns1-arrete.png)

## 8. Sécurisation

### 8.1 Transfert de zone protégé par une clé TSIG

Une clé HMAC-SHA256 (`transfer-key`) est générée avec `tsig-keygen`. Elle est stockée dans
`/etc/bind/transfer.key` (droits `640`, propriétaire `root:bind`) et incluse dans la configuration de
`ns1` et de `ns2`. Le secret n'est pas montré dans ce rapport.

![Clé TSIG et directives](../img/dns-27-cle-tsig.png)

Sur `ns1`, `allow-transfer { key transfer-key; }` remplace l'autorisation par adresse IP.
Tant que `ns2` ne connaît pas la clé, son transfert est refusé (`REFUSED` côté `ns2`, `denied` côté `ns1`) :

![Transfert refusé sans clé](../img/dns-28-transfert-refuse.png)

Sur `ns2`, la directive `server 192.168.30.10 { keys transfer-key; }` lui donne la clé : le
transfert réussit et les journaux des deux serveurs indiquent `TSIG transfer-key`.

![Transfert signé avec TSIG](../img/dns-29-transfert-tsig.png)

Depuis `client1`, l'AXFR échoue sans clé, mais réussit avec la clé (`dig -k`) : la clé autorise
son détenteur quelle que soit son adresse. Sa protection est donc essentielle.

![AXFR sans et avec clé](../img/dns-30-axfr-cle.png)

### 8.2 Version de BIND masquée

Les directives `version none;` et `hostname none;` sont ajoutées dans `named.conf.options`. Avant, la requête
`dig version.bind chaos txt` révélait la version exacte ; après, elle ne renvoie plus aucune version (`status: NOERROR`, `ANSWER: 0`).

![Version avant et après](../img/dns-31-version.png)

### 8.3 Filtrage du port 53 (TCP et UDP)

Le pare-feu `iptables` de chaque serveur n'accepte le port 53 (UDP et TCP) que depuis le réseau
local 192.168.30.0/24 et abandonne le reste. Les connexions déjà établies, la boucle locale et l'ICMP sont
autorisés.

![Règles iptables](../img/dns-32-pare-feu.png)

Une requête depuis une adresse source hors du LAN reçoit un délai dépassé, en UDP comme en TCP
(les compteurs des règles `DROP` augmentent), alors que le LAN est servi normalement et que
les transferts de zone continuent de fonctionner. La requête n'arrive même plus à `named`, alors
qu'avec l'ACL seule (partie 2) elle était refusée par BIND : les deux protections se cumulent.

![Tests de filtrage](../img/dns-33-test-filtrage.png)

### 8.4 Analyse des journaux

La journalisation des requêtes est activée temporairement (`rndc querylog on`), puis analysée avec
`journalctl` : requêtes par client, noms les plus demandés et événements de sécurité.

![Analyse des journaux](../img/dns-34-journaux.png)

Les journaux montrent le transfert de zone refusé (AXFR sans clé) et le transfert accepté avec la clé
TSIG, ce qui permet de détecter des tentatives d'exfiltration de la zone.

## 9. Difficultés rencontrées et observations

| Observation | Cause | Conséquence / solution |
|---|---|---|
| `client1` ne recevait pas sa configuration DNS par `dhclient` | Le script de `dhclient` s'adresse au `systemd-resolved` de la VM (`Link ... not known`), pas au namespace | `resolv.conf` du namespace renseigné à la main avec les options reçues (section 6) |
| Le journal de `ns1` indique `AXFR-style IXFR` lors de la propagation | Le fichier de zone a été modifié à la main, sans journal d'incréments : `ns1` envoie la zone entière | Sans effet : `ns2` reçoit bien le nouveau serial |
| Avec `ns1` arrêté, `dig` affiche trois `connection refused` avant la réponse | Le résolveur de `client1` interroge `ns1` en premier, puis passe à `ns2` | La résolution aboutit toujours (machine éteinte : délai d'attente plus long) |
| `dig version.bind chaos txt` ne renvoie plus rien après `version none;` | BIND répond sans enregistrement (`status: NOERROR`, `ANSWER: 0`) | La version n'est plus divulguée |

**Limite :** les namespaces, les services lancés avec `systemd-run` (SSH, VNC, noVNC, Kea) et les
règles `iptables` ne survivent pas à un redémarrage de la VM : le script `dns-lab.sh` et les commandes des
sections 6, 7 et 8 doivent être rejoués.

## 10. Conclusion

| Partie du TP | Résultat |
|---|---|
| 1. Cache récursif | `Query time` de 203 ms puis 0 ms pour la même requête ; ACL limitée au LAN (`REFUSED` ailleurs) |
| 2. Zone directe | SOA, NS, A, CNAME, MX et TXT validés avec `named-checkzone` et `dig` (drapeau `aa`) ; SSH et noVNC par nom |
| 3. Zone inverse | PTR des quatre machines fixes ; aller-retour nom → adresse → nom cohérent |
| 4. Intégration Kea | `client1` reçoit 192.168.30.100, les deux serveurs DNS et le domaine `groupe30.lab` ; `ping srv-web` en nom court |
| 5. Secondaire | `ns2` copie les zones, `notify` propage le serial 2026121302, l'AXFR est refusé à `client1`, la résolution continue avec `ns1` arrêté |
| 6. Sécurisation | transfert protégé par TSIG, version masquée, port 53 filtré (UDP et TCP), journaux analysés |

Les cinq machines du TP sont simulées par des namespaces réseau d'une seule VM : les échanges DNS et DHCP sont
réels, mais l'architecture reste celle d'un laboratoire, sans le réseau d'un binôme.
