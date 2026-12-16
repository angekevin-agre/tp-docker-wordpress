# TP Docker : WordPress + MySQL (niveau 3, Architect)

Objectif : décrire toute la stack dans un fichier `docker-compose.yml`, la lancer et l'arrêter avec `docker compose up` / `down`, ajouter phpMyAdmin sur le port 8081, et ne publier aucun port de MySQL sur l'hôte.

## Fichiers

| Fichier | Rôle |
|---|---|
| `docker-compose.yml` | Décrit les trois services, les volumes et les dépendances |
| `Dockerfile` | Image `wordpress-custom` du niveau 2 (WordPress + `curl` + health check) |
| `.env` | Mots de passe (non versionné, listé dans `.gitignore`) |
| `.env.example` | Modèle du `.env`, sans vrais mots de passe |

## Étape 1 : préparation

Suppression des conteneurs du niveau 2 (ils utilisent le port 3000), puis création du dossier `niveau3` avec les fichiers du niveau 2 qu'on réutilise.

```bash
docker stop -t 30 wordpress-wp mysql-wp
docker rm wordpress-wp mysql-wp
mkdir -p niveau3/screenshots
cp niveau2/Dockerfile niveau2/.env niveau2/.env.example niveau2/.gitignore niveau3/
cd niveau3
clear
ls -a
```

![dossier niveau3](screenshots/N3-01-dossier.png)

## Étape 2 : le fichier `docker-compose.yml`

```yaml
services:
  db:
    image: mysql:8.4
    container_name: mysql-wp
    env_file: .env
    restart: unless-stopped
    volumes:
      - db_data:/var/lib/mysql
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h 127.0.0.1 -u root -p$$MYSQL_ROOT_PASSWORD --silent"]
      interval: 10s
      timeout: 5s
      retries: 40
      start_period: 30s

  wordpress:
    build: .
    image: wordpress-custom:1.0
    container_name: wordpress-wp
    env_file: .env
    restart: unless-stopped
    mem_limit: 512m
    ports:
      - "3000:80"
    volumes:
      - wordpress_data:/var/www/html
    depends_on:
      db:
        condition: service_healthy

  phpmyadmin:
    image: phpmyadmin:latest
    container_name: phpmyadmin-wp
    restart: unless-stopped
    environment:
      PMA_HOST: mysql-wp
    ports:
      - "8081:80"
    depends_on:
      db:
        condition: service_healthy

volumes:
  db_data:
  wordpress_data:
```
- `db` : aucune ligne `ports`, donc MySQL n'est joignable que par les autres services du réseau Compose. Son `healthcheck` teste le serveur par TCP (`127.0.0.1`), ce qui évite de le déclarer prêt pendant son serveur temporaire d'initialisation.
- `wordpress` : construit l'image du Dockerfile (`build: .`), limitée à 512 Mo, sur le port 3000. `depends_on` avec `service_healthy` le démarre après MySQL.
- `phpmyadmin` : interface d'administration de la base, sur le port 8081.
- Compose crée lui-même le réseau commun et les volumes `db_data` et `wordpress_data`.

```bash
docker compose config --quiet && echo "Fichier valide"
```

![compose](screenshots/N3-02-compose.png)

## Étape 3 : lancement de la stack

```bash
docker compose up -d
docker compose ps
```
`up -d` attend que MySQL soit en bonne santé avant de lancer WordPress et phpMyAdmin.

![up](screenshots/N3-03-up.png)

## Étape 4 : vérifications

```bash
docker port mysql-wp
```
La commande n'affiche rien : aucun port de MySQL n'est publié sur l'hôte.

![ports](screenshots/N3-04-ports.png)

WordPress répond sur http://localhost:3000.

![wordpress](screenshots/N3-05-wordpress.png)

phpMyAdmin répond sur http://localhost:8081. Connexion avec `root` et le mot de passe du `.env`. La base `wordpress` apparaît dans la colonne de gauche.

![phpmyadmin](screenshots/N3-06-phpmyadmin.png)

## Étape 5 : arrêt et relance

```bash
docker compose down
docker compose ps
docker compose up -d
docker compose ps
```
`down` supprime les conteneurs et le réseau, mais conserve les volumes (pas d'option `-v`). Les données de la base sont donc retrouvées au redémarrage.

![down](screenshots/N3-07-down.png)
![up après](screenshots/N3-08-up-apres.png)

## Erreurs rencontrées et corrections

| Erreur / observation | Pourquoi | Correction |
|---|---|---|
| `http://localhost:8081` affichait un autre site que phpMyAdmin, et `phpmyadmin-wp` n'avait pas de port publié dans `docker compose ps` | Le port 8081 était déjà utilisé par un autre conteneur de ma machine (un autre projet). | `docker ps --format ... \| grep 8081` a montré le conteneur qui occupait le port. Je l'ai arrêté temporairement avec `docker stop`, puis `docker compose up -d` a recréé phpMyAdmin avec `0.0.0.0:8081->80/tcp`. |
| Risque d'échec de `docker compose up` à la première initialisation | MySQL met environ 4 minutes à s'initialiser la première fois. Avec `retries: 20`, le health check abandonnait trop tôt. | Passage à `retries: 40` avant le lancement, avec `sed -i`. |
| `docker compose up -d` bloqué plusieurs minutes | WordPress et phpMyAdmin attendent que MySQL soit `healthy` (`depends_on` avec `condition: service_healthy`). | Comportement normal, j'ai attendu la fin de la commande. |

## Ce que j'ai retenu

- Un seul fichier `docker-compose.yml` remplace toutes les commandes `docker run` et la création du réseau.
- `depends_on` avec un `healthcheck` garantit l'ordre de démarrage, sans `sleep`.
- Sans ligne `ports`, un service reste privé : MySQL n'est pas joignable depuis l'hôte.
- `docker compose down` supprime les conteneurs mais garde les volumes ; `down -v` les supprimerait aussi.
- Un port de l'hôte ne peut servir qu'à un seul conteneur : il faut vérifier qu'il est libre.
