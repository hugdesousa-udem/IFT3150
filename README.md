<div align="center">
  <img src="public/icons/HELPR.svg" alt="Helpr" height="80" />
  <h3>Plateforme de mise en relation entre clients et professionnels de services à domicile</h3>
  <p>Projet réalisé dans le cadre du cours <b>IFT3150 – Projet d'informatique</b> à l'Université de Montréal (hiver 2025).</p>
</div>

## Aperçu

Helpr permet à un client de décrire son besoin (une fuite, une prise électrique, des travaux), de trouver un professionnel qualifié près de chez lui et de réserver un rendez-vous. Un assistant basé sur l'IA analyse la demande et oriente vers le bon type de professionnel.

## Fonctionnalités

- **Recherche de professionnels** par catégorie, compétence et localisation
- **Réservation de rendez-vous** : demande, acceptation, confirmation, annulation et historique
- **Messagerie en temps réel** entre client et professionnel
- **Assistant IA** (Google Gemini) qui classe la demande, en estime l'urgence et suggère un professionnel
- **Notifications push** (Firebase Cloud Messaging)
- **Avis et évaluations** après une intervention
- **Authentification** et profils utilisateur
- **Panneau d'administration** pour gérer les professionnels
- Limitation du débit et tâches asynchrones (Upstash Redis et Workflow)

## Technologies

| Domaine | Outils |
|---|---|
| Front-end | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS, shadcn/ui |
| Back-end | Routes API Next.js, NextAuth, Drizzle ORM |
| Base de données | PostgreSQL (Neon) |
| Temps réel | Pusher, Socket.IO |
| IA | Google Gemini, via un micro-service FastAPI (`app.py`) et une route API Next.js |
| Services | Firebase (notifications), ImageKit (images), Upstash (Redis, QStash) |

## Structure

```
app/          Pages et routes API (Next.js App Router)
components/   Composants React
database/     Schéma Drizzle et script de seed
drizzle/      Migrations SQL
lib/          Logique métier et intégrations
app.py        Micro-service FastAPI d'analyse des demandes (Gemini)
data/         Catégories de services et données de test
```

## Lancer le projet

Prérequis : Node.js 20+, Python 3.11+ et une base PostgreSQL.

```bash
git clone https://github.com/hugdesousa/IFT3150.git
cd IFT3150

# Variables d'environnement
cp .env.example .env.local   # puis remplir les valeurs

# Application web
npm install
npm run db:migrate
npm run seed        # optionnel : données de démonstration
npm run dev

# Micro-service IA (dans un autre terminal)
pip install -r requirements.txt
python app.py
```

L'application est servie sur http://localhost:3000 et le micro-service IA sur http://localhost:8000.

## Auteur

Hugo de Sousa ([@hugdesousa](https://github.com/hugdesousa))
