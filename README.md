# Cartographie Supply Chain

Application SaaS multi-tenant de cartographie de supply chain : collecte de données fournisseurs/sous-traitants via questionnaires chaînés, visualisation graphe réseau + carte géographique.

## Contexte à lire en priorité

- `PRD.md` — fonctionnalités, règles métier, modèle de données, questionnaire standard
- `ARCHITECTURE.md` — stack technique retenue (à créer)
- `.env.example` — variables d'environnement requises (à créer)

## Structure

```
/frontend    Next.js — interface marque, fournisseur, sous-traitant
/backend     Node.js — API REST, logique métier, base de données
```

## Points clés à retenir

- **3 rôles** : Marque (admin + carto) / Fournisseur rang 1 / Sous-traitant rang 2+
- **Déduplication** : même email invité N fois → 1 compte, 1 questionnaire, N relations
- **Cartographie** : réservée à la marque — graphe réseau + carte géographique interactive
- **Sites de production** : chaque acteur peut déclarer plusieurs sites, chaque site a sa propre adresse (autocomplete) + savoir-faire + activité
- **Export Excel** : généré à la demande, pas stocké serveur (Vercel serverless)
- **Multi-tenant** : données isolées par marque

## État du projet

- [ ] PRD validé
- [ ] Architecture définie
- [ ] Project configuré
- [ ] Développement démarré
