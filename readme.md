# WordPress Docker

## Stack technique
- Nginx
- WordPress php8.2-fpm
- MariaDB

## Lancer le projet

### Prérequis
- Docker
- Docker Compose

### Installation
1. Cloner le repo
2. Copier le fichier d'environnement :
cp .env.example .env
3. Lancer les conteneurs :
docker compose up -d
4. Ouvrir http://localhost:8080

## Architecture
- `docker-compose.yml` : orchestration des services
- `nginx/default.conf` : configuration du reverse proxy
- `.env` : variables d'environnement (non versionné)

## Volumes
- `wp_data` : fichiers WordPress, partagé entre nginx et php-fpm
- `db_data` : données MariaDB


