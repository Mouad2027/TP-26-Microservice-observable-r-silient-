# TP 26 - Architecture Microservices avec Docker

## 📋 Description

Ce TP présente une architecture microservices composée de deux services Spring Boot communiquant entre eux, orchestrés avec Docker Compose.

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      Docker Network                              │
│                    (bookstore-network)                           │
│                                                                  │
│  ┌──────────────┐    ┌──────────────────────────────────────┐   │
│  │              │    │         Book Service (x3)             │   │
│  │    MySQL     │◄───┤  - book-service-1 (port 8081)        │   │
│  │   (3306)     │    │  - book-service-2 (port 8083)        │   │
│  │              │    │  - book-service-3 (port 8084)        │   │
│  └──────────────┘    └──────────────┬───────────────────────┘   │
│                                     │                            │
│                                     ▼                            │
│                      ┌──────────────────────────┐               │
│                      │    Pricing Service       │               │
│                      │       (port 8082)        │               │
│                      └──────────────────────────┘               │
└─────────────────────────────────────────────────────────────────┘
```

## 🛠️ Technologies utilisées

- **Java 21** - Langage de programmation
- **Spring Boot** - Framework backend
- **Maven** - Gestionnaire de dépendances
- **MySQL 8.4** - Base de données relationnelle
- **Docker** - Conteneurisation
- **Docker Compose** - Orchestration des conteneurs

## 📁 Structure du projet

```
TP_26/
├── docker-compose.yml      # Orchestration des services
├── book-service/           # Service de gestion des livres
│   └── Dockerfile
├── pricing-service/        # Service de tarification
│   └── Dockerfile
└── README.md
```

## 🚀 Services

### 1. MySQL Database
- **Image** : mysql:8.4
- **Port** : 3306
- **Base de données** : bookdb
- **Utilisateur** : bookuser / bookpass

### 2. Book Service (3 instances)
- **Port instance 1** : 8081
- **Port instance 2** : 8083
- **Port instance 3** : 8084
- **Dépendances** : MySQL, Pricing Service

### 3. Pricing Service
- **Port** : 8082
- **Rôle** : Gestion des prix des livres

## 📦 Prérequis

- Docker Desktop installé
- Docker Compose v2+

## ⚡ Démarrage rapide

### 1. Cloner le projet
```bash
git clone <url-du-repo>
cd TP_26
```

### 2. Lancer tous les services
```bash
docker-compose up --build
```

### 3. Lancer en arrière-plan
```bash
docker-compose up -d --build
```

## 🔍 Vérification des services

### Vérifier l'état des conteneurs
```bash
docker-compose ps
```

### Vérifier les logs
```bash
# Tous les services
docker-compose logs -f

# Un service spécifique
docker-compose logs -f book-service-1
docker-compose logs -f pricing-service
```

### Health checks
- Book Service 1 : http://localhost:8081/actuator/health
- Book Service 2 : http://localhost:8083/actuator/health
- Book Service 3 : http://localhost:8084/actuator/health
- Pricing Service : http://localhost:8082/actuator/health

## 🛑 Arrêt des services

### Arrêter les services
```bash
docker-compose down
```

### Arrêter et supprimer les volumes
```bash
docker-compose down -v
```

## 🔧 Commandes utiles

| Commande | Description |
|----------|-------------|
| `docker-compose up --build` | Construire et démarrer |
| `docker-compose down` | Arrêter les services |
| `docker-compose ps` | Lister les conteneurs |
| `docker-compose logs -f` | Voir les logs en temps réel |
| `docker-compose restart <service>` | Redémarrer un service |

## 📊 Réseau et volumes

- **Réseau** : `bookstore-network` (bridge)
- **Volume** : `mysql_data` (persistance des données MySQL)

## 👤 Auteur

**Goaichi Mouad**

🔗 GitHub: [https://github.com/Mouad2027](https://github.com/Mouad2027)

---
*TP réalisé dans le cadre d'un cours sur les architectures microservices et Docker*
