# TP Monitoring & Observabilité

## Description
Stack de monitoring complète avec Docker Compose.

## Services

| Service | Rôle | Port |
|---------|------|------|
| Nginx | Serveur web surveillé | 8080 |
| MariaDB | Base de données | - |
| cAdvisor | Collecte les métriques des conteneurs | 8081 |
| Prometheus | Stocke les métriques | 9090 |
| Grafana | Visualise les métriques | 3000 |

## Schéma global

Nginx + MariaDB
↓
cAdvisor (collecte)
↓
Prometheus (stocke)
↓
Grafana (affiche)


