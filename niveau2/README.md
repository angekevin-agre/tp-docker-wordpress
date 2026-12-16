# TP Docker : WordPress + MySQL (niveau 2, Engineer)

Objectif : améliorer le niveau 1 avec un Dockerfile personnalisé, un health check, une restart policy, une limite de mémoire, l'inspection du réseau et des mots de passe dans un fichier `.env`.

## Fichiers

| Fichier | Rôle |
|---|---|
| `Dockerfile` | Image `wordpress-custom` basée sur `wordpress:latest`, avec `curl` et un health check |
| `.env` | Mots de passe (non versionné, listé dans `.gitignore`) |
| `.env.example` | Modèle du `.env`, sans vrais mots de passe |
| `.gitignore` | Empêche d'envoyer `.env` sur GitHub |

## Étape 1 : préparation

Suppression des conteneurs du niveau 1 (ils utilisent le port 3000) et création du dossier de travail.

```bash
docker stop -t 30 wordpress-wp mysql-wp
docker rm wordpress-wp mysql-wp
mkdir -p niveau2/screenshots
cd niveau2
pwd
```
Les volumes du niveau 1 ne sont pas touchés. Le niveau 2 utilise de nouveaux volumes (`mysql_data_n2`, `wordpress_data_n2`), car MySQL ne change pas les mots de passe d'une base déjà créée.

![stop et rm](screenshots/N2-01-stop-rm.png)
![dossier](screenshots/N2-01b-dossier.png)

## Étape 2 : mots de passe dans un fichier `.env`

```bash
cat > .env <<'EOF2'
MYSQL_ROOT_PASSWORD=...
MYSQL_DATABASE=wordpress
MYSQL_USER=wpuser
MYSQL_PASSWORD=...
WORDPRESS_DB_HOST=mysql-wp
WORDPRESS_DB_USER=wpuser
WORDPRESS_DB_PASSWORD=...
WORDPRESS_DB_NAME=wordpress
EOF2
sed 's/=.*pass2/=CHANGE_ME/' .env > .env.example
echo ".env" > .gitignore
git check-ignore -v .env
```
- Le `.env` contient les vrais mots de passe et n'est jamais envoyé sur GitHub.
- `.env.example` sert de modèle : il garde la structure avec `CHANGE_ME` à la place des mots de passe.
- `git check-ignore -v .env` prouve que Git ignore le fichier.

![env](screenshots/N2-02-env.png)

## Étape 3 : Dockerfile basé sur l'image WordPress

```dockerfile
FROM wordpress:latest

RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*

HEALTHCHECK --interval=30s --timeout=5s --start-period=40s --retries=3 \
  CMD curl -f http://localhost/wp-login.php || exit 1
```
```bash
docker build -t wordpress-custom:1.0 .
docker images wordpress-custom
```
- `curl` est installé pour pouvoir tester le site depuis l'intérieur du conteneur.
- `HEALTHCHECK` : toutes les 30 secondes, Docker interroge la page de connexion. Après 3 échecs de suite, le conteneur passe en `unhealthy`. `--start-period=40s` laisse du temps au démarrage.

![dockerfile](screenshots/N2-03-dockerfile.png)

## Étape 4 : MySQL avec le `.env` et une restart policy

```bash
docker run -d \
  --name mysql-wp \
  --network wp-network \
  --env-file .env \
  --restart unless-stopped \
  -v mysql_data_n2:/var/lib/mysql \
  mysql:8.4
sleep 45; docker logs mysql-wp --tail 3
docker ps --filter name=mysql-wp
```
- `--env-file .env` : les mots de passe ne sont plus écrits dans la commande.
- `--restart unless-stopped` : le conteneur redémarre automatiquement s'il s'arrête, sauf si je l'arrête moi-même.

![mysql](screenshots/N2-04-mysql.png)

## Étape 5 : WordPress avec l'image personnalisée et 512 Mo de mémoire

```bash
docker run -d \
  --name wordpress-wp \
  --network wp-network \
  --env-file .env \
  --restart unless-stopped \
  --memory 512m \
  -p 3000:80 \
  -v wordpress_data_n2:/var/www/html \
  wordpress-custom:1.0
sleep 60; docker ps --filter name=wordpress-wp
docker stats --no-stream wordpress-wp
```
- `--memory 512m` : le conteneur ne peut pas dépasser 512 Mo.
- Le statut passe de `(health: starting)` à `(healthy)`.
- `docker stats` affiche la limite : `42MiB / 512MiB`.

![wordpress](screenshots/N2-05-wordpress.png)

## Étape 6 : inspection du réseau

```bash
docker network inspect wp-network
docker network inspect wp-network --format '{{range .Containers}}{{.Name}}  {{.IPv4Address}}{{"\n"}}{{end}}'
```
Le réseau `wp-network` est de type `bridge`, avec le sous-réseau `172.22.0.0/16`. Il relie `mysql-wp` (172.22.0.2) et `wordpress-wp` (172.22.0.3).

![network inspect](screenshots/N2-06-network-inspect.png)

## Étape 7 : vérification des réglages et du site

```bash
docker inspect -f 'restart: {{.HostConfig.RestartPolicy.Name}}  memoire: {{.HostConfig.Memory}}  sante: {{.State.Health.Status}}' wordpress-wp
```
Résultat : `unless-stopped`, `536870912` octets (512 Mo) et `healthy`.

![inspect](screenshots/N2-07-inspect.png)
![navigateur](screenshots/N2-08-navigateur.png)

## Erreurs rencontrées et corrections

| Erreur / observation | Pourquoi | Correction |
|---|---|---|
| Une capture montrait les mots de passe du `.env` | La commande `cat > .env` affichait son contenu dans le terminal, et le repo est public. | Capture supprimée et refaite après `clear`, avec seulement `.env.example` et `git check-ignore`. |
| `.env` absent de `git status --short` | Git regroupe le dossier `niveau2` non suivi en une seule ligne (`?? ./`). | `git check-ignore -v .env` confirme que le fichier est bien ignoré. |
| Logs MySQL sans `ready for connections` | À la première exécution, MySQL initialise la base, démarre un serveur temporaire, l'arrête, puis démarre le vrai serveur. Cela prend 2 à 3 minutes. | J'ai attendu et relancé `docker logs` jusqu'à voir `ready for connections ... port: 3306`. |

## Ce que j'ai retenu

- Le Dockerfile permet de partir d'une image officielle et d'y ajouter ses propres réglages.
- Le health check donne l'état réel du site (`healthy`), pas seulement celui du processus.
- La restart policy relance un conteneur tombé en panne, et `--memory` limite ses ressources.
- Les secrets vont dans un `.env` ignoré par Git, avec un `.env.example` comme modèle.
- Piste d'amélioration : le `.env` est partagé par les deux conteneurs, donc WordPress reçoit aussi le mot de passe root de MySQL. Deux fichiers `.env` séparés seraient plus propres.
