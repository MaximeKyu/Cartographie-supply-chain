# ARCHITECTURE.md — Cartographie Supply Chain

## Stack technique retenue

```
┌─────────────────────────────────────────────────────────────────┐
│                         FRONTEND (Vercel)                       │
│  Next.js 14 (App Router) + TypeScript                           │
│  shadcn/ui + Tailwind CSS v4                                    │
│  React Flow (graphe supply chain)                               │
│  Google Maps JS API (carte géographique)                        │
└────────────────────────┬────────────────────────────────────────┘
                         │ HTTP / REST
┌────────────────────────▼────────────────────────────────────────┐
│                         BACKEND (Vercel)                        │
│  Hono sur Vercel Functions + TypeScript                         │
│  JWT custom (jose) — claims : { brand_id, user_id, role }      │
│  ExcelJS (export) · Resend (emails) · Vercel Blob (PDF)         │
└────────────────────────┬────────────────────────────────────────┘
                         │ HTTP (Neon serverless driver)
┌────────────────────────▼────────────────────────────────────────┐
│                        BASE DE DONNÉES                          │
│  Neon PostgreSQL (serverless, connection pooling HTTP)          │
│  Drizzle ORM (schema TypeScript, migrations, requêtes typées)  │
│  Multi-tenant : colonne brand_id sur chaque table               │
└─────────────────────────────────────────────────────────────────┘
```

---

## Structure du dépôt (monorepo)

```
/
├── apps/
│   ├── frontend/          Next.js 14 — UI marque, fournisseur, sous-traitant
│   └── backend/           Hono — API REST, logique métier
├── packages/
│   ├── db/                Drizzle schema + migrations (partagé)
│   └── types/             Types TypeScript partagés (DTOs, entités)
├── PRD.md
├── ARCHITECTURE.md
├── CLAUDE.md
├── README.md
└── .env.example
```

---

## Détail des choix

### Frontend — Next.js 14 (App Router)
- Pages publiques : `/invite/[token]` (inscription fournisseur/ST)
- Espace marque : `/dashboard/*` (cartographie, questionnaire, invitations)
- Espace fournisseur/ST : `/supplier/*` (questionnaire, déclaration sous-traitants)
- Server Components pour les pages de lecture, Client Components pour les interactions (graphe, carte, formulaires)

### Backend — Hono sur Vercel Functions
- API REST versionnée : `/api/v1/*`
- Middleware JWT sur toutes les routes authentifiées
- Middleware multi-tenant : injection automatique du `brand_id` depuis le JWT dans chaque requête
- Routes principales :
  - `POST /auth/register` · `POST /auth/login`
  - `GET/POST /questionnaire`
  - `GET/POST /actors` · `GET /actors/:id/relations`
  - `POST /invitations`
  - `GET /graph` (données pour React Flow)
  - `GET /map` (données pour Google Maps)
  - `GET /export/excel`

### Base de données — Neon PostgreSQL + Drizzle ORM

**Schéma conceptuel :**

```sql
brands            id, name, email, created_at
brand_users       id, brand_id, email, password_hash, role, created_at
questionnaires    id, brand_id, schema JSONB, created_at, updated_at
actors            id, email, password_hash, company_name, siret, created_at
actor_responses   id, actor_id, brand_id, data JSONB, submitted_at
production_sites  id, actor_id, brand_id, name, address, city, country,
                  lat, lng, headcount, activity, skills, created_at
certifications    id, actor_id, brand_id, type, expiry_date, file_url
relations         id, brand_id, from_actor_id, to_actor_id, rank,
                  invited_by_actor_id, invited_by_brand, created_at
invitations       id, brand_id, email, token, rank, invited_by_actor_id,
                  status, expires_at, created_at
```

**Points clés du modèle :**
- `actor_responses.data` : JSONB — stocke les réponses au questionnaire dynamique
- `questionnaires.schema` : JSONB — stocke la définition des champs du formulaire
- `relations` : table d'adjacence pour le graphe — supporte rangs illimités et liens multiples
- Toutes les tables métier portent `brand_id` pour l'isolation multi-tenant
- Requêtes récursives PostgreSQL (`WITH RECURSIVE`) pour traverser la chaîne de valeur

### Authentification — JWT custom (jose)
- Access token : durée 1h, payload `{ user_id, brand_id, role, type: 'brand'|'actor' }`
- Refresh token : durée 7 jours, stocké en base
- Mots de passe : hashés avec `bcrypt` (cost factor 12)
- Middleware Hono : vérifie le JWT, injecte le contexte dans chaque handler

### Visualisation graphe — React Flow
- Nœuds : un par acteur, colorés par rang et type (Fournisseur / Sous-traitant)
- Edges : une par relation, orientés (amont → aval)
- Nœud fusionné : acteur déclaré par N fournisseurs → 1 nœud, N edges entrantes
- Interaction : `onNodeClick` → filtre le graphe pour afficher les dépendances amont/aval
- Filtrage par rang : masquage des nœuds hors rang sélectionné

### Carte géographique — Google Maps JS API
- Markers positionnés sur les coordonnées GPS des sites de production
- Infobulle au survol : raison sociale, ville, activité, rang
- Clic sur marker : ouvre le panneau de dépendances (graphe latéral)
- Autocomplete d'adresse lors du remplissage du questionnaire (`Places API`)
- Géocodage automatique : adresse → lat/lng stockés en base

### Stockage fichiers — Vercel Blob
- Upload des certificats PDF lors du remplissage du questionnaire
- URLs signées avec expiration pour l'accès sécurisé
- Nommage : `{brand_id}/{actor_id}/{certification_type}_{timestamp}.pdf`

### Emails — Resend + React Email
- Templates en JSX (React Email)
- Email d'invitation fournisseur rang 1 : envoyé par la marque
- Email d'invitation sous-traitant : envoyé au nom du fournisseur déclarant
- Contenu : lien d'inscription avec token, contexte "déclaré par [X] pour [Y]"

### Export Excel — ExcelJS
- Généré à la demande via `GET /export/excel`
- Colonnes : date de soumission, rang, raison sociale, SIRET, déclaré par, + tous les champs du questionnaire
- Une ligne par réponse, triées par rang puis par date
- Téléchargement direct (stream HTTP), pas de stockage serveur

---

## Variables d'environnement requises

Voir `.env.example` pour la liste complète.

| Variable | Usage |
|----------|-------|
| `DATABASE_URL` | URL de connexion Neon PostgreSQL |
| `JWT_SECRET` | Clé de signature des tokens |
| `RESEND_API_KEY` | Envoi des emails d'invitation |
| `BLOB_READ_WRITE_TOKEN` | Accès Vercel Blob |
| `NEXT_PUBLIC_GOOGLE_MAPS_API_KEY` | Google Maps JS + Places API (frontend) |
| `GOOGLE_MAPS_API_KEY` | Google Maps Geocoding API (backend) |

---

## Points d'évolution prévus (V1/V2)

- **Tableau de suivi** : ajouter colonnes `status`, `last_reminder_at` sur `invitations`
- **Relances automatiques** : Vercel Cron Jobs (1 job quotidien)
- **Rôles marque** : ajouter enum `role` sur `brand_users` (admin / viewer)
- **Questionnaires par rang** : ajouter colonne `rank` sur `questionnaires`, relation 1-N avec `brands`
- **Versioning réponses** : table `actor_response_history` avec snapshot JSONB à chaque modification
