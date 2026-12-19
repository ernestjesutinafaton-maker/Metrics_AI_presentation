# Metrics AI

**Metrics AI** est un coach IA pour créateurs de contenu "faceless" sur YouTube et TikTok : il trouve une niche de contenu rentable, construit un calendrier de création jour par jour, génère des scripts prêts à l'emploi, et peut assembler une vidéo complète automatiquement (voix off, visuels, sous-titres).

🔗 **Site en ligne** : https://metrics-services.vercel.app

![Page d'accueil de Metrics AI](./screenshots/accueil.png)

> Ce dépôt présente le projet publiquement. Le code source est privé — voir [Metrics_AI_source](https://github.com/ernestjesutinafaton-maker/Metrics_AI_source) (accès sur demande).

---

## Le problème

Un créateur débutant qui veut se lancer en "faceless" (sans montrer son visage) se heurte à trois blocages :
- Il ne sait pas quelle niche a vraiment du potentiel, par manque de données fiables.
- Il ne sait pas par où commencer concrètement une fois la niche choisie.
- Il n'a ni le temps ni les compétences pour produire une vidéo de A à Z.

## Ce que fait l'app

### 🔍 Découverte de niches
Deux façons de trouver une niche :
- **Proposition automatique** : l'app scanne les tendances YouTube sur plusieurs pays et propose les meilleures opportunités, filtrées pour un débutant (accessibilité, concurrence, croissance).
- **Recherche ciblée** (Créateur/Pro) : l'utilisateur choisit lui-même un pays et une catégorie pour trouver les tendances actuelles d'une zone précise, avec en bonus les actualités du moment pour du contenu à chaud.

Chaque niche est notée sur plusieurs critères (croissance, saturation, accessibilité, engagement) et accompagnée d'un calendrier et de scripts.

**Trois façons de commencer** : *mode découverte* (l'app propose les meilleures niches du moment), *mode validation* (tu as une idée de niche : elle est évaluée honnêtement, croissance, concurrence, accessibilité) ou *création rapide* (juste une vidéo, avec un script et un plan de tournage prêts).

### 📅 Accompagnement jour par jour
Une fois la niche choisie, un calendrier complet guide le créateur : quoi apprendre, quoi filmer, quand publier — avec les outils gratuits exacts à utiliser.

![Un jour du calendrier : apprendre, produire, publier](./screenshots/calendrier-jour.png)

### 🎬 Vidéo Express
Script généré par IA + plan de tournage + voix off (plusieurs voix disponibles) + visuels libres de droits assemblés automatiquement en vidéo téléchargeable.

### 👥 Communauté
Fils d'entraide par niche (persistants même si la niche sort des tendances), messagerie privée et de groupe entre créateurs, modération automatique par IA.

### 🛠️ Panneau admin
Protégé par une authentification à deux facteurs et une limite de requêtes stricte. Dashboard, activité, gestion des utilisateurs, modération, et un créateur de règles de modération assisté par IA (décrire un cas d'usage en langage naturel, l'IA génère la règle).

---

## Paliers

| | Gratuit | Créateur | Pro |
|---|---|---|---|
| Niches explorées | 3/mois | Illimité | Illimité |
| Score de niche max. | ≤ 60 | ≤ 85 | Aucune limite |
| Vidéos assemblées | — | 10/mois | Illimité |
| Recherche ciblée | — | 10/semaine | 50/semaine |
| Filigrane personnalisable | — | — | ✓ |

---

## Stack technique

- **Backend** : Python / FastAPI, SQLite, ffmpeg (assemblage vidéo)
- **Frontend** : Next.js (App Router), TypeScript, Tailwind CSS v4
- **IA** : Claude (modération, génération de scripts/règles, évaluation d'accessibilité)
- **Données externes** : YouTube Data API, GNews/Mediastack/NewsAPI (actualités), Pexels/Pixabay (visuels libres de droits)
- **Hébergement** : Vercel (frontend) + Railway (backend)
- **Paiement** : PayPal Subscriptions (abonnement mensuel ou annuel, annulable à tout moment ; les prix sont affichés sur la page Tarifs du site)

---

## Contact

Projet développé par [@ernestjesutinafaton-maker](https://github.com/ernestjesutinafaton-maker).
