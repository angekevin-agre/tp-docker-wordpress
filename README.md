# TP Docker : WordPress + MySQL en CLI (niveau 1)

Consignes du TP : dossier consigne

Objectif : faire tourner WordPress et MySQL dans deux conteneurs Docker, uniquement avec des commandes `docker`, et vérifier que les données survivent à la suppression des conteneurs.

## Environnement

- Windows, WSL 2, distribution Ubuntu
- Docker Desktop (Docker 29.8.0, Compose v5.5.1)
- Dossier de travail : `E:\Projets_epsi_code\TP\tp-docker-wordpress`

## Étape 0 : repo et dossier

```bash
cd /mnt/e/Projets_epsi_code/TP/tp-docker-wordpress
git clone https://github.com/angekevin-agre/tp-docker-wordpress.git .
mkdir screenshots
ls -a
```

`git clone ... .` clone dans le dossier actuel, qui doit être vide.

![clone](screenshots-niveau1/01-clone.png)

## Étape 1 : réseau dédié

```bash
docker network create wp-network
docker network ls
```

Le réseau `wp-network` permet aux conteneurs de se joindre par leur nom.

![réseau](screenshots-niveau1/02-network.png)

## Étape 2 : MySQL avec volume et mot de passe

```bash
docker run -d \
  --name mysql-wp \
  --network wp-network \
  -v mysql_data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=rootpass \
  -e MYSQL_DATABASE=wordpress \
  -e MYSQL_USER=wpuser \
  -e MYSQL_PASSWORD=wppass \
  mysql:8.4
docker ps
docker logs mysql-wp --tail 5
```

- `-v mysql_data:/var/lib/mysql` : volume qui conserve la base.
- Aucun port n'est publié : MySQL n'est joignable que depuis `wp-network`.
- Les mots de passe sont ceux d'un test local. Ils seront déplacés dans un fichier `.env` au niveau 2.

![mysql](screenshots-niveau1/03-mysql.png)

## Étape 3 : WordPress sur le même réseau, port 3000

```bash
docker run -d \
  --name wordpress-wp \
  --network wp-network \
  -v wordpress_data:/var/www/html \
  -p 3000:80 \
  -e WORDPRESS_DB_HOST=mysql-wp \
  -e WORDPRESS_DB_USER=wpuser \
  -e WORDPRESS_DB_PASSWORD=wppass \
  -e WORDPRESS_DB_NAME=wordpress \
  wordpress:latest
docker ps --filter name=wordpress-wp
```

- `-p 3000:80` : le port 3000 de l'hôte mène au port 80 du conteneur.
- `WORDPRESS_DB_HOST=mysql-wp` : WordPress joint MySQL par le nom du conteneur, grâce au réseau.

![wordpress](screenshots-niveau1/04a-wordpress-run.png)

## Étape 4 : installation de WordPress

Ouverture de http://localhost:3000, choix de la langue, puis formulaire d'installation.

![langue](screenshots-niveau1/05-langue.png)
![formulaire](screenshots-niveau1/06a-installation-formulaire.png)
![réussite](screenshots-niveau1/06b-installation-reussite.png)

## Étape 5 : création d'un article

Article « Mon premier article Docker » publié depuis l'administration.

![article](screenshots-niveau1/07-article.png)
![accueil avant](screenshots-niveau1/08-accueil-avant.png)

## Étape 6 : arrêt puis suppression des conteneurs

```bash
docker stop wordpress-wp mysql-wp
docker ps -a --filter name=-wp
docker rm wordpress-wp mysql-wp
docker ps -a --filter name=-wp
docker volume ls | grep -E "DRIVER|mysql_data|wordpress_data"
```

Les conteneurs sont supprimés, mais les volumes `mysql_data` et `wordpress_data` restent.

![stop](screenshots-niveau1/09-stop.png)
![rm](screenshots-niveau1/10a-rm.png)
![volumes](screenshots-niveau1/10b-volumes.png)

## Étape 7 : relance et vérification

On relance exactement les mêmes commandes `docker run` des étapes 2 et 3, avec les mêmes volumes.

![relance](screenshots-niveau1/11-relance.png)
![article après](screenshots-niveau1/12-article-apres.png)

Résultat : l'article est toujours présent. Les volumes ont conservé la base MySQL et les fichiers de WordPress.

## Étape 8 : envoi sur GitHub

```bash
git add README.md screenshots
git commit -m "TP Docker niveau 1 : WordPress + MySQL en CLI"
git push
```

![push](screenshots-niveau1/13-push.png)

## Erreurs rencontrées et corrections

| Erreur / observation                                                                 | Pourquoi                                                                                                          | Correction                                                                                                       |
| ------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `cd: tp-docker-wordpress: No such file or directory`                                 | J'étais déjà dans le dossier `tp-docker-wordpress` et j'ai tenté d'y entrer une seconde fois.                     | Aucune, le clone avait réussi. Vérifié avec `ls -a`.                                                             |
| Les logs MySQL n'affichaient pas `ready for connections` juste après le `docker run` | MySQL initialise sa base à la première exécution, ce qui prend 30 secondes à 1 minute. J'ai lu les logs trop tôt. | J'ai attendu avec `sleep 20; docker logs mysql-wp --tail 5` jusqu'à voir `ready for connections ... port: 3306`. |
| `mysql-wp` en `Exited (137)` après `docker stop`                                     | Docker attend 10 secondes que MySQL s'éteigne, puis force l'arrêt (SIGKILL, code 137).                            | Pas bloquant : MySQL répare au redémarrage (récupération InnoDB). Pour l'éviter : `docker stop -t 30 mysql-wp`.  |
| Liste de volumes trop longue sur la capture                                          | `docker volume ls` affiche tous les volumes de la machine.                                                        | Filtre avec `grep` pour ne montrer que les volumes du TP.                                                        |

## Ce que j'ai retenu

- Un conteneur est jetable, mais pas ses données : avec un volume (`mysql_data`, `wordpress_data`), l'article WordPress survit à `docker rm`.
- Sur un réseau Docker dédié, les conteneurs se joignent par leur nom (`mysql-wp`), sans IP.
- Un port n'est accessible depuis l'hôte que s'il est publié avec `-p`.
- MySQL met plusieurs minutes à s'initialiser la première fois : il faut attendre « ready for connections » avant de lancer WordPress.
- Le code 137 à l'arrêt indique un kill forcé après 10 s ; `docker stop -t 30` laisse plus de temps.
- Un Dockerfile permet de personnaliser l'image officielle (ajout de `curl`) et d'y mettre un `HEALTHCHECK`.
- La politique de redémarrage, la limite mémoire (512 Mo) et le healthcheck rendent le service plus fiable.
- Les mots de passe vont dans un `.env` ignoré par Git, avec un `.env.example` publié à la place. J'ai failli exposer des mots de passe dans une capture, d'où l'importance de vérifier avant de pousser sur un dépôt public.
- Docker Compose décrit tout l'ensemble dans un seul fichier : `up -d` et `down` remplacent des dizaines de commandes.
- `depends_on` avec `service_healthy` garantit que WordPress démarre après MySQL.
- MySQL n'a aucun port publié sur l'hôte : seuls WordPress (3000) et phpMyAdmin (8081) sont accessibles de l'extérieur.
- Un conflit de port (8081 déjà pris par un autre projet) se règle en arrêtant le conteneur qui l'occupe.
