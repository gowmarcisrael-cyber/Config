# HAVEN

Plateforme immobilière web pour le marché burkinabè, construite avec Django.

> ⚠️ **Projet d'entraînement.** HAVEN est un projet d'apprentissage réalisé avec l'aide de Claude (Anthropic). Il n'est pas destiné à un usage commercial en production en l'état.

## Présentation

HAVEN permet de publier, rechercher et visiter des biens immobiliers. L'objectif du projet est avant tout pédagogique : pratiquer le développement web full-stack, l'architecture Django et l'intégration de services tiers.

## Fonctionnalités

- Comptes utilisateurs avec connexion Google (django-allauth) et vérification par e-mail
- Annonces immobilières, likes et URLs basées sur des slugs
- Demandes de visite, signalements, contacts et notifications
- Interface staff séparée pour l'administration
- Tableau de bord quasi-SPA grâce à HTMX
- Carte interactive Leaflet avec regroupement de marqueurs (MarkerCluster)
- Géocodage inverse des localisations via Nominatim
- Recherche assistée par IA (Groq, `llama-3.3-70b-versatile`)
- Limitation de débit (rate limiting)
- Envoi d'e-mails asynchrone via Celery

## Stack technique

| Domaine | Technologies |
|---|---|
| Backend | Django, PostgreSQL, Redis, Celery |
| Frontend | HTMX, Alpine.js, Tailwind CSS, django-cotton, Lucide Icons |
| Cartographie | Leaflet, Nominatim |
| IA | Groq API |
| Stockage | Cloudflare R2 |
| E-mail | Brevo |
| Déploiement prévu | Railway |

## Structure du projet

Applications Django : `accounts`, `listings`, `visits`, `reports`, `contacts`, `notifications`, `staff`.

## Installation

```bash
git clone https://github.com/gowmarcisrael-cyber/<nom-du-depot>.git
cd <nom-du-depot>

python -m venv venv
source venv/bin/activate

pip install -r requirements.txt
cp .env.example .env   # puis renseigner les variables

python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Services requis en parallèle : PostgreSQL, Redis et un worker Celery (`celery -A config worker -l info`).

## Variables d'environnement

À renseigner dans `.env` : clés de base de données, `SECRET_KEY`, identifiants Google OAuth, clé Groq, clé Brevo, URL Redis.

## Pistes d'évolution

- Recherche de proximité avec GeoDjango / PostGIS et django-filter
- Monétisation par abonnements et annonces boostées (LigdiCash, Dexpay)
- Application mobile (Flutter)
- Déploiement sur Railway

## Licence

À définir.
