# Release Notes — Silo Retraite (domain-retirement)

Toutes les versions publiées de ce dépôt respectent la spécification [SemVer 2.0.0](https://semver.org/lang/fr/).

---

## [0.0.3-SNAPSHOT] - En cours

### Type de release
Maintenance (invisible pour vous)

### Résumé
Correction technique de la publication de ce composant (aucun changement de
comportement ni de fonctionnalité).

---

## [0.0.2] - 2026-12-07

### Type de release
Maintenance (invisible pour vous)

### Résumé
Aucun changement visible dans cette version : mise à jour interne des outils de
publication de ce dépôt uniquement.

---

## [0.0.1] - 2026-11-07

### Type de release
**Version initiale** (mise en place et validation de la structure autonome multi-dépôts)

### Résumé
Première version stable du silo Retraite (`domain-retirement`), regroupant `retirement-api` et `retirement-core` avec import du BOM centralisé, cycle de build autonome et configuration de déploiement GitHub Packages.

### Changements par composant
- **`retirement-api`** : contrats, ports, interface de service (moteur de calcul, projections) (aucun changement métier).
- **`retirement-core`** : moteur de calcul et persistance JPA des tables pension_*.

### Rétro-compatibilité & Compatibilité binaire
Non applicable : version initiale, aucune version antérieure publiée.
