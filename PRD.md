# PRD — Cartographie Supply Chain

## 1. Vision produit

Application SaaS multi-tenant permettant à une marque de cartographier l'ensemble de sa supply chain (fournisseurs et sous-traitants) en collectant les données via des questionnaires chaînés, avec une visualisation interactive de la chaîne de valeur.

---

## 2. Utilisateurs

| Rôle | Description |
|------|-------------|
| **Marque** | Crée son espace, configure le questionnaire, invite ses fournisseurs rang 1, visualise la cartographie complète |
| **Fournisseur (rang 1)** | Invité par la marque, remplit le questionnaire, déclare ses sous-traitants |
| **Sous-traitant (rang 2+)** | Invité par un fournisseur ou un sous-traitant, remplit le questionnaire, peut déclarer ses propres sous-traitants |

**Règles d'accès :**
- La marque voit toutes les données de sa chaîne
- Les fournisseurs et sous-traitants ne voient que leur propre espace
- La cartographie est réservée à l'espace marque

---

## 3. Fonctionnalités

### MVP

#### Espace Marque
- Création de compte marque (email + mot de passe)
- Configuration du questionnaire : ajout/suppression de champs (types : texte, nombre, liste déroulante, date, fichier), ordre, obligatoire/optionnel
- Un seul questionnaire par marque, identique pour tous les rangs
- Invitation des fournisseurs rang 1 (email → lien d'inscription)
- Vue cartographie :
  - Vue globale de toute la chaîne
  - Distinction visuelle Fournisseur (rang 1) / Sous-traitant (rang 2+)
  - Graphe réseau interactif : navigation amont/aval en cliquant sur un nœud
  - Carte géographique interactive : infobulle au survol (infos principales), clic → affiche les dépendances amont/aval
  - Filtrage par rang
  - Nœud fusionné pour un sous-traitant déclaré par plusieurs fournisseurs, avec visibilité des liens multiples
- Export Excel de toutes les réponses (horodatées)

#### Espace Fournisseur / Sous-traitant
- Inscription via lien d'invitation (email + mot de passe)
- Si même email invité plusieurs fois → 1 seul compte, fusion automatique
- Remplissage du questionnaire (une seule fiche, partagée entre toutes ses relations)
- Déclaration de ses sous-traitants (génère un lien d'invitation pour chacun)
- Contexte affiché : "Vous avez été déclaré par [Fournisseur X] pour [Marque Y]" (sans révéler d'autres déclarants)

#### Logique chaîne
- Rangs illimités (rang 1, 2, 3...)
- Un sous-traitant peut être déclaré par plusieurs fournisseurs → 1 compte, 1 questionnaire, N relations
- Traçabilité complète : chaque réponse conserve sa provenance

---

### V1
- Carte géographique (vue complémentaire au graphe réseau)
- Tableau de suivi pour la marque (statuts : invité / en cours / complété)
- Relances automatiques par email (J+X si questionnaire non complété)
- Plusieurs utilisateurs par marque avec rôles différents (admin / lecteur)

### V2
- Questionnaires différents par rang
- Historique des modifications (versioning des réponses)
- Dashboard analytique (stats certifications, couverture géographique, taux de complétion)

### Hors périmètre
- Application mobile
- Intégrations ERP / PLM
- Marketplace fournisseurs

---

## 4. Questionnaire standard (base de départ)

> Proposé par défaut, personnalisable par la marque via le builder de formulaire.

### Informations générales
| Champ | Type | Obligatoire |
|-------|------|-------------|
| Raison sociale | Texte | Oui |
| SIRET / Numéro d'enregistrement | Texte | Oui |
| Adresse du siège | Texte | Oui |
| Ville | Texte | Oui |
| Pays | Liste déroulante | Oui |
| Nom du contact | Texte | Oui |
| Email du contact | Email | Oui |
| Téléphone du contact | Texte | Non |

### Relation commerciale
| Champ | Type | Obligatoire |
|-------|------|-------------|
| CA annuel avec la marque (€) | Nombre | Oui |
| % de l'activité dédié à la marque | Nombre (0-100) | Oui |
| Nature de la relation | Liste (Fournisseur / Fabricant / Sous-traitant / Prestataire) | Oui |
| Depuis quelle année | Nombre | Non |

### Sites de production

> Section répétable : l'acteur peut ajouter autant de sites que nécessaire. Chaque site a ses propres champs.

**Par site (répétable) :**
| Champ | Type | Obligatoire |
|-------|------|-------------|
| Nom du site | Texte | Oui |
| Adresse complète | Autocomplete adresse (API) | Oui |
| Ville | Texte (rempli automatiquement) | Oui |
| Pays | Liste déroulante (rempli automatiquement) | Oui |
| Coordonnées GPS | Lat/Lng (calculées automatiquement) | Oui |
| Effectif du site | Nombre | Non |
| Secteur d'activité du site | Liste déroulante | Oui |
| Produits / Services fournis sur ce site | Texte | Oui |
| Savoir-faire / Procédés de fabrication | Texte | Non |

### Certifications
| Champ | Type | Obligatoire |
|-------|------|-------------|
| Certifications détenues | Liste multiple (ISO 9001, ISO 14001, ISO 45001, BSCI, SMETA, SA8000, Autre) | Non |
| Documents de certification | Fichier (PDF) | Non |
| Date d'expiration des certifications | Date | Non |

### Informations complémentaires
| Champ | Type | Obligatoire |
|-------|------|-------------|
| Commentaires libres | Texte long | Non |

---

## 5. Règles métier clés

1. **Déduplication** : si un même email reçoit plusieurs invitations, un seul compte est créé. Les N relations sont conservées et visibles dans la vue marque.
2. **Confidentialité** : un fournisseur rang 1 ne sait pas qu'un de ses sous-traitants est aussi déclaré par un autre fournisseur.
3. **Traçabilité** : chaque soumission de questionnaire est horodatée et liée à sa relation (fournisseur déclarant + marque).
4. **Rangs illimités** : la chaîne peut descendre aussi profond que nécessaire.
5. **Vue marque** : nœud fusionné pour les sous-traitants multi-déclarants, avec tous les liens entrants visibles.
6. **Export** : toutes les réponses sont exportables en Excel, avec colonnes : date de soumission, rang, déclaré par, marque, + tous les champs du questionnaire.

---

## 6. Modèle de données (conceptuel)

```
Brand
  ├── Users (email, password, role)
  ├── Questionnaire (champs dynamiques)
  └── Invitations → Actors (rang 1)

Actor (Fournisseur ou Sous-traitant)
  ├── Account (email, password)
  ├── QuestionnaireResponse (une seule par acteur par marque)
  └── Relations
        ├── declared_by: Actor | Brand
        └── declares: [Actor]

Relation
  ├── from: Brand | Actor
  ├── to: Actor
  ├── rank: number
  └── brand: Brand  ← pour isoler par marque
```

---

## 7. Contraintes techniques

- Déploiement : Vercel (frontend + backend séparés)
- Architecture : frontend et backend dans deux dossiers distincts
- Pas de fichiers persistants sur le serveur → export Excel généré à la demande
- Authentification : email + mot de passe (JWT)
- Multi-tenant : isolation des données par marque
