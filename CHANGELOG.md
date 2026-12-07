# Changelog — Retraite

Toutes les évolutions notables de ce dépôt sont documentées dans ce fichier,
régénéré automatiquement par [git-cliff](https://git-cliff.org/) à partir des
messages de commit ([Conventional Commits](https://www.conventionalcommits.org/fr/),
voir `CONTRIBUTING.md`). Pour le résumé rédigé à la main par version
(type de release, rétro-compatibilité), voir `release-note.md`.

## [0.0.3] - 2026-12-07

### Autres

- Release 0.0.3 (dd5f901)


### Corrigé

- Resoudre aussi le ${revision} du pom.xml source avant publication (e8f5169)


### Divers

- Met a jour version-suggestion.json (REL-050) [skip ci] (0cf2f0e)

- Repasser en 0.0.3-SNAPSHOT (d64a48c)


### Documentation

- Met a jour CHANGELOG.md (v0.0.2) [skip ci] (2c01e11)

- Ajouter la section 0.0.3 (e3419e7)


## [0.0.2] - 2026-12-07

### Autres

- Factoriser le numéro de version du dépôt (bc07569)

- Release 0.0.2 (d827bbf)


### Build

- Ajoute la configuration git-cliff (REL-040) (d27722d)

- Ajoute le script de suggestion de version (REL-050) (22a3bd8)

- Active le rapport XML japicmp necessaire a la suggestion (REL-050) (23ea790)


### Corrigé

- Committer CHANGELOG.md et version-suggestion.json des leur premiere generation (24bfc55)

- Accorder les droits d'ecriture au job build pour le push sur main (34d76bc)


### Divers

- Met a jour version-suggestion.json (REL-050) [skip ci] (6e2d577)

- Met a jour version-suggestion.json (REL-050) [skip ci] (7682acc)


### Documentation

- Documente la convention Conventional Commits (REL-020) (f0172ab)

- Ajouter la section 0.0.2 (aucun changement fonctionnel) (29c5544)


### Intégration continue

- Valide les messages de commit sur les pull requests (REL-020) (c2fac34)

- Active japicmp (comparaison API binaire a la derniere version publiee, REL-030) (0991403)

- Genere et publie CHANGELOG.md a chaque release (REL-040) (65f2b8d)

- Calcule et publie la suggestion de version a chaque merge sur main (REL-050) (8f8b13f)


## [0.0.1] - 2026-11-07

### Autres

- Apply patch: 0005-silos-7-domaines-restants.patch via AutoPatcher (558231d)

- Apply patch: myfamilybudget-domain-retirement-0001-ci-release-workflow.patch via AutoPatcher (50d463b)

- Ajout d'une section sur le processus de release dans le readme (56d5a04)

- Release 0.0.1 (14f3557)


<!-- genere automatiquement par git-cliff, ne pas editer a la main -->
