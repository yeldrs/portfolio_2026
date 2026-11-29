# Backlog

Source de vérité du suivi. Tâches finies : `docs/BACKLOG_ARCHIVE.md`. Détail d'une tâche : `docs/tasks/B-xxx.md`.
Kit : backlog-sync v3.

## Conventions

- `##` = epic, `E-xx · titre`. `###` = tâche, `B-xxx · titre`. `####` = sous-tâche.
- Une ligne `- clé: valeur` par champ : `statut`, `prio`, `jalon`, `deps`, `description`, `fiche`, `fin`. Aucune autre clé.
- `statut` : todo, doing, blocked, verify, done. Les epics portent aussi un `statut`. `prio` : P0 à P3.
- `description` : 2 ou 3 lignes. `fiche` (optionnel) : `docs/tasks/B-000.md`. `deps` : identifiants B-xxx séparés par des virgules (un blocage en texte libre va dans `description`).
- Ajouter une tâche à la fin de son epic. Ne jamais réutiliser, renuméroter ni retitrer un identifiant.
- Tâches finies : `node tools/notion-ref.js backlog-archive --apply` les déplace dans l'archive.
- Contrôle avant commit : `node tools/backlog-check.js` (lancé par le hook pre-commit).

## Plusieurs agents

- Tout agent peut écrire ici, avec traçabilité. Depuis une branche, une tâche nouvelle ne prend pas de `B-xxx` : elle prend un fichier `docs/tasks/inbox/<slug>.md` (slug `^[a-z0-9-]+$`). Celui qui merge la promeut en `B-xxx` et le dit dans le message du commit.
- Une tâche créée ou modifiée par un agent porte en première ligne de `description` : `branche agent/<outil>-<slug>`.
- Intégration par merge commit, jamais par squash, pour garder qui a fait quoi.

## Migration

Migré depuis l'ancien `BACKLOG.md` racine. Priorité : « medium » = P2, « low », « info » et « idea » = P3 (correspondance prop., à valider). Les tâches migrées ne portent pas la ligne « branche agent/… » : elles sont créées en bloc par la mise en place.

## Jalons

| Jalon | Nom | Objectif |
| --- | --- | --- |
| S1 | Mise en ligne | Publier Workflow et Atelier, conclure le test A/B (CADRAGE.md, évolutions imaginées) |
| S2 | Finitions | Écarts de contenu, dette de design et d'architecture |
| Hors | Hors périmètre actuel | Idées et évolutions écartées pour l'instant |

## E-01 · Contenu à trancher par le propriétaire

- statut: todo

### B-001 · Études de cas : forme de methodology et delivery dans caissedesdepots.yaml

- statut: todo
- prio: P3
- jalon: S2
- description: `en.methodology` / `en.delivery` sont une chaîne simple, `fr.methodology` / `fr.delivery` un `string[]` : le même projet s'affiche différemment selon la langue. Choisir une forme pour les deux. Cosmétique. Jalon prop., à valider.

### B-002 · Ordre de keyInsights différent entre en et fr dans 900care.yaml

- statut: todo
- prio: P3
- jalon: S2
- description: Les éléments de `keyInsights` sont dans un ordre différent en `en` et en `fr`. À aligner si la parité est voulue. Jalon prop., à valider.

### B-003 · Faute de frappe FR dans le rôle de l'équipe de batchcooking.yaml

- statut: todo
- prio: P3
- jalon: S2
- description: `credits.team[0].role` vaut `{ en: "…developer", fr: "…developper" }` : le FR est une faute reprise telle quelle de l'ancien contenu. À corriger en une chaîne partagée sur confirmation du propriétaire. Jalon prop., à valider.

### B-004 · Relire la section Significant Work de about.fr.ts

- statut: todo
- prio: P3
- jalon: S2
- description: Traduction EN vers FR non vérifiée, jamais comparée au vrai CV (signalé dans l'en-tête du fichier). Relecture par le propriétaire. Jalon prop., à valider.

### B-005 · about.en.ts et about.fr.ts volontairement désynchronisés

- statut: todo
- prio: P3
- jalon: Hors
- description: Le FR a été refait depuis un CV plus récent, l'EN est resté plus ancien. Suivi, pas une dérive. À rouvrir seulement si le propriétaire le demande.

## E-02 · Page Workflow

- statut: todo

### B-006 · Workflow : logos manquants (UXtweak, class-variance-authority, axe-core)

- statut: todo
- prio: P2
- jalon: S1
- description: Absents de simple-icons, aucun kit presse trouvé : carré pointillé en attendant. Claude Design utilise la marque Claude, Google Play Console la marque Google Play (à confirmer). Jalon prop., à valider.

### B-007 · Workflow : captures manquantes

- statut: todo
- prio: P2
- jalon: S1
- description: Tenon est fourni. Restent en placeholder Food Journal, portfolio et deux légendes du hi-fi Tenon. Étapes 1, 2, 4, 5 : pas d'écran voulu, sauf captures réelles en 4 et 5. Jalon prop., à valider.
- fiche: docs/tasks/B-007.md

### B-008 · Workflow : relire la traduction FR et trancher les points ouverts du brief

- statut: todo
- prio: P2
- jalon: S1
- description: Relire le FR des 5 étapes et de `workflow.fr.ts`. Trancher la position sur l'IA, le lien du dépôt public, Food Journal et Tenon. Jalon prop., à valider.

### B-009 · Workflow : bandeau de clôture vers le contact

- statut: todo
- prio: P3
- jalon: S1
- description: Le brief ne fournit aucun texte : le pied de page « Let's connect ! » tient lieu de clôture. Jalon prop., à valider.

### B-010 · Workflow : logos équipe et projet dans les tags

- statut: todo
- prio: P3
- jalon: S1
- description: Carré pointillé pour l'instant. Jalon prop., à valider.

### B-011 · DeviceFrame.astro : décider des cadres des galeries

- statut: todo
- prio: P3
- jalon: S1
- description: Branché dans les galeries (`WorkflowGallery`, hi-fi Tenon en cadre sombre). À décider : UI kit Tenon sans cadre desktop (l'image a déjà sa barre de fenêtre), variante navigateur pour les web apps. Jalon prop., à valider.

### B-012 · Canevas Claude Design : resynchroniser Hifi-B-mobile

- statut: todo
- prio: P3
- jalon: S1
- description: `Hifi-B-mobile` a encore l'ancien style d'onglets et l'ancien filtre : à resynchroniser avec le desktop et la liste d'outils non interactive. Jalon prop., à valider.

### B-013 · Workflow : valider schémas, légendes, bannières et mobile des galeries

- statut: todo
- prio: P2
- jalon: S1
- description: Schémas d'outils Food Journal et portfolio (flèches déduites des textes), légendes et alt des écrans Tenon, bannières 1800x600 à ajouter, étapes 2, 4 et 5 à différencier, mobile des galeries à vérifier. Jalon prop., à valider.
- fiche: docs/tasks/B-013.md

### B-014 · Workflow : dégradé sous la barre des onglets projet à retravailler

- statut: todo
- prio: P3
- jalon: S1
- description: Le `after:` de `data-tabs-bar` dans `WorkflowProjectTabs.astro` n'est pas beau. Laissé en place pour l'instant. Jalon prop., à valider.

### B-015 · Publier la page Workflow (fusion de feat/workflow-page)

- statut: todo
- prio: P2
- jalon: S1
- description: La page est sur la branche `feat/workflow-page`, non fusionnée (CADRAGE.md, évolutions imaginées). Priorité et jalon prop., à valider. Probablement après B-007, B-008 et B-013 : à confirmer.

## E-03 · Atelier et assets

- statut: todo

### B-016 · Atelier : publier /workshop et /fr/atelier

- statut: todo
- prio: P2
- jalon: S1
- description: Page construite mais non publiée (noindex, hors sitemap, aucun lien). Une longue liste de relectures et de décisions est à faire avant de la lier. Jalon prop., à valider.
- fiche: docs/tasks/B-016.md

### B-017 · og:image des études de cas encore en WebP

- statut: todo
- prio: P3
- jalon: S2
- description: L'`og:image` d'une étude de cas est le `cover` WebP (accueil et à propos utilisent un JPEG). Exporter des JPEG 1200x630 si les aperçus de lien X et LinkedIn comptent pour les partages. Jalon prop., à valider.

### B-018 · Hero.astro : image de profil commentée

- statut: todo
- prio: P3
- jalon: S2
- description: L'`<img>` de profil est commentée, `profile-pic.webp` ne sert que d'image JSON-LD (`personLd`). Décider : l'afficher ou retirer l'asset. Jalon prop., à valider.

### B-019 · Publier l'étude de cas biomimicry (brouillon)

- statut: todo
- prio: P3
- jalon: S1
- description: `isDraft: true` dans `biomimicry.yaml` faute d'images (CADRAGE.md, évolutions imaginées). Le chemin `/images/biomimicry/*` n'existe pas ; des images sont sous `public/images/workshop/biomimetisme/` (audit). Priorité et jalon prop., à valider.

## E-04 · Architecture et design system

- statut: todo

### B-020 · Layout : choisir qui enveloppe dans BaseLayout

- statut: todo
- prio: P3
- jalon: S2
- description: `ProjectLayout` s'enveloppe lui-même dans `BaseLayout`, alors que `HomeLayout` et `AboutLayout` sont enveloppés par leur page. Choisir une forme. Jalon prop., à valider.

### B-021 · Classe text-md inexistante

- statut: todo
- prio: P3
- jalon: S2
- description: Utilisée dans `Button.astro`, `Footer.astro`, `HomeLayout.astro` et `404.astro`. Elle n'existe ni dans les tokens ni dans Tailwind : la taille est héritée. Passe à faire avec le propriétaire pour choisir la taille voulue. Jalon prop., à valider.

### B-022 · Script du toast de copie d'e-mail dupliqué

- statut: todo
- prio: P3
- jalon: S2
- description: Environ 40 lignes de JS en double entre `Footer.astro` et `AboutLayout.astro`. Extraire un helper partagé. Reporté depuis la refonte de 2026-09 : le JS inline émis change, un test de clic manuel est nécessaire. Jalon prop., à valider.

## E-05 · Outillage et infra

- statut: todo

### B-023 · CI : rendre le job check bloquant

- statut: todo
- prio: P3
- jalon: S2
- description: Le job `check` de `.github/workflows/deploy.yml` est en `continue-on-error: true`. Le passer en barrière dure quand l'arbre reste propre sous `astro check`. Jalon prop., à valider.

### B-024 · npm audit : avis sur les dépendances de dev transitives

- statut: todo
- prio: P3
- jalon: S2
- description: Avis dans la chaîne tailwind et postcss. À revoir après toute mise à jour de dépendance. Jalon prop., à valider.

### B-025 · Hook Stop lançant astro check (idée)

- statut: todo
- prio: P3
- jalon: Hors
- description: Optionnel. Sous Windows et PowerShell : vérifier la robustesse avant de l'ajouter.

### B-026 · Test A/B de la phrase du hero : lire les résultats et nettoyer

- statut: todo
- prio: P2
- jalon: S1
- description: Lancé le 2026-11-22. Lire les résultats dans Umami (propriété `variant`), puis retirer la variante perdante, le script `data-hero` de `BaseLayout.astro` et le CSS de `Hero.astro`. Jalon prop., à valider.

## E-06 · Sécurité : décision du propriétaire

- statut: todo

### B-027 · Historique git : numéro de téléphone dans le commit 604a7ee

- statut: todo
- prio: P2
- description: Le commit `604a7ee` (déjà poussé en public) contient le numéro de téléphone personnel du propriétaire dans un fichier supprimé depuis. Une purge complète demande `git filter-repo` ou BFG et un force-push sur une branche publique : destructif, décision du propriétaire.

## E-07 · Boîte de réception

- statut: todo
