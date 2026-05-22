# CLAUDE.md — Cartographie Supply Chain

## Contexte projet

Application SaaS multi-tenant de cartographie de supply chain. Permet à une marque de collecter les données de ses fournisseurs et sous-traitants via des questionnaires chaînés, et de visualiser la chaîne de valeur de façon interactive.

## Documentation de référence

- `PRD.md` — Product Requirements Document (fonctionnalités, règles métier, modèle de données)
- `ARCHITECTURE.md` — Choix techniques retenus (à créer)
- `.env.example` — Variables d'environnement nécessaires (à créer)

## Structure du projet

```
/
├── frontend/     # Application Next.js
├── backend/      # API Node.js
├── PRD.md
├── ARCHITECTURE.md
├── CLAUDE.md
└── .env.example
```

## Règles de développement

- Toujours respecter la séparation frontend / backend
- Ne jamais écrire de fichiers persistants sur le serveur (Vercel = serverless)
- L'export Excel est généré à la demande, pas stocké
- Isolation des données par marque (multi-tenant)
- Authentification JWT (email + mot de passe)

## Conventions

- Langue de l'interface : français
- Langue du code (variables, fonctions, commentaires) : anglais
- Pas de commentaires sauf si la logique est non évidente
