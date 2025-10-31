# Tp_play_learn

## Description

Brève description du projet :
- Nom : Tp_play_learn
- But : [À COMPLÉTER] (ex : application éducative pour apprendre en jouant)
- Public cible : [À COMPLÉTER]
- Contexte / inspiration : [À COMPLÉTER]

## Table des matières

- Description
- Fonctionnalités
- Architecture & composants
- Outils et stack
- Installation & configuration
- Scripts utiles
- Déploiement
- Tests
- Sécurité
- Non-fonctionnel (performances, disponibilité)
- Roadmap
- Contribuer
- Licence
- Contacts

## Fonctionnalités (à compléter)

Liste préliminaire — cochez / détaillez au fur et à mesure :

- [ ] Authentification (inscription / connexion / gestion de sessions)
- [ ] Profils utilisateur (niveau, progression, préférences)
- [ ] Catalogue de jeux / exercices
- [ ] Mode solo / mode multi-joueurs
- [ ] Système de progression / points / récompenses
- [ ] Statistiques & tableau de bord (pour utilisateur et admin)
- [ ] Administration (CRUD contenu, modération)
- [ ] Notifications (email / in-app)
- [ ] Localisation (i18n)
- [ ] Accessibilité (WCAG basic)

> Pour chaque fonctionnalité, ajoutez : but, utilisateurs concernés, critère d'acceptation, priorité (P0/P1/P2), estimation (J/H ou story points).

## Architecture & composants

- Frontend : [framework / langage] — ex : React, Vue, Svelte, Flutter
  - Pages principales : Accueil, Catalogue, Jeu, Profil, Admin
- Backend / API : [framework / langage] — ex : Node.js + Express, Django, FastAPI
  - Endpoints principaux (ex) : /auth, /users, /games, /progress, /admin
- Base de données : [SGBD] — ex : PostgreSQL, MongoDB, MySQL
- Stockage fichiers : [S3 / local / autre]
- Services externes : [auth social, email provider, analytics]

## Outils & dépendances (choix initiaux)

- Langage(s) : JavaScript (possibilité TypeScript à l'avenir)
- Framework frontend : React (scaffold via Vite)
- Framework backend : Node.js + Express
- ORM / DB : Sequelize (ORM) + MySQL (mysql2 driver)
- Gestionnaire de paquets : npm
- Linter / formatter : ESLint + Prettier (à configurer)
- Tests : Jest + React Testing Library (frontend), Jest/Supertest (backend)
- CI/CD : GitHub Actions (pipeline build / test / deploy)
- Déploiement : Docker (images) → cloud provider (ex: DigitalOcean / AWS / Render)

Remarques : ces choix sont ceux demandés pour le projet (React pour le front; Express + Sequelize + MySQL pour le back). On pourra migrer vers TypeScript ou ajouter d'autres outils selon les besoins.

## Installation (dev local)

1. Cloner le dépôt
2. Installer les dépendances (ex) :
   - Frontend : `npm install`
   - Backend : `pip install -r requirements.txt` ou `npm install`
3. Configurer les variables d'environnement : `.env.example` -> `.env`
4. Lancer en mode développement :
   - Frontend : `npm run dev`
   - Backend : `npm run dev` ou `flask run` / `uvicorn`

(Précisez les commandes exactes une fois la stack choisie)

Pré-reqs : Node.js (>=16) et npm, MySQL local ou distant.

Commandes exactes pour cette initialisation (depuis la racine du repo) :

Frontend (Vite + React)

1. Aller dans le dossier frontend et installer :

```bash
cd front
npm install
```

2. Lancer en dev :

```bash
npm run dev
```

Backend (Express + Sequelize + MySQL)

1. Aller dans le dossier backend et installer :

```bash
cd back
npm install
```

2. Copier `.env.example` -> `.env` et configurer les variables (DATABASE_* et JWT_SECRET)

3. Lancer en dev (nodemon) :

```bash
npm run dev
```

Notes : une initialisation complète de la base de données (migrations) sera ajoutée quand on configurera `sequelize-cli` (fichiers de config / migrations). 

## Configuration

- Fichier d'exemple : `.env.example`
- Variables importantes :
  - DATABASE_URL
  - JWT_SECRET / SECRET_KEY
  - SMTP_* (si emails)
  - S3_* (si stockage)

## Scripts utiles (exemples)

- `npm run dev` — lancer en dev
- `npm run build` — construire pour prod
- `npm run start` — lancer la version prod
- `npm run test` — lancer la suite de tests
- `npm run lint` — lancer le linter

## Déploiement

- Stratégie : CI -> build -> tests -> déploiement automatique
- Environnements : staging, production
- Rollback : [comment gérer rollback]

## Tests

- Types de tests : unitaires, intégration, e2e
- Couverture minimale recommandée : [ex : 60%]
- Exécution locale : `npm run test` / `pytest`

## Sécurité

- Stocker les secrets hors du dépôt (Vault / env variables)
- HTTPS obligatoire en production
- Protection contre CSRF/XSS selon la stack
- Politique de mots de passe / gestion des tokens

## Exigences non-fonctionnelles

- Performance : [SLA ou objectifs]
- Disponibilité : [SLA]
- Scalabilité : plan horizontal/vertical

## Roadmap (exemple)

Sprint 0 (setup) :
- Init repo, CI basique, README, choix stack
Sprint 1 :
- Authentification, structure DB, pages de base (accueil, profil)
Sprint 2 :
- Catalogue de jeux, logique de jeu simple, sauvegarde progression
Sprint 3 :
- Tests, améliorations UX, déploiement en staging

## Contribuer

- Guide pour contribuer : `CONTRIBUTING.md` (à créer)
- Workflow Git : feature branches, PR, revues, tests verts avant merge

## Licence

- [À COMPLÉTER] ex : MIT

## Contacts

- Responsable projet : [Nom, email]
- Repo : [URL interne]

---

## Plan de développement détaillé (à copier aussi dans l'issue tracker)

1) Phase de préparation (1-2 jours)
   - Lire le PDF de spécification complet
   - Choisir stack (frontend/backend/DB/tools)
   - Initialiser repo, README, .gitignore, .env.example
   - Mettre en place CI minimal (lint + tests)

2) Phase MVP (2-4 sprints)
   - Implémenter auth + gestion utilisateurs
   - CRUD pour contenu pédagogique / jeux
   - Jeu simple avec sauvegarde progression
   - UI basique responsive
   - Tests unitaires et intégration

3) Phase amélioration (2-3 sprints)
   - Améliorer UX, ajouter récompenses, social features
   - Admin UI et monitoring
   - Internationalisation, accessibilité

4) Phase production
   - Hardening sécurité, scalabilité
   - CI/CD complet, runbooks, monitoring
   - Déploiement en production

### Critères de réussite pour MVP
- Auth + utilisateur fonctionnels
- 1 jeu/activité jouable et sauvegardable
- Tests critiques passés
- Déploiement en staging automatisé

---

## Notes / références
- Document de spécification fourni : `TP1 GENIE LOGICIEL  AUTOMNE 2025.pdf` (voir pièces jointes)
- TODO: lier chaque exigence du PDF à une issue/feature dans le backlog

(Placeholders marqués `[À COMPLÉTER]` — remplissez-les après décision de stack)
