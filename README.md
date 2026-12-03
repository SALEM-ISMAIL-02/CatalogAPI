# TP1 - DevOps : Docker et Docker Compose

## Objectif

Conteneuriser une API Web ASP.NET Core 8
connectée à une base de données SQL Server 2022,
assurer la persistance des données et automatiser
le déploiement avec Docker Compose.

## Technologies utilisées

- ASP.NET Core 8
- Entity Framework Core
- SQL Server 2022
- Docker Engine
- Docker Compose
- Ubuntu WSL
- Swagger

## Démarrage du projet

1. Copier .env.example vers .env.
2. Personnaliser le mot de passe.
3. Exécuter : docker compose up -d --build
4. Accéder à http://localhost:5000/swagger
5. Vérifier http://localhost:5000/health

## 1. Mesure et Observation (Measurement)

### Résultats de docker stats

| Métrique | API | SQL Server |
|---|---|---|
| CPU | 1,02 % | 2,07 % |
| Mémoire | 57,46 MiB | 964,6 MiB |
| Mémoire (%) | 0,73 % | 12,32 % |
| Réseau RX/TX | 18,4 / 22,9 kB | 9,39 / 11,4 kB |
| Block I/O | 14,5 MB / 0 B | 1,45 GB / 118 MB |
| PIDs | 30 | 227 |

### Comparaison des deux conteneurs

SQL Server consomme environ 16,8 fois plus
de mémoire que l'API.

Cette différence s'explique notamment par
la gestion des données, du cache, des transactions
et des opérations de lecture et d'écriture.

SQL Server utilise également davantage de CPU
et de processus ou threads.

Ces résultats représentent une mesure ponctuelle
et peuvent varier selon la charge de travail.

### Importance de la mesure en DevOps

La mesure permet de surveiller les performances,
détecter les anomalies, identifier les goulots
d'étranglement et optimiser les ressources.

Elle facilite la prise de décision basée sur
des données réelles et l'amélioration continue.

### Trois métriques DevOps

- Fréquence de déploiement.
- Temps moyen de restauration après une panne.
- Taux d'échec des changements.

### Ping de port et healthcheck applicatif

Un simple test de port vérifie uniquement
qu'un service accepte des connexions réseau.

Un healthcheck applicatif vérifie que le service
est réellement capable de fonctionner.

Dans notre projet, le healthcheck SQL Server
exécute la requête SELECT 1.

Docker Compose attend que la base soit healthy
avant de démarrer l'API grâce à depends_on
et condition: service_healthy.

L'endpoint /health retourne HTTP 200 OK.
Un healthcheck complet de disponibilité peut
également vérifier les dépendances critiques.

## 2. Automatisation et Lean

Le multi-stage build sépare les étapes
de compilation, de publication et d'exécution.

Le SDK .NET est utilisé uniquement pendant
les étapes de build et de publication.

L'image finale contient le runtime ASP.NET Core
et les fichiers nécessaires à l'application.

Cette approche permet :

- D'éviter l'installation locale du SDK pour
  construire l'image avec Docker.
- De réduire la taille de l'image finale.
- De réduire les transferts réseau.
- D'optimiser les ressources disque.
- De standardiser les builds en CI/CD.

Elle respecte le principe Lean de CALMS
en réduisant le gaspillage des ressources.

## 3. Sécurité

La directive USER app permet d'exécuter
l'application avec un utilisateur non-root.

En cas d'exploitation d'une vulnérabilité,
l'attaquant dispose de privilèges limités.

Cela réduit les risques de modification
des fichiers protégés et d'exécution
d'opérations privilégiées.

Cette mesure applique le principe
du moindre privilège.

Les secrets sont stockés dans le fichier .env,
exclu du versionnement Git.

Le fichier .env.example contient uniquement
des valeurs d'exemple.

## 4. Analyse des images Docker

| Image | Taille disque |
|---|---|
| dotnet/sdk:8.0 | 1,24 GB |
| dotnet/aspnet:8.0 | 322 MB |
| productcatalog-api:1.0 | 348 MB |
| product-catalog-api:latest | 348 MB |

La taille de l'image finale est de 348 MB,
contre 1240 MB pour l'image SDK.

Reduction = ((1240 - 348) / 1240) * 100

Reduction = 71,94 %

L'économie est d'environ 892 MB.

Cette réduction est obtenue grâce au
multi-stage build, qui exclut les outils
de compilation et les dépendances du SDK
de l'image finale.

## 5. Réseau et persistance des données

Les expériences réalisées ont démontré que :

- Deux conteneurs API connectés au même serveur
  SQL partagent les mêmes produits.
- Deux serveurs SQL distincts possèdent
  des données indépendantes.
- La suppression d'un conteneur SQL sans
  volume persistant entraîne la perte
  des données stockées dans sa couche d'écriture.
- Un volume Docker permet de conserver
  les données après suppression et
  recréation des conteneurs.

Le réseau bridge catalog-net permet
la communication entre les services.

## 6. Validation Docker Compose

- Conteneur catalog-api : Running.
- Conteneur catalog-db : Healthy.
- Endpoint /health : HTTP 200 OK.
- Volume persistant : configuré.
- Réseau Docker : configuré.

## Conclusion

Ce TP a permis de mettre en pratique
la conteneurisation, l'automatisation,
la persistance des données, la sécurité
et la mesure des ressources.

Docker Compose facilite le déploiement
reproductible de l'ensemble de l'application
tout en appliquant les principes de CALMS.
