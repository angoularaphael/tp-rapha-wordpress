# TP Docker - WordPress + MySQL

TP du cours "Virtualisation & conteneurs Docker". Le but : faire tourner un WordPress branché sur une base MySQL, uniquement avec des conteneurs, et montrer que les données survivent quand on supprime les conteneurs.

J'ai fait les trois niveaux :

- **Niveau 1 - Novice** : tout à la main en ligne de commande (réseau, volumes, MySQL, WordPress).
- **Niveau 2 - Engineer** : ma propre image WordPress avec un Dockerfile, health check, restart policy, limite à 512 Mo, inspection du réseau et mots de passe sortis dans un `.env`.
- **Niveau 3 - Architect** : toute la stack dans un `docker-compose.yml`, avec phpMyAdmin en plus et MySQL qui n'est plus accessible depuis l'extérieur.

## Environnement

- Windows 11, terminal PowerShell dans VS Code
- Docker Desktop 29.10.2 (moteur WSL2)
- Images : `mysql:8.4`, `wordpress:7.2-apache`, `phpmyadmin:5.2`

J'ai choisi des tags précis plutôt que `latest`, comme conseillé dans le cours : `latest` change dans le temps et on ne sait jamais vraiment ce qu'on récupère.

## Contenu du repo

| Fichier | Rôle |
|---|---|
| `Dockerfile` | mon image WordPress (niveau 2) |
| `uploads.ini` | config PHP copiée dans l'image |
| `docker-compose.yml` | la stack complète (niveau 3) |
| `.env.example` | les variables à remplir, sans les vrais mots de passe |
| `.gitignore` | empêche le `.env` de partir sur GitHub |
| `screenshots/` | toutes les captures du TP |

## Lancer le projet

```powershell
docker volume create dbdata
docker volume create wpdata
copy .env.example .env
```

Remplir les mots de passe dans `.env`, puis :

```powershell
docker compose up -d --build
```

- Site : http://localhost:3000
- phpMyAdmin : http://localhost:8081

---

## Niveau 1 - WordPress + MySQL en CLI

Le schéma de ce que j'ai monté :

```
navigateur --> localhost:3000 --> [ web : WordPress ] --db:3306--> [ db : MySQL ]
                                         |                               |
                                   volume wpdata                   volume dbdata
                     (tout ça sur le réseau wp-net)
```

### 1. Le réseau

```powershell
docker network create wp-net
docker network ls
```

Par défaut, un conteneur est isolé des autres. Pour que WordPress puisse parler à MySQL, il faut les mettre sur le même réseau. L'avantage d'un réseau qu'on crée soi-même, c'est que Docker y ajoute un DNS interne : WordPress pourra joindre la base juste avec son nom (`db`), sans connaître son adresse IP.

Le réseau `wp-net` apparaît bien, en driver `bridge` :

![Création du réseau](screenshots/capture-network.png)

### 2. Les volumes

```powershell
docker volume create dbdata
docker volume create wpdata
docker volume ls
```

Un conteneur, c'est jetable : tout ce qu'il écrit à l'intérieur disparaît quand on le supprime. Les volumes servent à garder les données en dehors :

- `dbdata` pour la base MySQL (articles, utilisateurs, réglages),
- `wpdata` pour les fichiers de WordPress (thèmes, plugins, images).

![Création des volumes](screenshots/capture-volume.png)

### 3. MySQL

```powershell
docker run -d --name db --network wp-net -e MYSQL_ROOT_PASSWORD=root123 -e MYSQL_DATABASE=wordpress -e MYSQL_USER=wp -e MYSQL_PASSWORD=pass123 -v dbdata:/var/lib/mysql mysql:8.4
docker logs -f db
```

Ce que fait chaque option :

- `-d` : le conteneur tourne en arrière-plan.
- `--name db` : le nom du conteneur. Ce nom sert aussi d'adresse sur le réseau.
- `--network wp-net` : on le branche sur notre réseau.
- `MYSQL_ROOT_PASSWORD` : obligatoire, c'est le mot de passe du compte root.
- `MYSQL_DATABASE`, `MYSQL_USER`, `MYSQL_PASSWORD` : au premier démarrage, MySQL crée la base `wordpress` et un utilisateur `wp` qui a les droits dessus. WordPress utilisera ce compte, pas root.
- `-v dbdata:/var/lib/mysql` : `/var/lib/mysql` est le dossier où MySQL range ses données, on le met dans le volume.

Je n'ai pas mis de `-p` : la base n'a pas besoin d'être joignable depuis mon PC, seulement depuis WordPress, par le réseau.

L'image n'était pas encore sur ma machine, donc Docker l'a téléchargée avant de lancer le conteneur. Ensuite, avec `docker logs -f db`, on suit l'initialisation de la base. Il faut attendre la ligne `ready for connections` sur le port 3306 avant de lancer WordPress.

![Lancement de MySQL et logs](screenshots/capture-mysql-run-et-logs.png)

### 4. WordPress

```powershell
docker run -d --name web --network wp-net -e WORDPRESS_DB_HOST=db:3306 -e WORDPRESS_DB_USER=wp -e WORDPRESS_DB_PASSWORD=pass123 -e WORDPRESS_DB_NAME=wordpress -v wpdata:/var/www/html -p 3000:80 wordpress:7.2-apache
```

- `--network wp-net` : même réseau que la base, sinon WordPress ne la trouve pas.
- `WORDPRESS_DB_HOST=db:3306` : l'adresse de la base, c'est le nom du conteneur MySQL et son port.
- `WORDPRESS_DB_USER`, `PASSWORD`, `NAME` : les mêmes identifiants que ceux créés côté MySQL.
- `-v wpdata:/var/www/html` : les fichiers WordPress vont dans le volume.
- `-p 3000:80` : Apache écoute sur le port 80 dans le conteneur, et je le publie sur le port 3000 de mon PC, comme demandé dans le TP. À gauche c'est mon PC, à droite le conteneur.

![Lancement de WordPress](screenshots/capture-wordpress-run.png)

```powershell
docker ps
```

Les deux conteneurs tournent. `web` a bien son port publié (`0.0.0.0:3000->80/tcp`), alors que `db` n'affiche que `3306/tcp` : son port existe dans le réseau Docker, mais il n'est pas ouvert sur mon PC.

![docker ps](screenshots/capture-docker-ps.png)

### 5. Vérifier que WordPress trouve MySQL par son nom

```powershell
docker exec -it web bash
getent hosts db
```

`docker exec -it` ouvre un terminal à l'intérieur du conteneur WordPress. `getent hosts db` demande au DNS de Docker l'adresse de `db`, et il répond `172.18.0.2`. C'est exactement ce que fait WordPress quand il se connecte à sa base : il demande l'IP de `db`, puis il ouvre une connexion TCP vers `172.18.0.2:3306`.

![Résolution DNS de db](screenshots/capture-dns-db.png)

### 6. Installation de WordPress

Sur http://localhost:3000, WordPress lance son assistant d'installation. Je n'ai pas eu à renseigner la base de données : WordPress a lu les variables `WORDPRESS_DB_*` et a généré son `wp-config.php` tout seul.

![Installation](screenshots/capture-install.png)

J'ai eu une erreur pendant l'installation, elle est détaillée plus bas dans la partie [Erreurs rencontrées](#erreurs-rencontrées). Une fois l'installation finie, j'ai pu me connecter au tableau de bord du site "TP RAPHA WORDPRESS" :

![Tableau de bord](screenshots/capture-tableau-de-bord.png)

### 7. Création d'un article

J'ai publié un article de test, "ARTICLE DE ATANGANA" :

![Article publié](screenshots/capture-article.png)

### 8. Arrêter puis supprimer les conteneurs

```powershell
docker stop web db
docker rm web db
docker ps -a
docker volume ls
```

`stop` arrête les conteneurs, `rm` les supprime pour de bon. Avec `docker ps -a`, il ne reste plus ni `web` ni `db`. Par contre, `docker volume ls` montre que `dbdata` et `wpdata` sont toujours là. C'est tout l'intérêt : le conteneur est jetable, le volume persiste.

![Suppression des conteneurs, volumes toujours là](screenshots/stop-rm-et-volume.png)

### 9. Relance : l'article est toujours là

J'ai relancé exactement les mêmes commandes `docker run` qu'aux étapes 3 et 4, avec les mêmes volumes.

Résultat : pas d'écran d'installation, le site revient directement avec mon article. Les nouveaux conteneurs ont retrouvé les données dans les volumes. MySQL a vu qu'une base existait déjà dans `dbdata`, donc il n'a rien réinitialisé. Il a même ignoré les variables `MYSQL_*`, qui ne servent qu'au tout premier démarrage.

![Relance et article toujours présent](screenshots/relance-et-article-toujours-la.png)

---

## Niveau 2 - Engineer

J'ai d'abord supprimé les conteneurs du niveau 1 avec `docker rm -f web db`, en gardant les volumes pour retrouver le site.

### Les mots de passe dans un fichier .env

Taper `pass123` en clair dans chaque commande, c'est le retrouver dans l'historique du terminal et sur les captures. Je les ai donc mis dans un fichier `.env`. Ce fichier est dans le `.gitignore` pour ne jamais être poussé sur GitHub. À la place, le repo contient un `.env.example` avec les mêmes clés et des valeurs bidon, pour que quelqu'un qui clone le projet sache quoi remplir.

`git status` le confirme : `.env.example` et `.gitignore` sont proposés au suivi, mais pas `.env`.

![.env ignoré par git](screenshots/env-gitignore.png)

### Le Dockerfile

```dockerfile
FROM wordpress:7.2-apache

RUN apt-get update \
 && apt-get install -y --no-install-recommends curl \
 && rm -rf /var/lib/apt/lists/*

COPY uploads.ini /usr/local/etc/php/conf.d/uploads.ini

HEALTHCHECK --interval=30s --timeout=5s --start-period=30s --retries=3 \
  CMD curl -fs -o /dev/null http://localhost/ || exit 1

EXPOSE 80
```

- `FROM wordpress:7.2-apache` : je pars de l'image officielle.
- `RUN ...` : j'installe `curl`, qui sert au health check. Tout est dans un seul `RUN` pour ne créer qu'une couche, et je supprime la liste des paquets à la fin pour ne pas alourdir l'image.
- `COPY uploads.ini ...` : PHP charge automatiquement les fichiers `.ini` de ce dossier. Le mien monte la taille max d'upload à 64 Mo (par défaut WordPress bloque à 2 Mo).
- `HEALTHCHECK` : toutes les 30 secondes, Docker lance `curl` sur la page d'accueil depuis l'intérieur du conteneur. Si la page renvoie une erreur (par exemple une 500 quand WordPress n'arrive plus à joindre la base), `curl -f` échoue et après 3 échecs d'affilée le conteneur passe en `unhealthy`.
- `EXPOSE 80` : documente le port utilisé. Ça n'ouvre rien, c'est le `-p` au lancement qui publie le port.

```powershell
docker build -t wp-perso:1.0 .
```

Le build passe par les 3 étapes du Dockerfile et produit l'image `wp-perso:1.0` :

![Dockerfile et build](screenshots/dockerfile-et-build.png)

### Health check, restart policy et limite mémoire

```powershell
docker run -d --name db --network wp-net --env-file .env --restart unless-stopped --health-cmd 'mysqladmin ping -h 127.0.0.1 -u root --password=$MYSQL_ROOT_PASSWORD' --health-interval 10s --health-retries 5 -v dbdata:/var/lib/mysql mysql:8.4

docker run -d --name web --network wp-net --env-file .env --restart unless-stopped --memory 512m -v wpdata:/var/www/html -p 3000:80 wp-perso:1.0
```

- `--env-file .env` : charge les variables depuis le fichier au lieu de les écrire avec `-e`.
- `--restart unless-stopped` : si le conteneur plante ou si Docker redémarre, il est relancé tout seul. Seul un `docker stop` volontaire l'arrête vraiment.
- `--health-cmd` : pour MySQL, j'utilise l'image officielle, donc je donne le health check directement au lancement. `mysqladmin ping` répond quand la base accepte les connexions. J'ai mis la commande entre guillemets **simples** : avec des guillemets doubles, PowerShell aurait remplacé `$MYSQL_ROOT_PASSWORD` par une variable PowerShell qui n'existe pas, donc par du vide. Avec des guillemets simples, c'est le shell du conteneur qui remplace la variable par la vraie valeur.
- `--memory 512m` : WordPress ne peut pas utiliser plus de 512 Mo de RAM.
- `wp-perso:1.0` : cette fois c'est mon image, plus celle de Docker Hub.

![Lancement de MySQL et de WordPress](screenshots/mysql-health-etwordpress-512m.png)

Une limite que j'ai notée : avec un seul `.env`, chaque conteneur reçoit toutes les variables (MySQL voit celles de WordPress et inversement). Le niveau 3 règle ça avec Compose.

**Vérification du health check**

```powershell
docker ps
docker inspect --format '{{json .State.Health}}' web
```

Les deux conteneurs sont `(healthy)`. Le détail du health check de `web` montre les derniers tests, tous avec `ExitCode: 0`, donc réussis :

![Conteneurs healthy](screenshots/healthy.png)

**Vérification de la limite mémoire**

```powershell
docker stats --no-stream
```

Pour `web`, la colonne `MEM USAGE / LIMIT` affiche `86.33MiB / 512MiB` : la limite est bien appliquée. Pour `db`, la limite est toute la RAM disponible (environ 4,7 Go), puisque je ne l'ai pas limité.

![docker stats](screenshots/stats-512.png)

**Vérification de la restart policy**

```powershell
docker exec web kill 1
docker inspect --format '{{.RestartCount}}' web
```

`kill 1` tue le processus principal du conteneur, ce qui simule un plantage. Le compteur de redémarrages passe à 1 : Docker a relancé le conteneur tout seul, sans que j'intervienne.

![Test du redémarrage automatique](screenshots/restart.png)

### Inspection du réseau

```powershell
docker network inspect wp-net
```

Ce qu'on y lit :

- `"Driver": "bridge"` : un pont virtuel qui relie les conteneurs entre eux.
- `"Subnet": "172.18.0.0/16"` et `"Gateway": "172.18.0.1"` : la plage d'adresses du réseau et sa passerelle.
- `"Containers"` : la liste des conteneurs branchés dessus, ici `db` et `web`, chacun avec son adresse IP.

L'adresse de `db` sur ce réseau correspond à ce que renvoyait `getent hosts db` au niveau 1. Ces IP peuvent changer à chaque fois qu'on recrée un conteneur, c'est pour ça qu'on passe toujours par le nom.

![network inspect](screenshots/network-inspect.png)

---

## Niveau 3 - Architect

J'ai supprimé les conteneurs du niveau 2 (`docker rm -f web db`), sinon ceux de Compose seraient entrés en conflit avec eux sur le port 3000.

### Le docker-compose.yml

Le fichier complet est à la racine du repo. Les points importants :

- **Trois services** : `db` (MySQL), `wordpress` (mon image) et `phpmyadmin`. Le nom de chaque service est aussi son nom sur le réseau, c'est pour ça que `WORDPRESS_DB_HOST` vaut toujours `db:3306`.
- **Les variables** : Compose lit tout seul le fichier `.env` qui est à côté du `docker-compose.yml` et remplace les `${...}`. Cette fois, je choisis précisément quelle variable va dans quel conteneur. WordPress réutilise directement `${MYSQL_USER}` et `${MYSQL_PASSWORD}`, donc plus de risque d'avoir deux mots de passe différents.
- **MySQL sans port publié** : le service `db` n'a pas de bloc `ports`. Il reste joignable par WordPress et phpMyAdmin via le réseau `wp-net`, mais pas depuis mon PC. Moins de ports ouverts, moins de surface d'attaque.
- **`depends_on` avec `condition: service_healthy`** : WordPress et phpMyAdmin attendent que le health check de MySQL soit au vert avant de démarrer. Ça évite que WordPress démarre avant que la base soit prête.
- **Le `$$` dans le health check MySQL** : dans un fichier Compose, `$` sert à lire le `.env`. Je l'ai doublé pour que le `$` arrive tel quel dans le conteneur.
- **`mem_limit: 512m`** : l'équivalent de `--memory 512m`.
- **phpMyAdmin** sur le port 8081, avec `PMA_HOST: db` pour qu'il se connecte au MySQL du réseau.
- **Volumes `external: true`** : Compose réutilise les volumes `dbdata` et `wpdata` créés au niveau 1, au lieu d'en créer de nouveaux vides. C'est pour ça que mon article est encore là au niveau 3.

### Lancement

```powershell
docker compose up -d --build
```

Compose crée le réseau, construit l'image et démarre les services. On voit que les étapes du Dockerfile sont marquées `CACHED` : l'image avait déjà été construite au niveau 2, donc Docker réutilise les couches au lieu de tout refaire.

![docker compose up](screenshots/compose-up.png)

```powershell
docker compose ps
```

Les trois services tournent, `db` et `wordpress` sont `(healthy)`. Dans la colonne PORTS, `wordpress` (3000) et `phpmyadmin` (8081) sont publiés avec `0.0.0.0:...->80/tcp`, alors que `db` n'affiche que `3306/tcp`, sans flèche : il n'est pas exposé.

![docker compose ps](screenshots/compose-ps.png)

### Vérifications

Le site tourne sur http://localhost:3000, toujours avec mon article :

![Site WordPress](screenshots/site.png)

phpMyAdmin sur http://localhost:8081, connecté avec l'utilisateur `wp` au serveur `db`. On voit la base `wordpress` à gauche. Petit détail intéressant : l'utilisateur apparaît comme `wp@172.19.0.4`. Ce n'est plus le réseau `172.18` des niveaux 1 et 2, parce que Compose a créé son propre réseau (`tp-rapha-wordpress_wp-net`) avec une autre plage d'adresses.

![phpMyAdmin](screenshots/phpmyadmin.png)

Pour prouver que MySQL n'est pas accessible depuis mon PC :

```powershell
Test-NetConnection localhost -Port 3306
```

`TcpTestSucceeded : False` : rien ne répond sur le port 3306 de ma machine. Le site, lui, marche toujours, puisqu'il parle à MySQL par le réseau interne. Je n'ai pas eu ce résultat du premier coup, c'est expliqué dans les erreurs plus bas.

![Port 3306 fermé](screenshots/port-fermer.png)

### Arrêt et relance avec Compose

```powershell
docker compose down
docker compose up -d
```

`down` supprime les trois conteneurs et le réseau. Les volumes sont en `external`, donc Compose n'y touche pas. `up -d` remet tout en route : on voit `db` passer `Healthy` avant que `wordpress` ne démarre, grâce au `depends_on`. Le site revient avec l'article.

Ce que je faisais en une dizaine de commandes au niveau 1, Compose le fait en une.

![docker compose down puis up](screenshots/down.png)

---

## Erreurs rencontrées

### 1. "One or more database tables are unavailable" pendant l'installation

**Ce qui s'est passé** : après avoir cliqué sur "Installer WordPress", j'ai eu cette page à la place de la confirmation :

![Erreur tables indisponibles](screenshots/capture-1-ere-erreur.png)

**Pourquoi** : l'installation met un bon moment à créer les 12 tables dans MySQL, et pendant ce temps la page a l'air bloquée. J'ai renvoyé le formulaire alors que la première installation tournait encore. Dans `docker logs web`, on voit bien deux requêtes `POST /wp-admin/install.php?step=2` à quelques secondes d'écart, la deuxième finissant en erreur 500. La deuxième requête est tombée sur une base à moitié construite (certaines tables créées, d'autres pas encore), d'où le message.

**Correction** : il n'y avait rien à réparer. J'ai vérifié dans MySQL que les 12 tables étaient bien là et saines (`CHECK TABLE` qui renvoie `OK`), puis je suis passé directement par `http://localhost:3000/wp-login.php`. La première installation avait fini correctement. Leçon retenue : après un envoi de formulaire, attendre la réponse au lieu de recliquer.

### 2. "The container name "/db" is already in use"

**Ce qui s'est passé** : au moment de relancer MySQL (étape 9), j'ai lancé la commande `docker run --name db ...` plusieurs fois et j'ai eu :

```
docker: Error response from daemon: Conflict. The container name "/db" is already in use by container "f376c24a42e8...".
You have to remove (or rename) that container to be able to reuse that name.
```

**Pourquoi** : la première commande avait marché (elle avait affiché l'ID du conteneur), mais je ne l'avais pas remarqué. Un nom de conteneur est unique, donc Docker refuse d'en créer un deuxième qui s'appelle aussi `db`.

**Correction** : vérifier avec `docker ps -a` avant de relancer. Ici le conteneur tournait déjà, il n'y avait rien à faire. Si on veut vraiment le recréer, il faut d'abord le supprimer avec `docker rm -f db`.

### 3. Le port 3306 répondait alors que MySQL n'était pas publié

**Ce qui s'est passé** : au niveau 3, `Test-NetConnection localhost -Port 3306` renvoyait `TcpTestSucceeded : True`, alors que mon `docker-compose.yml` ne publie pas le port de MySQL.

**Pourquoi** : ce n'était pas Docker qui répondait. J'ai un MySQL 8.3 installé directement sur Windows (le service `MySQL83`), qui démarre automatiquement et écoute sur le port 3306. Pour le vérifier :

```powershell
Get-NetTCPConnection -LocalPort 3306 -State Listen
```

Le processus qui écoute est `mysqld`, lancé par le service Windows. Si c'était Docker, on verrait `com.docker.backend` ou `wslrelay`. Et `docker compose ps` montre bien que `db` n'a que `3306/tcp`, sans port publié.

**Correction** : j'ai arrêté temporairement le service Windows, refait le test (qui est passé à `False`, voir la capture du niveau 3), puis je l'ai relancé. Au passage, c'est une bonne raison de ne pas publier le port de MySQL : avec `-p 3306:3306`, Docker serait entré en conflit avec mon MySQL Windows.

### 4. "Impossible d'ouvrir le service MySQL83"

**Ce qui s'est passé** : en voulant arrêter le MySQL Windows pour le test précédent :

```
Stop-Service : Le service «MySQL83 (MySQL83)» ne peut pas être arrêté en raison de l'erreur suivante:
Impossible d'ouvrir le service MySQL83 sur l'ordinateur '.'.
```

**Pourquoi** : j'avais lancé la commande dans le terminal de VS Code, qui n'a pas les droits administrateur. Arrêter un service Windows demande ces droits.

**Correction** : ouvrir un PowerShell en administrateur (clic droit, "Exécuter en tant qu'administrateur") et lancer `net stop MySQL83`, puis `net start MySQL83` après le test.

---

## Ce que je retiens

- Une **image** est un modèle en lecture seule, un **conteneur** est une image qui tourne. On peut en lancer plusieurs à partir de la même image.
- Un conteneur est jetable. Tout ce qui doit être gardé va dans un **volume**.
- Sur un réseau créé par soi-même, les conteneurs se trouvent **par leur nom** grâce au DNS de Docker. Pas besoin de connaître les IP, qui changent de toute façon.
- On publie un port seulement quand on doit y accéder de l'extérieur. La base de données n'a besoin que du réseau interne.
- Les mots de passe n'ont rien à faire dans les commandes ni dans le repo : un `.env` ignoré par git, et un `.env.example` pour les autres.
- Compose remplace toutes les commandes à rallonge par un seul fichier, et gère l'ordre de démarrage grâce aux health checks.
