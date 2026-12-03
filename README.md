## Environnement de test

| Rôle   | Machine               | Système          | Adresse IP                       |
|--------|-----------------------|------------------|----------------------------------|
| Client | Poste physique        | Ubuntu (hôte)    | 10.97.0.1 (passerelle Multipass) |
| Serveur| VM Multipass `server` | Ubuntu 22.04 LTS | 10.97.0.87                       |

La VM a été créée avec : `multipass launch 22.04 --name server --cpus 2 --memory 2G --disk 8G`
