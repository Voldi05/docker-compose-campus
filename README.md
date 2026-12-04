# Déploiement d'un portail de campus et test des pannes

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-Reverse%20Proxy-009639?logo=nginx&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-Database-003545?logo=mariadb&logoColor=white)

## 1. Présentation du projet

Ce projet consiste à concevoir et déployer une infrastructure web de campus à l'aide de **Docker et Docker Compose**.

L'architecture repose sur deux serveurs web, un reverse proxy Nginx, une interface d'administration de base de données et un serveur MariaDB.

L'objectif est de mettre en pratique les concepts suivants :

- Conteneurisation et orchestration de services.
- Construction et réutilisation d'images Docker personnalisées.
- Configuration d'un reverse proxy.
- Répartition de charge entre plusieurs serveurs web.
- Isolation des services à travers plusieurs réseaux Docker.
- Persistance des données avec un volume nommé.
- Gestion des pannes et continuité de service.

## 2. Membres du groupe

**Groupe 09**

| N° | Nom et prénom | Profil GitHub | Responsabilité |
|:---:|---|---|---|
| 1 | NDJOMO MELINGUI CHRISTELLE | [@christelleeeh](https://github.com/christelleeeh) | Création de l'image personnalisée et des serveurs web |
| 2 | ALOBWEDE LESNAR AHONE | [@veralesnar-ctrl](https://github.com/veralesnar-ctrl) | Configuration du reverse proxy Nginx |
| 3 | NJOYA ARIEL RYAN | [@Voldi05](https://github.com/Voldi05) | Orchestration Docker Compose, réseaux, MariaDB, Adminer et intégration |

### Répartition du travail

**Membre 1 — Portail et serveurs web**
- Création du Dockerfile personnalisé.
- Création de la page HTML du portail.
- Configuration Nginx des serveurs web.
- Identification des serveurs avec l'en-tête `X-Served-By`.

**Membre 2 — Reverse proxy**
- Configuration de Nginx comme passerelle.
- Routage selon le nom d'hôte.
- Répartition de charge entre web-a et web-b.
- Configuration des journaux et de l'endpoint `/sante`.

**Membre 3 — Infrastructure et intégration**
- Orchestration des cinq services avec Docker Compose.
- Configuration des trois réseaux.
- Déploiement de MariaDB et Adminer.
- Configuration du volume de persistance.
- Gestion des variables d'environnement.
- Tests d'intégration et de tolérance aux pannes.

## 3. Architecture technique

### 3.1 Services déployés

L'infrastructure comprend cinq services :

| Service | Image Docker | Fonction |
|---|---|---|
| `gateway` | `nginx:alpine` | Reverse proxy et point d'entrée unique |
| `web-a` | `portail-campus:1.0` | Premier serveur web |
| `web-b` | `portail-campus:1.0` | Deuxième serveur web |
| `adminer` | `adminer:4` | Interface d'administration de la base |
| `db` | `mariadb:11.4` | Serveur de base de données |

Les deux serveurs web utilisent la même image personnalisée `portail-campus:1.0`.

### 3.2 Architecture des réseaux

Trois réseaux Docker de type bridge assurent l'isolation des services.

| Réseau | Services connectés |
|---|---|
| `web_net` | gateway, web-a, web-b |
| `admin_net` | gateway, adminer |
| `data_net` | adminer, db |

**Principe de sécurité :**

La passerelle `gateway` et la base de données `db` ne partagent aucun réseau directement.

Adminer joue le rôle d'intermédiaire entre le réseau d'administration et le réseau de données.

### 3.3 Schéma logique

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

### 3.4 Persistance des données

MariaDB utilise un volume Docker nommé :

```text
db_data
```

Ce volume permet de conserver les données même après la suppression des conteneurs avec `docker compose down`.

Le volume est supprimé uniquement si l'on utilise explicitement une commande telle que `docker compose down -v`.

## 4. Structure du projet

```text
docker-compose-campus/
│
├── compose.yaml
├── .env
├── .env.example
├── .gitignore
├── README.md
│
├── portail/
│   ├── Dockerfile
│   ├── default.conf
│   └── index.html
│
└── proxy/
    └── default.conf
```

**Description des fichiers :**

| Fichier | Description |
|---|---|
| `compose.yaml` | Définition et orchestration des cinq services |
| `.env` | Variables d'environnement et mots de passe |
| `.env.example` | Modèle des variables nécessaires |
| `.gitignore` | Exclusion des fichiers sensibles |
| `portail/Dockerfile` | Construction de l'image personnalisée |
| `portail/default.conf` | Configuration Nginx des serveurs web |
| `portail/index.html` | Page d'accueil du campus |
| `proxy/default.conf` | Configuration du reverse proxy |
| `README.md` | Documentation du projet |

## 5. Prérequis

Pour exécuter le projet, il faut disposer de :

- Docker Desktop installé et démarré, ou Docker Engine.
- Docker Compose.
- Git.
- Un navigateur web.

Le projet est compatible avec Windows, Linux et macOS.

## 6. Installation et démarrage

### 6.1 Cloner le dépôt

```bash
git clone https://github.com/Voldi05/docker-compose-campus.git
cd docker-compose-campus
```

### 6.2 Configurer les variables d'environnement

Créer le fichier `.env` à partir du modèle fourni :

Sous Windows PowerShell :

```powershell
Copy-Item .env.example .env
```

Sous Linux ou macOS :

```bash
cp .env.example .env
```

Modifier ensuite le fichier `.env` avec des mots de passe robustes et différents pour l'utilisateur MariaDB et le compte root.

Exemple de structure :

```env
MARIADB_DATABASE=campus
MARIADB_USER=campus_user
MARIADB_PASSWORD=your_secure_password
MARIADB_ROOT_PASSWORD=your_secure_root_password
```

**Important :** le fichier `.env` contient des informations sensibles. Il ne doit jamais être publié sur GitHub.

Le fichier `.env.example`, quant à lui, peut être partagé car il ne doit contenir aucun véritable secret.

### 6.3 Vérifier la configuration Docker Compose

```bash
docker compose config
```

Cette commande permet de vérifier la syntaxe et la configuration finale des services, des réseaux, des volumes et des variables d'environnement.

### 6.4 Construire l'image du portail

```bash
docker compose build web-a
```

Cette commande construit l'image personnalisée `portail-campus:1.0` à partir du Dockerfile situé dans le répertoire `portail`.

### 6.5 Démarrer l'infrastructure

```bash
docker compose up -d
```

L'option `-d` permet de démarrer les conteneurs en arrière-plan.

### 6.6 Vérifier les conteneurs

```bash
docker compose ps
```

La base de données doit notamment atteindre l'état `healthy`.

## 7. Accès aux services

Une fois les conteneurs démarrés, les services sont accessibles aux adresses suivantes :

| Service | URL |
|---|---|
| Portail du campus | http://localhost:8080/ |
| Adminer | http://db.localhost:8080/ |
| Endpoint de santé | http://localhost:8080/sante |

### Connexion à Adminer

Les paramètres de connexion sont :

| Champ | Valeur |
|---|---|
| Système | MySQL |
| Serveur | db |
| Utilisateur | Valeur de `MARIADB_USER` |
| Mot de passe | Valeur de `MARIADB_PASSWORD` |
| Base de données | campus |

Les identifiants doivent correspondre aux valeurs définies dans le fichier `.env`.

## 8. Tests et résultats

Les tests suivants permettent de vérifier le fonctionnement de l'infrastructure et sa résistance aux pannes.

### Test A — Construction et démarrage de l'infrastructure

**Commandes :**

```bash
docker compose build web-a
docker compose up -d
docker compose ps
```

**Résultats observés :**

- L'image personnalisée `portail-campus:1.0` a été construite avec succès.
- Les cinq services ont démarré.
- MariaDB a atteint l'état `healthy`.
- Le portail est accessible depuis le navigateur.
- L'interface Adminer permet de se connecter à MariaDB.

**Conclusion :** le déploiement initial est fonctionnel.

### Test B — Répartition de charge

La passerelle Nginx distribue les requêtes entre `web-a` et `web-b`.

**Commande PowerShell :**

```powershell
1..10 | ForEach-Object {
    curl.exe -s -i http://localhost:8080/ |
    Select-String "X-Served-By"
}
```

**Résultats observés sur dix requêtes :**

| Serveur | Nombre de réponses |
|---|---:|
| web-a | 7 |
| web-b | 3 |

L'en-tête HTTP `X-Served-By` permet d'identifier le serveur qui a traité chaque requête.

Les journaux de la passerelle affichent également les adresses des serveurs en amont.

Commande de vérification :

```bash
docker compose logs --tail=30 gateway
```

**Conclusion :** les deux serveurs web participent à la répartition de charge.

### Test C — Isolation des réseaux et exposition des ports

**Commandes :**

```bash
docker network inspect docker-compose-campus_web_net
docker network inspect docker-compose-campus_admin_net
docker network inspect docker-compose-campus_data_net
docker compose ps
```

**Résultats observés :**

- `web_net` contient gateway, web-a et web-b.
- `admin_net` contient gateway et adminer.
- `data_net` contient adminer et db.
- gateway et db ne partagent aucun réseau.
- Seul gateway expose un port sur la machine hôte.

Port publié :

```text
127.0.0.1:8080 -> 80/tcp
```

Les autres services communiquent uniquement à travers leurs réseaux Docker internes.

**Conclusion :** l'isolation réseau et l'exposition des ports respectent l'architecture demandée.

### Test D — Panne d'un serveur web

Ce test permet de vérifier que le portail reste disponible lorsqu'un serveur web est arrêté.

**Arrêt de web-a :**

```bash
docker compose stop web-a
```

**Vérification de l'état des conteneurs :**

```bash
docker compose ps
```

**Envoi de cinq requêtes :**

```powershell
1..5 | ForEach-Object {
    curl.exe -s -i http://localhost:8080/ |
    Select-String "HTTP/|X-Served-By"
}
```

**Résultats observés :**

Les cinq requêtes ont retourné :

```text
HTTP/1.1 200 OK
X-Served-By: web-b
```

Le serveur web restant continue donc de répondre aux requêtes.

**Redémarrage de web-a :**

```bash
docker compose start web-a
```

**Conclusion :** le portail reste disponible malgré la panne de l'un des deux serveurs web.

### Test E — Panne de la base de données

Ce test permet de vérifier que l'indisponibilité de MariaDB n'entraîne pas l'arrêt du portail.

**Arrêt de MariaDB :**

```bash
docker compose stop db
```

**Vérification du portail :**

```bash
curl.exe -i http://localhost:8080/
```

**Vérification de l'endpoint de santé :**

```bash
curl.exe -i http://localhost:8080/sante
```

**Résultats observés :**

- Le portail reste accessible.
- L'endpoint `/sante` retourne HTTP 200.
- Le corps de la réponse contient `OK`.

**Redémarrage de MariaDB :**

```bash
docker compose start db
```

Après le redémarrage, MariaDB retrouve son état `healthy`.

**Conclusion :** l'indisponibilité de la base de données n'empêche pas le fonctionnement du portail, car les services web ne dépendent pas directement de MariaDB.

### Test F — Persistance des données

Ce test vérifie que les données MariaDB sont conservées grâce au volume Docker nommé `db_data`, même après la suppression et la recréation des conteneurs.

La table `verification` a été créée dans la base de données `campus` :

```sql
CREATE TABLE IF NOT EXISTS verification (
    message VARCHAR(80)
);

INSERT INTO verification (message)
VALUES ('Groupe 09');

SELECT * FROM verification;
```

**Résultat avant la suppression des conteneurs :**

```text
+-----------+
| message   |
+-----------+
| Groupe 09 |
+-----------+
```

**Procédure de vérification :**

```powershell
docker compose down
docker compose up -d
docker compose ps
```

Après le redémarrage de l'infrastructure, la requête suivante a été exécutée dans Adminer :

```sql
SELECT * FROM verification;
```

**Résultat observé après recréation des conteneurs :**

```text
+-----------+
| message   |
+-----------+
| Groupe 09 |
+-----------+
```

**Conclusion :** la donnée `Groupe 09` est toujours présente après `docker compose down` et `docker compose up -d`. Le volume nommé `db_data` assure donc correctement la persistance des données indépendamment du cycle de vie des conteneurs.

**Remarque :** la commande `docker compose down -v` supprimerait également le volume et entraînerait la perte des données persistantes.
## 9. Gestion des pannes et limites

### 9.1 Panne de web-a ou web-b

Si l'un des deux serveurs web devient indisponible, le reverse proxy peut continuer à distribuer les requêtes vers le serveur restant.

Cette situation a été vérifiée en arrêtant `web-a`.

### 9.2 Panne de la base de données

L'arrêt de MariaDB n'empêche pas l'accès au portail.

En revanche, les opérations qui nécessitent réellement la base de données ne peuvent plus être effectuées pendant la panne.

### 9.3 Panne de gateway

La passerelle constitue le point d'entrée unique de l'infrastructure.

Si elle tombe en panne, les utilisateurs ne peuvent plus accéder au portail ni à Adminer, même si les autres conteneurs fonctionnent.

**Solution proposée :**

- Déployer plusieurs instances de passerelle.
- Utiliser un répartiteur de charge externe.
- Mettre en place un mécanisme de supervision.
- Prévoir un basculement automatique vers une passerelle secondaire.

### 9.4 Panne de la machine hôte

Une panne de la machine qui héberge Docker peut entraîner l'indisponibilité de tous les services.

**Solution proposée :**

- Utiliser plusieurs machines ou serveurs.
- Prévoir des sauvegardes externalisées.
- Mettre en place une stratégie de reprise après incident.
- Superviser régulièrement l'état de l'infrastructure.

## 10. Diagnostic et résolution des problèmes

Les commandes suivantes permettent de diagnostiquer les problèmes courants.

**État des services :**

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

**Liste des réseaux Docker :**

```bash
docker network ls
```

**Liste des volumes :**

```bash
docker volume ls
```

### Problème Git rencontré

Lors de la manipulation du dépôt sous Windows, une erreur `detected dubious ownership` a été rencontrée.

Elle a été résolue en déclarant le répertoire du projet comme sûr :

```bash
git config --global --add safe.directory D:/Projects/docker-compose-campus
```

Cette commande permet à Git de reconnaître le répertoire comme un dépôt autorisé pour l'utilisateur courant.

## 11. Arrêt de l'infrastructure

Pour arrêter et supprimer les conteneurs et les réseaux créés par Docker Compose :

```bash
docker compose down
```

Les données MariaDB restent conservées dans le volume `db_data`.

Pour supprimer également les volumes :

```bash
docker compose down -v
```

**Attention :** cette dernière commande est destructive et entraîne la suppression des données persistantes stockées dans le volume.

## 12. Démonstration du projet

La démonstration peut être organisée en cinq minutes :

1. Présenter brièvement l'architecture et les cinq services.
2. Afficher les conteneurs avec `docker compose ps`.
3. Accéder au portail et montrer l'en-tête `X-Served-By`.
4. Effectuer plusieurs requêtes pour montrer la répartition de charge.
5. Arrêter `web-a` et montrer que le portail reste accessible via `web-b`.
6. Redémarrer `web-a` et présenter brièvement Adminer et MariaDB.

Chaque membre présente la partie dont il a assuré la réalisation.

## 13. Conclusion

Ce projet a permis de mettre en pratique le déploiement d'une architecture web distribuée avec Docker Compose.

Les tests réalisés démontrent :

- Le fonctionnement du reverse proxy Nginx.
- La répartition de charge entre deux serveurs web.
- L'isolation des services grâce aux réseaux Docker.
- La continuité du portail lors de l'arrêt d'un serveur web.
- L'indépendance du portail vis-à-vis de l'indisponibilité de MariaDB.
- La conservation des données grâce à un volume Docker nommé.

L'utilisation de Docker Compose facilite le déploiement, la gestion et la maintenance de cette infrastructure.

---

## Dépôt GitHub

Projet réalisé par le **Groupe 09**.

[Voir le dépôt GitHub — docker-compose-campus](https://github.com/Voldi05/docker-compose-campus)
