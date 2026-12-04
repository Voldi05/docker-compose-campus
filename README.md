# DÃ©ploiement d'un portail de campus et test des pannes

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Reverse%20Proxy-009639?logo=nginx&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-Database-003545?logo=mariadb&logoColor=white)

## 1. PrÃ©sentation du projet

Ce projet consiste Ã  concevoir et dÃ©ployer une infrastructure web de campus Ã  l'aide de **Docker et Docker Compose**.

L'architecture repose sur deux serveurs web, un reverse proxy Nginx, une interface d'administration de base de donnÃ©es et un serveur MariaDB.

L'objectif est de mettre en pratique les concepts suivants :

- Conteneurisation et orchestration de services.
- Construction et rÃ©utilisation d'images Docker personnalisÃ©es.
- Configuration d'un reverse proxy.
- RÃ©partition de charge entre plusieurs serveurs web.
- Isolation des services Ã  travers plusieurs rÃ©seaux Docker.
- Persistance des donnÃ©es avec un volume nommÃ©.
- Gestion des pannes et continuitÃ© de service.

## 2. Membres du groupe

**Groupe 09**

| NÂ° | Nom et prÃ©nom | Profil GitHub | ResponsabilitÃ© |
|:---:|---|---|---|
| 1 | NDJOMO MELINGUI CHRISTELLE | [@christelleeeh](https://github.com/christelleeeh) | CrÃ©ation de l'image personnalisÃ©e et des serveurs web |
| 2 | ALOBWEDE LESNAR AHONE | [@veralesnar-ctrl](https://github.com/veralesnar-ctrl) | Configuration du reverse proxy Nginx |
| 3 | NJOYA ARIEL RYAN | [@Voldi05](https://github.com/Voldi05) | Orchestration Docker Compose, rÃ©seaux, MariaDB, Adminer et intÃ©gration |

### RÃ©partition du travail

**Membre 1 â€” Portail et serveurs web**
- CrÃ©ation du Dockerfile personnalisÃ©.
- CrÃ©ation de la page HTML du portail.
- Configuration Nginx des serveurs web.
- Identification des serveurs avec l'en-tÃªte `X-Served-By`.

**Membre 2 â€” Reverse proxy**
- Configuration de Nginx comme passerelle.
- Routage selon le nom d'hÃ´te.
- RÃ©partition de charge entre web-a et web-b.
- Configuration des journaux et de l'endpoint `/sante`.

**Membre 3 â€” Infrastructure et intÃ©gration**
- Orchestration des cinq services avec Docker Compose.
- Configuration des trois rÃ©seaux.
- DÃ©ploiement de MariaDB et Adminer.
- Configuration du volume de persistance.
- Gestion des variables d'environnement.
- Tests d'intÃ©gration et de tolÃ©rance aux pannes.

## 3. Architecture technique

### 3.1 Services dÃ©ployÃ©s

L'infrastructure comprend cinq services :

| Service | Image Docker | Fonction |
|---|---|---|
| `gateway` | `nginx:alpine` | Reverse proxy et point d'entrÃ©e unique |
| `web-a` | `portail-campus:1.0` | Premier serveur web |
| `web-b` | `portail-campus:1.0` | DeuxiÃ¨me serveur web |
| `adminer` | `adminer:4` | Interface d'administration de la base |
| `db` | `mariadb:11.4` | Serveur de base de donnÃ©es |

Les deux serveurs web utilisent la mÃªme image personnalisÃ©e `portail-campus:1.0`.

### 3.2 Architecture des rÃ©seaux

Trois rÃ©seaux Docker de type bridge assurent l'isolation des services.

| RÃ©seau | Services connectÃ©s |
|---|---|
| `web_net` | gateway, web-a, web-b |
| `admin_net` | gateway, adminer |
| `data_net` | adminer, db |

**Principe de sÃ©curitÃ© :**

La passerelle `gateway` et la base de donnÃ©es `db` ne partagent aucun rÃ©seau directement.

Adminer joue le rÃ´le d'intermÃ©diaire entre le rÃ©seau d'administration et le rÃ©seau de donnÃ©es.

### 3.3 SchÃ©ma logique

```text
                    UTILISATEUR
                         |
                         |
                  localhost:8080
                         |
                         v
                 +---------------+
                 |    GATEWAY    |
                 |  Nginx Proxy  |
                 +---------------+
                    /         \
                   /           \
             web_net           admin_net
               /                 \
              v                   v
       +-------------+        +----------+
       |   web-a     |        | Adminer  |
       |   Nginx     |        +----------+
       +-------------+             |
              \                    |
               \                   | data_net
                \                  |
                 v                 v
             +-------------+   +----------+
             |    web-b    |   | MariaDB  |
             |    Nginx    |   |    db    |
             +-------------+   +----------+
```

### 3.4 Persistance des donnÃ©es

MariaDB utilise un volume Docker nommÃ© :

```text
db_data
```

Ce volume permet de conserver les donnÃ©es mÃªme aprÃ¨s la suppression des conteneurs avec `docker compose down`.

Le volume est supprimÃ© uniquement si l'on utilise explicitement une commande telle que `docker compose down -v`.

## 4. Structure du projet

```text
docker-compose-campus/
â”‚
â”œâ”€â”€ compose.yaml
â”œâ”€â”€ .env
â”œâ”€â”€ .env.example
â”œâ”€â”€ .gitignore
â”œâ”€â”€ README.md
â”‚
â”œâ”€â”€ portail/
â”‚   â”œâ”€â”€ Dockerfile
â”‚   â”œâ”€â”€ default.conf
â”‚   â””â”€â”€ index.html
â”‚
â””â”€â”€ proxy/
    â””â”€â”€ default.conf
```

**Description des fichiers :**

| Fichier | Description |
|---|---|
| `compose.yaml` | DÃ©finition et orchestration des cinq services |
| `.env` | Variables d'environnement et mots de passe |
| `.env.example` | ModÃ¨le des variables nÃ©cessaires |
| `.gitignore` | Exclusion des fichiers sensibles |
| `portail/Dockerfile` | Construction de l'image personnalisÃ©e |
| `portail/default.conf` | Configuration Nginx des serveurs web |
| `portail/index.html` | Page d'accueil du campus |
| `proxy/default.conf` | Configuration du reverse proxy |
| `README.md` | Documentation du projet |

## 5. PrÃ©requis

Pour exÃ©cuter le projet, il faut disposer de :

- Docker Desktop installÃ© et dÃ©marrÃ©, ou Docker Engine.
- Docker Compose.
- Git.
- Un navigateur web.

Le projet est compatible avec Windows, Linux et macOS.

## 6. Installation et dÃ©marrage

### 6.1 Cloner le dÃ©pÃ´t

```bash
git clone https://github.com/Voldi05/docker-compose-campus.git
cd docker-compose-campus
```

### 6.2 Configurer les variables d'environnement

CrÃ©er le fichier `.env` Ã  partir du modÃ¨le fourni :

Sous Windows PowerShell :

```powershell
Copy-Item .env.example .env
```

Sous Linux ou macOS :

```bash
cp .env.example .env
```

Modifier ensuite le fichier `.env` avec des mots de passe robustes et diffÃ©rents pour l'utilisateur MariaDB et le compte root.

Exemple de structure :

```env
MARIADB_DATABASE=campus
MARIADB_USER=campus_user
MARIADB_PASSWORD=your_secure_password
MARIADB_ROOT_PASSWORD=your_secure_root_password
```

**Important :** le fichier `.env` contient des informations sensibles. Il ne doit jamais Ãªtre publiÃ© sur GitHub.

Le fichier `.env.example`, quant Ã  lui, peut Ãªtre partagÃ© car il ne doit contenir aucun vÃ©ritable secret.

### 6.3 VÃ©rifier la configuration Docker Compose

```bash
docker compose config
```

Cette commande permet de vÃ©rifier la syntaxe et la configuration finale des services, des rÃ©seaux, des volumes et des variables d'environnement.

### 6.4 Construire l'image du portail

```bash
docker compose build web-a
```

Cette commande construit l'image personnalisÃ©e `portail-campus:1.0` Ã  partir du Dockerfile situÃ© dans le rÃ©pertoire `portail`.

### 6.5 DÃ©marrer l'infrastructure

```bash
docker compose up -d
```

L'option `-d` permet de dÃ©marrer les conteneurs en arriÃ¨re-plan.

### 6.6 VÃ©rifier les conteneurs

```bash
docker compose ps
```

La base de donnÃ©es doit notamment atteindre l'Ã©tat `healthy`.

## 7. AccÃ¨s aux services

Une fois les conteneurs dÃ©marrÃ©s, les services sont accessibles aux adresses suivantes :

| Service | URL |
|---|---|
| Portail du campus | http://localhost:8080/ |
| Adminer | http://db.localhost:8080/ |
| Endpoint de santÃ© | http://localhost:8080/sante |

### Connexion Ã  Adminer

Les paramÃ¨tres de connexion sont :

| Champ | Valeur |
|---|---|
| SystÃ¨me | MySQL |
| Serveur | db |
| Utilisateur | Valeur de `MARIADB_USER` |
| Mot de passe | Valeur de `MARIADB_PASSWORD` |
| Base de donnÃ©es | campus |

Les identifiants doivent correspondre aux valeurs dÃ©finies dans le fichier `.env`.

## 8. Tests et rÃ©sultats

Les tests suivants permettent de vÃ©rifier le fonctionnement de l'infrastructure et sa rÃ©sistance aux pannes.

### Test A â€” Construction et dÃ©marrage de l'infrastructure

**Commandes :**

```bash
docker compose build web-a
docker compose up -d
docker compose ps
```

**RÃ©sultats observÃ©s :**

- L'image personnalisÃ©e `portail-campus:1.0` a Ã©tÃ© construite avec succÃ¨s.
- Les cinq services ont dÃ©marrÃ©.
- MariaDB a atteint l'Ã©tat `healthy`.
- Le portail est accessible depuis le navigateur.
- L'interface Adminer permet de se connecter Ã  MariaDB.

**Conclusion :** le dÃ©ploiement initial est fonctionnel.

### Test B â€” RÃ©partition de charge

La passerelle Nginx distribue les requÃªtes entre `web-a` et `web-b`.

**Commande PowerShell :**

```powershell
1..10 | ForEach-Object {
    curl.exe -s -i http://localhost:8080/ |
    Select-String "X-Served-By"
}
```

**RÃ©sultats observÃ©s sur dix requÃªtes :**

| Serveur | Nombre de rÃ©ponses |
|---|---:|
| web-a | 7 |
| web-b | 3 |

L'en-tÃªte HTTP `X-Served-By` permet d'identifier le serveur qui a traitÃ© chaque requÃªte.

Les journaux de la passerelle affichent Ã©galement les adresses des serveurs en amont.

Commande de vÃ©rification :

```bash
docker compose logs --tail=30 gateway
```

**Conclusion :** les deux serveurs web participent Ã  la rÃ©partition de charge.

### Test C â€” Isolation des rÃ©seaux et exposition des ports

**Commandes :**

```bash
docker network inspect docker-compose-campus_web_net
docker network inspect docker-compose-campus_admin_net
docker network inspect docker-compose-campus_data_net
docker compose ps
```

**RÃ©sultats observÃ©s :**

- `web_net` contient gateway, web-a et web-b.
- `admin_net` contient gateway et adminer.
- `data_net` contient adminer et db.
- gateway et db ne partagent aucun rÃ©seau.
- Seul gateway expose un port sur la machine hÃ´te.

Port publiÃ© :

```text
127.0.0.1:8080 -> 80/tcp
```

Les autres services communiquent uniquement Ã  travers leurs rÃ©seaux Docker internes.

**Conclusion :** l'isolation rÃ©seau et l'exposition des ports respectent l'architecture demandÃ©e.

### Test D â€” Panne d'un serveur web

Ce test permet de vÃ©rifier que le portail reste disponible lorsqu'un serveur web est arrÃªtÃ©.

**ArrÃªt de web-a :**

```bash
docker compose stop web-a
```

**VÃ©rification de l'Ã©tat des conteneurs :**

```bash
docker compose ps
```

**Envoi de cinq requÃªtes :**

```powershell
1..5 | ForEach-Object {
    curl.exe -s -i http://localhost:8080/ |
    Select-String "HTTP/|X-Served-By"
}
```

**RÃ©sultats observÃ©s :**

Les cinq requÃªtes ont retournÃ© :

```text
HTTP/1.1 200 OK
X-Served-By: web-b
```

Le serveur web restant continue donc de rÃ©pondre aux requÃªtes.

**RedÃ©marrage de web-a :**

```bash
docker compose start web-a
```

**Conclusion :** le portail reste disponible malgrÃ© la panne de l'un des deux serveurs web.

### Test E â€” Panne de la base de donnÃ©es

Ce test permet de vÃ©rifier que l'indisponibilitÃ© de MariaDB n'entraÃ®ne pas l'arrÃªt du portail.

**ArrÃªt de MariaDB :**

```bash
docker compose stop db
```

**VÃ©rification du portail :**

```bash
curl.exe -i http://localhost:8080/
```

**VÃ©rification de l'endpoint de santÃ© :**

```bash
curl.exe -i http://localhost:8080/sante
```

**RÃ©sultats observÃ©s :**

- Le portail reste accessible.
- L'endpoint `/sante` retourne HTTP 200.
- Le corps de la rÃ©ponse contient `OK`.

**RedÃ©marrage de MariaDB :**

```bash
docker compose start db
```

AprÃ¨s le redÃ©marrage, MariaDB retrouve son Ã©tat `healthy`.

**Conclusion :** l'indisponibilitÃ© de la base de donnÃ©es n'empÃªche pas le fonctionnement du portail, car les services web ne dÃ©pendent pas directement de MariaDB.

### Test F â€” Persistance des donnÃ©es

Ce test permet de vÃ©rifier la conservation des donnÃ©es grÃ¢ce au volume Docker nommÃ© `db_data`.

Une table de test a Ã©tÃ© crÃ©Ã©e dans MariaDB :

```sql
CREATE TABLE test_compose (
    id INT AUTO_INCREMENT PRIMARY KEY,
    message VARCHAR(100)
);

INSERT INTO test_compose (message)
VALUES ('Connexion MariaDB reussie');

SELECT * FROM test_compose;
```

**RÃ©sultat observÃ© :**

```text
+----+---------------------------+
| id | message                   |
+----+---------------------------+
|  1 | Connexion MariaDB reussie |
+----+---------------------------+
```

AprÃ¨s l'arrÃªt et le redÃ©marrage du conteneur MariaDB, la ligne insÃ©rÃ©e a Ã©tÃ© retrouvÃ©e.

**Conclusion :** la persistance des donnÃ©es aprÃ¨s redÃ©marrage du conteneur a Ã©tÃ© vÃ©rifiÃ©e.

Le test complÃ©mentaire aprÃ¨s `docker compose down` puis `docker compose up -d` reste Ã  effectuer.

Attention : ne pas utiliser `docker compose down -v` pendant ce test, car cette commande supprimerait Ã©galement le volume.

## 9. Gestion des pannes et limites

### 9.1 Panne de web-a ou web-b

Si l'un des deux serveurs web devient indisponible, le reverse proxy peut continuer Ã  distribuer les requÃªtes vers le serveur restant.

Cette situation a Ã©tÃ© vÃ©rifiÃ©e en arrÃªtant `web-a`.

### 9.2 Panne de la base de donnÃ©es

L'arrÃªt de MariaDB n'empÃªche pas l'accÃ¨s au portail.

En revanche, les opÃ©rations qui nÃ©cessitent rÃ©ellement la base de donnÃ©es ne peuvent plus Ãªtre effectuÃ©es pendant la panne.

### 9.3 Panne de gateway

La passerelle constitue le point d'entrÃ©e unique de l'infrastructure.

Si elle tombe en panne, les utilisateurs ne peuvent plus accÃ©der au portail ni Ã  Adminer, mÃªme si les autres conteneurs fonctionnent.

**Solution proposÃ©e :**

- DÃ©ployer plusieurs instances de passerelle.
- Utiliser un rÃ©partiteur de charge externe.
- Mettre en place un mÃ©canisme de supervision.
- PrÃ©voir un basculement automatique vers une passerelle secondaire.

### 9.4 Panne de la machine hÃ´te

Une panne de la machine qui hÃ©berge Docker peut entraÃ®ner l'indisponibilitÃ© de tous les services.

**Solution proposÃ©e :**

- Utiliser plusieurs machines ou serveurs.
- PrÃ©voir des sauvegardes externalisÃ©es.
- Mettre en place une stratÃ©gie de reprise aprÃ¨s incident.
- Superviser rÃ©guliÃ¨rement l'Ã©tat de l'infrastructure.

## 10. Diagnostic et rÃ©solution des problÃ¨mes

Les commandes suivantes permettent de diagnostiquer les problÃ¨mes courants.

**Ã‰tat des services :**

```bash
docker compose ps
```

**Configuration finale :**

```bash
docker compose config
```

**Journaux de la passerelle :**

```bash
docker compose logs gateway
```

**Journaux de MariaDB :**

```bash
docker compose logs db
```

**Journaux d'Adminer :**

```bash
docker compose logs adminer
```

**Liste des rÃ©seaux Docker :**

```bash
docker network ls
```

**Liste des volumes :**

```bash
docker volume ls
```

### ProblÃ¨me Git rencontrÃ©

Lors de la manipulation du dÃ©pÃ´t sous Windows, une erreur `detected dubious ownership` a Ã©tÃ© rencontrÃ©e.

Elle a Ã©tÃ© rÃ©solue en dÃ©clarant le rÃ©pertoire du projet comme sÃ»r :

```bash
git config --global --add safe.directory D:/Projects/docker-compose-campus
```

Cette commande permet Ã  Git de reconnaÃ®tre le rÃ©pertoire comme un dÃ©pÃ´t autorisÃ© pour l'utilisateur courant.

## 11. ArrÃªt de l'infrastructure

Pour arrÃªter et supprimer les conteneurs et les rÃ©seaux crÃ©Ã©s par Docker Compose :

```bash
docker compose down
```

Les donnÃ©es MariaDB restent conservÃ©es dans le volume `db_data`.

Pour supprimer Ã©galement les volumes :

```bash
docker compose down -v
```

**Attention :** cette derniÃ¨re commande est destructive et entraÃ®ne la suppression des donnÃ©es persistantes stockÃ©es dans le volume.

## 12. DÃ©monstration du projet

La dÃ©monstration peut Ãªtre organisÃ©e en cinq minutes :

1. PrÃ©senter briÃ¨vement l'architecture et les cinq services.
2. Afficher les conteneurs avec `docker compose ps`.
3. AccÃ©der au portail et montrer l'en-tÃªte `X-Served-By`.
4. Effectuer plusieurs requÃªtes pour montrer la rÃ©partition de charge.
5. ArrÃªter `web-a` et montrer que le portail reste accessible via `web-b`.
6. RedÃ©marrer `web-a` et prÃ©senter briÃ¨vement Adminer et MariaDB.

Chaque membre prÃ©sente la partie dont il a assurÃ© la rÃ©alisation.

## 13. Conclusion

Ce projet a permis de mettre en pratique le dÃ©ploiement d'une architecture web distribuÃ©e avec Docker Compose.

Les tests rÃ©alisÃ©s dÃ©montrent :

- Le fonctionnement du reverse proxy Nginx.
- La rÃ©partition de charge entre deux serveurs web.
- L'isolation des services grÃ¢ce aux rÃ©seaux Docker.
- La continuitÃ© du portail lors de l'arrÃªt d'un serveur web.
- L'indÃ©pendance du portail vis-Ã -vis de l'indisponibilitÃ© de MariaDB.
- La conservation des donnÃ©es grÃ¢ce Ã  un volume Docker nommÃ©.

L'utilisation de Docker Compose facilite le dÃ©ploiement, la gestion et la maintenance de cette infrastructure.

---

## DÃ©pÃ´t GitHub

Projet rÃ©alisÃ© par le **Groupe 09**.

[Voir le dÃ©pÃ´t GitHub â€” docker-compose-campus](https://github.com/Voldi05/docker-compose-campus)
