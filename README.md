# DÃ©ploiement d'un portail de campus et test des pannes

## 1. PrÃ©sentation du projet

Ce projet consiste Ã  dÃ©ployer une infrastructure web de campus Ã  l'aide de **Docker Compose**. Elle comprend deux serveurs web, un reverse proxy Nginx, une interface d'administration de base de donnÃ©es et un serveur MariaDB.

L'objectif est de mettre en Å“uvre :
- La conteneurisation d'applications.
- La rÃ©partition de charge entre deux serveurs web.
- L'isolation des services Ã  travers plusieurs rÃ©seaux Docker.
- La persistance des donnÃ©es avec un volume nommÃ©.
- La gestion des pannes et la continuitÃ© du service.

## 2. Membres du groupe

**Groupe 09**

| NÂ° | Nom et prÃ©nom | ResponsabilitÃ© |
|---|---|---|
| 1 | NDJOMO MELINGUI CHRISTELLE | CrÃ©ation de l'image personnalisÃ©e et des serveurs web |
| 2 | ALOBWEDE LESNAR AHONE | Configuration du reverse proxy Nginx |
| 3 | NJOYA ARIEL RYAN | Orchestration Docker Compose, rÃ©seaux, MariaDB, Adminer et tests d'intÃ©gration |

## 3. Architecture technique

L'infrastructure comprend cinq services :

| Service | Image | RÃ´le |
|---|---|---|
| gateway | nginx:alpine | Reverse proxy et point d'entrÃ©e unique |
| web-a | portail-campus:1.0 | Premier serveur web |
| web-b | portail-campus:1.0 | DeuxiÃ¨me serveur web |
| adminer | adminer:4 | Interface d'administration de la base |
| db | mariadb:11.4 | Serveur de base de donnÃ©es |

### RÃ©partition des rÃ©seaux

Trois rÃ©seaux Docker de type bridge sont utilisÃ©s :

- **web_net** : gateway, web-a et web-b.
- **admin_net** : gateway et adminer.
- **data_net** : adminer et db.

La passerelle et la base de donnÃ©es ne partagent aucun rÃ©seau directement. Adminer joue le rÃ´le d'intermÃ©diaire entre les rÃ©seaux d'administration et de donnÃ©es.

### Persistance

La base MariaDB utilise un volume Docker nommÃ© :

`db_data`

Ce volume conserve les donnÃ©es mÃªme lorsque les conteneurs sont supprimÃ©s avec `docker compose down`, Ã  condition de ne pas utiliser l'option `-v`.

## 4. PrÃ©requis

- Docker Desktop installÃ© et dÃ©marrÃ©.
- Docker Compose disponible.
- Git installÃ©.
- Windows, Linux ou macOS.

## 5. Installation et dÃ©marrage

### Cloner le dÃ©pÃ´t

```bash
git clone https://github.com/Voldi05/docker-compose-campus.git
cd docker-compose-campus
```

### Configurer les variables d'environnement

Copier le fichier d'exemple :

```bash
cp .env.example .env
```

Sous PowerShell :

```powershell
Copy-Item .env.example .env
```

Modifier ensuite `.env` pour dÃ©finir des mots de passe robustes et diffÃ©rents pour l'utilisateur MariaDB et le compte root.

**Important :** le fichier `.env` contient des informations sensibles et ne doit jamais Ãªtre envoyÃ© sur GitHub.

### VÃ©rifier la configuration

```bash
docker compose config
```

### Construire l'image du portail

```bash
docker compose build web-a
```

### DÃ©marrer l'infrastructure

```bash
docker compose up -d
```

### VÃ©rifier les conteneurs

```bash
docker compose ps
```

La base de donnÃ©es doit apparaÃ®tre avec l'Ã©tat `healthy`.

## 6. AccÃ¨s aux services

| Service | Adresse |
|---|---|
| Portail du campus | http://localhost:8080/ |
| Interface Adminer | http://db.localhost:8080/ |
| VÃ©rification de santÃ© | http://localhost:8080/sante |

Pour se connecter Ã  Adminer :

- SystÃ¨me : MySQL
- Serveur : db
- Utilisateur : valeur de `MARIADB_USER` dans `.env`
- Mot de passe : valeur de `MARIADB_PASSWORD` dans `.env`
- Base de donnÃ©es : campus

## 7. Tests et rÃ©sultats

### Test A â€” Construction et dÃ©marrage

Commandes :

```bash
docker compose build web-a
docker compose up -d
docker compose ps
```

**RÃ©sultat :** image `portail-campus:1.0` construite avec succÃ¨s. Les cinq services ont dÃ©marrÃ© et MariaDB a atteint l'Ã©tat `healthy`.

L'accÃ¨s au portail et Ã  Adminer a Ã©tÃ© vÃ©rifiÃ©.

### Test B â€” RÃ©partition de charge

Commande PowerShell :

```powershell
1..10 | ForEach-Object {
    curl.exe -s -i http://localhost:8080/ |
    Select-String "X-Served-By"
}
```

**RÃ©sultat observÃ© :**
- web-a : 7 rÃ©ponses.
- web-b : 3 rÃ©ponses.

Les journaux de la passerelle montrent Ã©galement les adresses des deux serveurs en amont (`upstream`).

La rÃ©partition de charge fonctionne.

### Test C â€” Isolation des rÃ©seaux et exposition des ports

Commandes :

```bash
docker network inspect docker-compose-campus_web_net
docker network inspect docker-compose-campus_admin_net
docker network inspect docker-compose-campus_data_net
docker compose ps
```

**RÃ©sultat :**
- Les trois rÃ©seaux contiennent les services prÃ©vus.
- gateway et db ne partagent aucun rÃ©seau.
- Seul gateway expose un port sur la machine hÃ´te : `127.0.0.1:8080->80/tcp`.

### Test D â€” Panne d'un serveur web

ArrÃªt de web-a :

```bash
docker compose stop web-a
```

Envoi de cinq requÃªtes :

```powershell
1..5 | ForEach-Object {
    curl.exe -s -i http://localhost:8080/ |
    Select-String "HTTP/|X-Served-By"
}
```

**RÃ©sultat :** les cinq requÃªtes ont retournÃ© HTTP 200 avec l'en-tÃªte `X-Served-By: web-b`.

Le portail reste accessible malgrÃ© l'arrÃªt de web-a.

RedÃ©marrage :

```bash
docker compose start web-a
```

### Test E â€” Panne de la base de donnÃ©es

ArrÃªt de MariaDB :

```bash
docker compose stop db
```

VÃ©rification du portail :

```bash
curl.exe -i http://localhost:8080/
```

VÃ©rification de l'endpoint de santÃ© :

```bash
curl.exe -i http://localhost:8080/sante
```

**RÃ©sultat :** le portail reste accessible et `/sante` retourne HTTP 200 avec le message `OK`, mÃªme lorsque MariaDB est arrÃªtÃ©e.

RedÃ©marrage de la base :

```bash
docker compose start db
```

La base retrouve ensuite son Ã©tat `healthy`.

### Test F â€” Persistance des donnÃ©es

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

AprÃ¨s arrÃªt et redÃ©marrage du conteneur MariaDB, la ligne insÃ©rÃ©e a Ã©tÃ© retrouvÃ©e.

**RÃ©sultat :** la persistance des donnÃ©es lors du redÃ©marrage du conteneur a Ã©tÃ© vÃ©rifiÃ©e.

Le test complÃ©mentaire aprÃ¨s `docker compose down` puis `docker compose up -d` reste Ã  effectuer.

Attention : ne pas utiliser `docker compose down -v`, car cette commande supprime Ã©galement le volume nommÃ©.

## 8. Gestion des pannes et limites

### Panne de gateway

La passerelle constitue le point d'entrÃ©e unique de l'infrastructure. Si elle tombe en panne, les utilisateurs ne peuvent plus accÃ©der au portail ni Ã  Adminer, mÃªme si les autres conteneurs fonctionnent.

**Solution proposÃ©e :** mettre en place plusieurs instances de passerelle derriÃ¨re un rÃ©partiteur de charge externe, avec un mÃ©canisme de supervision et de basculement.

### Panne de la machine hÃ´te

Une panne de la machine qui hÃ©berge Docker entraÃ®ne l'indisponibilitÃ© de l'ensemble des services.

**Solution proposÃ©e :** prÃ©voir une infrastructure redondante sur plusieurs machines, des sauvegardes externalisÃ©es et un mÃ©canisme de reprise aprÃ¨s incident.

## 9. Diagnostic et rÃ©solution des problÃ¨mes

Quelques commandes utiles :

```bash
docker compose config
docker compose ps
docker compose logs gateway
docker compose logs db
docker compose logs adminer
docker network ls
docker volume ls
```

Un problÃ¨me de propriÃ©tÃ© du dÃ©pÃ´t Git a Ã©galement Ã©tÃ© rencontrÃ© sous Windows (`detected dubious ownership`). Il a Ã©tÃ© rÃ©solu en dÃ©clarant le rÃ©pertoire comme sÃ»r :

```bash
git config --global --add safe.directory D:/Projects/docker-compose-campus
```

Cette commande permet Ã  Git de reconnaÃ®tre le rÃ©pertoire comme dÃ©pÃ´t autorisÃ© pour l'utilisateur courant.

## 10. ArrÃªt de l'infrastructure

Pour arrÃªter et supprimer les conteneurs et rÃ©seaux crÃ©Ã©s par Compose :

```bash
docker compose down
```

Les donnÃ©es de MariaDB restent conservÃ©es dans le volume `db_data`.

Pour supprimer Ã©galement les volumes, il faudrait utiliser :

```bash
docker compose down -v
```

Cette derniÃ¨re commande est destructive pour les donnÃ©es persistantes.

## 11. Conclusion

Ce projet a permis de mettre en pratique le dÃ©ploiement d'une architecture web distribuÃ©e avec Docker Compose.

Les tests rÃ©alisÃ©s dÃ©montrent le fonctionnement du reverse proxy, la rÃ©partition de charge entre deux serveurs web, l'isolation des rÃ©seaux, ainsi que la continuitÃ© du portail lors de l'arrÃªt d'un serveur web ou de la base de donnÃ©es.

L'utilisation d'un volume nommÃ© permet Ã©galement de conserver les donnÃ©es MariaDB lors du redÃ©marrage du conteneur.
