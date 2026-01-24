# 🫁 Respira Backend – API REST Django

Backend **Django REST Framework** pour une application de **santé respiratoire connectée**.  
Il permet la **surveillance en temps réel** de la qualité de l’air, des données météo et des capteurs de bracelets connectés *(SpO₂, fréquence cardiaque)*.

---

## 🚀 Fonctionnalités principales

- 🔐 Authentification sécurisée **JWT**
- 👤 Gestion des utilisateurs et profils
- 📱 Gestion des bracelets connectés
- 📊 Collecte et analyse des données capteurs (SpO₂, fréquence cardiaque)
- ⚠️ Calcul automatique d’un **score de risque respiratoire**
- 🌍 Intégration des APIs **IQAir** (qualité de l’air) et **OpenWeatherMap**
- 🧠 API REST documentée (Swagger & Redoc)
- 🐳 Conteneurisation complète avec **Docker**
- ⚙️ Prêt pour une intégration **Flutter**

---

## 🛠️ Stack technique

| Technologie | Description |
|------------|-------------|
| **Django 4.2** | Framework backend |
| **Django REST Framework** | API REST |
| **PostgreSQL** | Base de données |
| **Simple JWT** | Authentification |
| **Docker / Docker Compose** | Environnement isolé |
| **IQAir API** | Qualité de l’air |
| **OpenWeatherMap API** | Données météo |

---

## 📦 Installation rapide (Docker)

### Prérequis
- Docker & Docker Compose
- Git (optionnel)

### Cloner le projet
```bash
git clone <votre-repo>
cd respira-backend-complet
