# bloc-3-monitoring

Stack de monitoring pour le projet bloc-3-back :
- Prometheus : collecte des metriques des services Node.js
- Grafana : dashboards de visualisation
- Loki : serveur de logs
- Promtail : collecte des logs des conteneurs Docker

## Prerequis

- Docker et Docker Compose installes
- Le repo bloc-3-back lance (il cree le reseau Docker partage)

## Lancement

```bash
# 1. Copier le fichier d'environnement
cp .env.example .env

# 2. Editer .env si besoin (mot de passe Grafana, nom du reseau)

# 3. Demarrer la stack
docker compose up -d

# Voir les logs de la stack de monitoring en temps reel
docker compose logs -f

# Redemarrer un seul service (ex: prometheus)
docker compose restart prometheus

# Arreter toute la stack (les donnees sont conservees dans les volumes)
docker compose down

# Arreter ET supprimer les donnees (volumes compris) - tout est perdu
docker compose down -v

# Mettre a jour les images
docker compose pull
docker compose up -d