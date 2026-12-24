# CLAUDE.md — anthonyferretti.fr

Site personnel d'Anthony Ferretti, en production. Répondre en français, avec vouvoiement.

## Architecture

- Site statique **Hugo extended** généré par **Osuny** (CMS de noesya). Le contenu est saisi dans l'admin Osuny puis synchronisé dans `content/fr/` (commits « Sync from osuny »).
- Thème Osuny en **sous-module git** : `themes/osuny` (https://github.com/osunyorg/theme.git), déclaré aussi en dépendance npm (`package.json`).
- Déploiement : `.github/workflows/deuxfleurs.yml`, à chaque push sur `main` → `yarn osuny build` (Hugo 0.169.0) → hébergement Deuxfleurs. **Aucune préproduction.**
- `netlify.toml` (Hugo 0.142) : fichier du modèle Osuny (commit initial « Osuny », dernière modification par l'équipe Osuny en janvier 2025). Aucun élément du dépôt ne l'utilise : le workflow déploie sur Deuxfleurs. Le conserver tel quel.
- À ne jamais modifier à la main :
  - `content/fr/` : toute correction de contenu passe par l'admin Osuny ;
  - fichiers générés par Osuny : `config/_default/languages.yaml`, `config/{development,production}/config.yaml`, `static/robots.txt` (en-tête « DO NOT EDIT »), et `config/staging/config.yaml` (sans en-tête).
- Fichier de config éditable : `config/_default/config.yaml` (valeurs par défaut disponibles dans `themes/osuny/hugo.yaml`).

## Règles de travail (imposées)

- **Ne jamais modifier `themes/osuny/`.** Uniquement des surcharges dans ce dépôt.
- Avant toute proposition : lire le template Hugo ou le Sass du thème concerné et identifier le sélecteur exact.
- Ordre de résolution, du plus léger au plus lourd :
  1. contenu dans l'admin Osuny (le dire au lieu de coder) ;
  2. configuration (`config/_default/config.yaml`) ;
  3. surcharge CSS dans `assets/sass/_style.sass` ;
  4. partiel Hugo dans `layouts/` en dernier recours.
- Ne pas ajouter de JavaScript ni de dépendance sans justification et sans proposer une variante sans ajout.
- Si un lien Figma est fourni, lire les valeurs via le MCP Figma et les traduire en Sass Osuny, avec les variables existantes, jamais en React ni en Tailwind.
- Ne jamais supposer qu'une option ou variable Osuny existe : la vérifier dans le thème.
- Charte, identité visuelle et typographie (Lexend) sont arrêtées : ne pas proposer d'alternative.
- Méthode : diagnostic sans rien modifier → proposition → attendre l'accord → une seule modification à la fois, en indiquant ce qu'elle fait, le fichier et la ligne, comment vérifier et comment revenir en arrière.
- Partiels, configuration et mises à jour du thème : tester sur une copie (scratchpad) avant d'appliquer. Pour le Sass, `hugo server` suffit.
- Après chaque modification, vérifier que le fichier du dépôt la contient bien : l'éditeur de l'utilisateur a déjà écrasé des modifications non commitées.
- **Jamais de commit, pull ni push** : proposer seulement un message de commit. L'utilisateur commite lui-même.
- Ne pas rédiger de message à noesya sans demande explicite.

## Styles : organisation et conventions

`assets/sass/main.sass` importe dans cet ordre : `_theme/utils`, `_fonts`, `_configuration`, `_theme/hugo-osuny`, `_page-curriculum-vitae`, `_style`.

- `_configuration.sass` : variables du thème (couleurs, typographie, interlignes, espacements…).
- `_style.sass` : toutes les surcharges, rangées dans des sections titrées. Titres de niveau 1 : `// TYPOGRAPHY`, `// COMPONENTS`, `// BLOCKS`, `// SECTIONS`, `// PAGES`, `// ARROWS`. Sous-sections : `// header`, `// taxonomies`, `// organization`, `// post`, etc.
- `_page-curriculum-vitae.sass` : styles propres à la page CV.
- `_fonts.sass` : Lexend (variable) et la police d'icônes `CustomIcons` (`static/assets/fonts/CustomIcons/`, glyphes Remix absents du sous-ensemble du thème, générés avec IcoMoon).
- **Aucun commentaire dans `_style.sass`**, sauf les titres de section `// xxx` : l'utilisateur les supprime tous, même courts.
- Utiliser les variables (`$spacing-1..5`, `$color-*`, `$border`, `$meta-line-height`…) et les mixins du thème (`media-breakpoint-up/down`, `in-page-with-sidebar`, `in-page-without-sidebar`, `in-page-with-or-without-sidebar`, `h3`…`h6`, `meta`, `small`, `icon`, `hover-translate-icon`, `stretched-link`), jamais de valeurs en dur.
- Points d'arrêt du thème : md 768, desktop 992, xl 1200.
- `space(n)` renvoie une chaîne : écrire `calc(-1 * #{space(n)})` pour une valeur négative.
- Dans les partiels Hugo, commentaires courts en anglais.
- Largeurs en colonnes : utiliser `columns(n)`, jamais la formule recopiée.
- Avant de supprimer une règle qui semble sans effet, comparer les styles calculés avec et sans elle (plusieurs largeurs ; repos, survol, ouvert). Garder les variables de `_configuration.sass` identiques au thème : elles protègent la charte de ses évolutions.

## Partiels surchargés (`layouts/_partials/`)

À comparer avec le thème après chaque `yarn osuny update-theme` : une évolution du partiel d'origine serait masquée.

| Fichier | Rôle |
|---|---|
| `head/meta/socials.html` | Copie du thème + `og:site_name` (SEO) |
| `main/hooks/before-end.html` | Données structurées schema.org `WebSite` + `Person` sur l'accueil |
| `blocks/template.html` | Espace insécable avant « (lien externe) » : la flèche ne passe pas seule à la ligne |
| `header/hero/content.html` | Même traitement pour le texte du hero, avec espaces normaux autour des liens |
| `commons/summary/helpers/GetTruncated.html` | Retire les liens des résumés (cartes entièrement cliquables) |
| `commons/single/pagefind.html` | Titre de résultat de recherche sans le sous-titre |
| `organizations/single.html`, `organizations/single/hero.html` | Logo déplacé dans le hero ; conteneur de présentation rendu seulement s'il a du contenu |
| `categories/section.html` | Voir ci-dessous |

`categories/section.html` a été créé en mai 2025 par l'équipe Osuny (commits « fix », « back to default outside posts »). La raison est donnée par les commentaires du fichier :
- catégories d'activités (`posts_categories`) : afficher la liste paginée de toutes les activités de la catégorie, au lieu des sous-catégories ;
- catégories de projets (`projects_categories`) : ne pas afficher la liste des sous-catégories ;
- autres taxonomies : comportement du thème.

Contenus de la catégorie : affichés seulement sur la première page de la pagination. Ne pas reprendre la condition `IsFirstPage` du thème pour les activités : elle initialise la pagination sans `uniq` et crée des articles en double.

## Commandes locales

- `hugo server` : usage courant de l'utilisateur, sur http://localhost:1313. Relancer après une modification de configuration.
- `yarn osuny dev` : vide `public/`, build, index Pagefind, puis `hugo server --minify`.
- `yarn osuny build` : build de production (`hugo --minify` + Pagefind), comme la CI.
- `yarn osuny update-theme` : met à jour le sous-module du thème.
- Hugo extended 0.169.0, installé via mise et fixé globalement (`mise use -g hugo-extended@0.169.0`), comme dans la CI. Si la CI change de version (`hugo-version` dans `.github/workflows/deuxfleurs.yml`), aligner la version locale.
- Vérifications : l'utilisateur teste surtout dans **Firefox sur Mac Retina** ; contrôler aussi Safari. Certains bugs Firefox n'apparaissent qu'avec le rendu WebRender réel (pas en capture headless).
- Pour tester sans toucher au dépôt (partiels, configuration, thème) : copier le dépôt (rsync, en liant `node_modules`) et builder avec `hugo -d <dossier>`, puis comparer avec `diff` ou `cmp`.

## Exigences RGAA et RGESN

- Citer le critère RGAA ou RGESN concerné par chaque modification. Ne dégrader aucun critère existant.
- Distinguer ce qui réduit le poids transféré (RGESN) de ce qui améliore seulement la lisibilité.
- Exemples appliqués : hiérarchie des titres conservée quand seul l'aspect change (RGAA 9.1) ; animations sous `prefers-reduced-motion: no-preference` ; pas de JavaScript ajouté ; pas de pages de redirection inutiles.

## Décisions prises et pièges rencontrés

**Configuration et SEO**
- Pages de personnes désactivées (cascade `build.render: never` sur `/persons`) : les 404 `/personnes/…` dans la Search Console sont attendues. Ne pas les rediriger.
- `sitemap.xml` est produit par le modèle intégré d'Hugo, pas par le thème. Les pages techniques et les fichiers en sont exclus par cascade `sitemap.disable` (`config.yaml`). Les chemins de `target.path` sont ceux du contenu (`/files`), pas les URL (`/fichiers/`). `/*_categories` sans `/**` cible seulement les pages racines.
- `files.sitemap.ignore: true` ne concerne que la page HTML « Plan du site », pas `sitemap.xml`.
- « En savoir plus » des blocs larges : forcé par le thème (`with_more: true`), aucun paramètre ne le désactive. Il est masqué en CSS.
- Projets masqués des listes (ex. RHU Talent) : cascade `build.list: never` dans `config.yaml`, avec le chemin du contenu (`/projects/2025/rhu-talent`), pas l'URL. La page reste générée, liée depuis le CV et les organisations, et trouvable dans la recherche. Elle disparaît de `/projets/`, des catégories, du RSS, du plan du site, de `sitemap.xml` et de la navigation précédent / suivant. Pour en masquer d'autres, ajouter leur chemin dans les mêmes accolades. Si l'année ou le slug change dans Osuny, mettre à jour le chemin, sinon le projet réapparaît sans erreur.
- Search Console : propriété de domaine, donc soumettre le sitemap avec l'URL complète `https://www.anthonyferretti.fr/sitemap.xml`.
- Les pages de personnes sont désactivées, mais les **blocs Personnes** sont utilisés (sections « Équipe ») : ne pas retirer leurs styles. Dans ces blocs, ne pas activer le lien vers la personne : il serait vide (RGAA 6.1).
- Si les pages de personnes sont réactivées, remettre `persons.single.backlinks: true` dans `config.yaml` (`false` par défaut dans le thème).
- Avertissement de build connu : `libsass` est déprécié par Hugo et sera retiré. Avant de changer de version de Hugo, vérifier que le thème compile encore.

**CSS**
- Panneaux du header et des taxonomies : Firefox n'anime pas `display` à la fermeture. L'état fermé repose donc sur `visibility`, `opacity` et `scale`, avec `@property --panel-opacity` et une animation `panel-open`.
- Voile gris du sous-menu : c'est un `box-shadow` (100vmax) découpé par `clip-path` sur le panneau. Le `body::after` du thème est masqué sur desktop, sinon il clignote.
- `$link-underline-offset` en `em` (0.2125em) et non en % : en %, Firefox coupe le soulignement sous la flèche de lien externe.
- Blocs larges : `min-width: 100%` et non `width` (perd en spécificité face au thème) quand il n'y a pas d'image. Les surcharges de taille nécessitent `in-page-with-or-without-sidebar`.
- Interlignes : `small` à 170 % ; sur-titres, sous-titres et métadonnées sur `$meta-line-height` (150 %).
- Titres d'organisations : la mise à jour du thème du 15/12/2026 (#1612) les a passés en `h4`. Ils sont ramenés en `h6`. Attention, `h6` est en capitales par défaut dans le thème : il faut ajouter `text-transform: none`.
- Avant d'utiliser un mixin de titre, vérifier ses valeurs par défaut (casse, interlettrage) dans `themes/osuny/assets/sass/_theme/design-system/typography.sass`.
- Filtres masqués sur `/activites/` et `/projets/` : ciblés par `aria-controls="categories-<slug>"`, jamais par `nth-child`. Un nouveau filtre s'affiche par défaut ; si un slug change dans Osuny, mettre à jour le sélecteur.
- Filtre « État » de `/projets/` : masqué seulement s'il n'a qu'un choix (`:not(:has(li + li))`). Il réapparaît seul dès qu'un deuxième état existe : ne pas simplifier ce sélecteur.
- Hero sur mobile : l'image reste avant le texte (décision). L'écart avec l'ordre de tabulation est connu et accepté (RGAA 12.8).
- Survol : pas d'effet sur un élément non cliquable. Les portraits des blocs Personnes sont en noir et blanc et ne reprennent leurs couleurs au survol que si le nom est un lien.
- Résumés : garder `:focus-within`, qui évite de couper un lien atteint au clavier si un résumé en contient de nouveau.

## Sécurité

Aucun secret dans le dépôt : les clés de déploiement et le webhook Slack sont des secrets GitHub (`secrets.*`). Ne jamais en écrire en clair.
