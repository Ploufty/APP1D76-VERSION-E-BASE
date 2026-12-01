# Guide du projet LabERUN76

> Ce fichier sert de **notice** pour les personnes qui maintiennent le projet et de **mémoire de travail** pour Claude
> (Claude Code le lit automatiquement au début de chaque session). À tenir à jour quand l'organisation change.

---

## 1. Le projet en une minute

**LabERUN76** est la page d'accueil des outils numériques de la **Mission Numérique Éducatif 76** (DSDEN de Seine-Maritime).
Elle présente des applications web pour l'école primaire, rangées par catégories, avec recherche, mode sombre,
réglages d'accessibilité, installation comme application et fonctionnement hors connexion.

Elle est publiée sur **la Forge des communs numériques éducatifs** (GitLab de l'Éducation nationale) :
- projet : <https://forge.apps.education.fr/missionnumerique76/laberun76> ;
- site (adresse provisoire) : <https://missionnumerique76.forge.apps.education.fr/laberun76>.

Le principe :

> **Un outil = un dossier dans `outils/`.** Un script relit ce dossier et met à jour la liste affichée.
> **Une seule charte graphique dans `charte/`**, chargée par toutes les pages.

Le site est **100 % statique** (HTML, CSS, JavaScript). Il n'y a ni serveur, ni base de données, ni dépendance à installer.

---

## 2. Organisation des fichiers

```
index.html              La page d'accueil
charte/                 ★ LA CHARTE GRAPHIQUE (source unique, chargée par TOUTES les pages)
  charte.css            Jetons (couleurs, échelles), en-tête commun, composants, panneau, pied de page
  charte.js             Réglages d'affichage, thème, panneau « Affichage », étapes, Outil.esc / telecharger / word
  icones/               Logo (icon.svg), favicon et icônes de l'application
  index.html            Guide visuel de la charte (couleurs et contrastes en direct, échelles, composants)
accueil/                Ce qui est propre à la page d'accueil
  accueil.css           Fond animé, grand titre, recherche, menu des catégories, cartes d'outils
  accueil.js            Rendu des outils, recherche, défilement, effets, constellation, installation
  outils.js             ⚙ GÉNÉRÉ : la liste des outils (ne jamais modifier à la main)
pages/                  Pages du pied de page : plan-du-site, mentions-legales, contact, accessibilite (.html)
outils/                 ★ LES OUTILS : un dossier par outil
  categories.json       Liste et ordre des catégories
  tirage-au-sort/       Exemple d'outil : ses fichiers + sa fiche outil.json
  _modele/              Page modèle d'un outil (ignorée par l'accueil car « _ »)
a-integrer/             Outils en attente : fiches de l'ancien site et nouveaux outils déposés pour Claude
sw.js                   Service worker : hors ligne (VERSION et CORE mis à jour automatiquement ; doit rester à la racine)
manifest.webmanifest    Fiche de l'application installable (nom, couleurs, icônes)

scripts/                Outils de maintenance (Node.js, sans dépendance)
  generer.mjs           Lit outils/ et vérifie les fiches, écrit accueil/outils.js, met à jour la CSP, le plan du site et sw.js
  ajouter.mjs           Assistant en questions/réponses pour créer une fiche
  securite.mjs          Contrôle de sécurité (secrets, fichiers sensibles, CSP…)
docs/
  CHARTE.md             Règles de la charte graphique
  ACCESSIBILITE.md      Cahier des charges accessibilité (RGAA) et modèle de déclaration
  PUBLIER-SUR-LA-FORGE.md  Tutoriel : créer le projet sur la Forge et mettre le site en ligne
.agents/skills/         Compétences pour assistants (modern-web-guidance) ; .claude/skills/ y pointe. Jamais publiées
README.md               Présentation et tutoriel « Ajouter un outil » (pour les collègues)
CLAUDE.md               Ce guide
.gitlab-ci.yml          Forge : génère, contrôle et publie sur GitLab Pages (vérifie seulement hors de main)
```

**Règle d'or :** on travaille dans `outils/`. On touche à `charte/` pour l'apparence de **tout** le site,
à `index.html` et `accueil/` seulement pour ce qui est propre à la page d'accueil.

**Chemins relatifs selon l'endroit :** depuis la racine `charte/…`, `pages/…` ; depuis `pages/` ou `charte/` : `../` ;
depuis un outil : `../../`. Ne jamais écrire de lien qui commence par `/` (le site est servi dans `/laberun76/`).

---

## 3. Comment ça marche

```
outils/                     scripts/generer.mjs              index.html (dans le navigateur)
├─ categories.json   ──┐                                      ├─ charge charte/charte.js (réglages, panneau)
├─ outil-a/outil.json ─┼──►  lit, vérifie, trie  ──►  accueil/outils.js → window.LABERUN76
└─ outil-b/outil.json ─┘     + CSP de index.html              └─ charge accueil/accueil.js → cartes
                             + liste des outils de pages/plan-du-site.html
                             + VERSION/CORE dans sw.js
```

1. **`scripts/generer.mjs`** (`construireCatalogue`) parcourt `outils/`. Chaque sous-dossier est un outil. Les dossiers qui commencent par `.` ou `_` sont ignorés.
   - Si le dossier a une fiche `outil.json`, elle est lue et vérifiée.
   - Sinon, l'outil va dans la catégorie `autres`. Son titre et sa description sont lus dans les balises `<title>` et `<meta name="description">` de sa page.
2. Il écrit ensuite `accueil/outils.js` (`window.LABERUN76 = { categories: [...] }`) et met à jour :
   - la **Content-Security-Policy** de `index.html` (aucun script intégré aujourd'hui : `script-src 'self'` ; s'il y en avait un, son empreinte serait ajoutée) ;
   - la liste des outils de `pages/plan-du-site.html` (entre `<!-- outils:debut … -->` et `<!-- outils:fin -->`) ;
   - `VERSION` (empreinte de l'accueil, des pages, de la charte **et des fichiers des outils**, fins de ligne Windows et Linux confondues)
     et `CORE` (`index.html`, le manifeste, `pages/`, `charte/` et `accueil/`) dans `sw.js`.

   Le script n'écrit un fichier que si son contenu change. Le relancer sans rien modifier ne produit donc aucun changement.
3. **`charte/charte.js`**, chargé dans le `<head>` de chaque page, applique les réglages d'affichage avant le premier rendu
   (pas de flash), puis ajoute le bouton et le panneau « Affichage ». Il émet `charte:affichage` à chaque changement et
   `charte:pret` quand le panneau existe (l'accueil y ajoute le bloc « Installer l'application »).
4. **`accueil/accueil.js`** lit `window.LABERUN76`, génère les sections, les cartes (`.carte-outil`) et le menu, puis active les interactions.
   Tous les textes venant des fiches sont **échappés** (fonction `esc`) : une fiche ne peut pas injecter de HTML.
5. **Automatisme (Forge) :** à chaque envoi sur `main`, `.gitlab-ci.yml` exécute `npm run generer` puis publie `public/`.
   Le site en ligne est donc toujours à jour, même si `accueil/outils.js` n'a pas été régénéré avant l'envoi.

### Format des fichiers de données

`outils/categories.json` est une liste. L'ordre de la liste est l'ordre d'affichage.
```json
[{ "id": "maths", "titre": "Mathématiques", "court": "Maths", "description": "Calcul et automatismes", "icone": "🔢", "couleur": "rouge" }]
```
- `id` : minuscules, chiffres et tirets. Dans une fiche, `categorie` accepte l'`id` ou le titre (« Direction d'école » est ramené à `direction`).
- `court` : libellé affiché sur mobile.
- `couleur` : `bleu`, `rouge`, `vert`, `orange`, `violet` ou `turquoise`.
- La catégorie `autres` doit exister : elle reçoit les dossiers sans fiche.
- Une catégorie sans outil n'est pas affichée.

`outils/<dossier>/outil.json` :
```json
{ "titre": "Tirage au sort", "description": "Une phrase (160 caractères max).", "icone": "🎲", "categorie": "vie-de-classe" }
```
Champs facultatifs :
- `"page": "carnet.html"` : page d'entrée si ce n'est pas `index.html` (inutile si le dossier n'a qu'une page `.html`) ;
- `"ordre": 1` : position dans la catégorie (sinon ordre alphabétique) ;
- `"url": "https://…"` : outil hébergé ailleurs, à la place de `page`.

---

## 4. Tutoriel : modifier le projet

### Ajouter un outil
1. Copier le dossier de l'outil dans `outils/`. Un nom sans espace ni accent est préférable, par exemple `calcul-flash`.
2. Créer la fiche : `npm run ajouter`, ou écrire `outil.json` à la main puis lancer `npm run generer`.
3. Ouvrir `index.html` pour vérifier, puis envoyer (commit et push).

Pour ne copier que ce qui sert : prendre les fichiers de l'application, sans les `README.md`, notes de développement ni `node_modules`.

### Intégrer un outil confié à Claude
La personne dépose les fichiers bruts dans `a-integrer/<nom>/` (sur la Forge : **Web IDE**, glisser le dossier) puis écrit
« Nouvel outil dans a-integrer/<nom> : intègre-le », avec parfois des indications (public, catégorie, nom souhaité).
Claude fait alors tout, sans poser de question sauf blocage réel :
1. **Branche** partant de `main` à jour (une branche par travail, supprimée après la fusion).
2. **Dossier** : déplacer vers `outils/<nom-sans-espace-ni-accent>/`. Retirer ce qui ne sert pas à l'outil (`README.md`, notes, `node_modules`, `.zip`, sauvegardes). Si une fiche préparée existe déjà dans `a-integrer/`, reprendre ses valeurs.
3. **Lire l'outil** pour le comprendre : page d'entrée, ce qu'il fait, pour qui.
4. **Fiche `outil.json`** : titre court et parlant ; description d'une phrase (160 caractères max) ; un emoji ; la catégorie la plus juste parmi `outils/categories.json` (en créer une seulement si aucune ne convient) ; `page` si ce n'est pas `index.html` ; `ordre` si utile.
5. **Appliquer la charte** (voir ci-dessous) sans changer le fonctionnement de l'outil.
6. **Contrôler l'outil** : chemins relatifs et majuscules exactes, pas de ressource en `http://`, pas de données d'élèves ni de secret, fonctionne hors connexion si possible. Corriger les petits défauts ; signaler les gros.
7. **`npm run generer`** (« Aucun problème bloquant »), puis test dans le navigateur : la carte, la recherche, l'ouverture de l'outil, aucune erreur dans la console.
8. **Commit, push, demande de fusion** vers `main`, avec un résumé : catégorie choisie, description et corrections faites.

### Charte graphique
Règles complètes : **`docs/CHARTE.md`** ; guide visuel : **`charte/index.html`**.
- **Une seule source** : `charte/charte.css` + `charte/charte.js`, chargés par l'accueil, les pages et les outils.
  `accueil/accueil.css` ne contient que ce qui est propre à l'accueil (fond animé, grand titre, cartes 3D).
- **Jetons** (section 2 de `charte.css`) : couleurs par rôle (`--primary`, `--accent`, `--danger`, `--green`, `--orange`,
  `--text`, `--muted`, `--bg`, `--surface`, `--surface-2`, `--surface-alpha`, `--border`, `--on-accent` et les `-soft`),
  texte `--t-xs` à `--t-xl` + `--t-titre` / `--t-titre-accueil`, espacements `--e-1` à `--e-7`, arrondis `--r-s/m/l/xl/pill`,
  ombres `--o-1/2/3`, `--cible` (44 px), `--largeur`, `--largeur-entete`. **Jamais de valeur en dur.**
- **En-tête commun** : `<div class="filet">` en tout premier, puis `<header class="site-header">` avec la seule `.brandbar`
  (logo, nom, bouton de thème ; `charte.js` ajoute « Affichage »). Le titre de la page est un `.titre-page` en tête de `<main>`.
  L'accueil garde le même en-tête (transparent via `<body class="accueil">`) suivi de son grand titre `.hero`.
- **Pour un outil** : partir de `outils/_modele/index.html`, ajouter les styles propres à l'outil dans sa page avec les jetons.
  Composants : `.card`, `.step`, `.form-row`, `.toggle-wrap`, `.btn` / `.btn-ghost` / `.btn-accent` / `.btn-block` / `.btn-remove`,
  `.table-wrap` + `.table`, `.alert-info` / `-warning` / `-error`, `.hint`, `.a-definir`. En JS : `Outil.esc`, `Outil.telecharger`, `Outil.word`.
  Pas de `onclick="…"` : brancher les événements avec `addEventListener`.
  Exemples : `outils/orga-recre/` (étapes, tableau, export Word) et `outils/tirage-au-sort/` (plein écran, feuille `css/style.css`).
- **Modifier la charte change toutes les pages** : vérifier le guide visuel, l'accueil, les pages et chaque outil.

### Identité visuelle
- **Couleurs** : `--primary` bleu canard `#0b5a73`, `--accent` orange `#c2410c`, `--danger` rouge `#b42318` réservé aux erreurs ;
  en sombre `#7cc4d9`, `#ff8a5c`, `#ff8a80` sur `#141a24`. Toutes passent le contraste AA. Pas de bleu-blanc-rouge.
- **Police** : Atkinson Hyperlegible (400 et 700) ; le zéro barré est voulu.
- **Logo** : `charte/icones/icon.svg`. Les PNG (`apple-touch-icon`, `icon-192`, `icon-512`, `icon-maskable-512`) se régénèrent
  à partir de ce SVG (la version « maskable » a un fond plein et son contenu réduit à 80 %).
- **Pied de page** : même bandeau partout (`.pied-liens`) : Plan du site, Mentions légales, Contact, Accessibilité : non conforme,
  Paramètres d'accessibilité (bouton `data-affichage`). Lien de la page courante en `aria-current="page"`.

### Retirer ou déplacer un outil
- **Retirer :** supprimer son dossier, puis `npm run generer`.
- **Changer de catégorie ou d'ordre :** modifier `categorie` ou `ordre` dans sa fiche, puis `npm run generer`.

### Ajouter une catégorie
Ajouter un bloc dans `outils/categories.json` (ou choisir « Nouvelle catégorie » dans `npm run ajouter`).
Pour une **nouvelle couleur** :
1. dans `accueil/accueil.css`, ajouter `.cat-xxx { --cat: …; --cat-soft: …; }` et sa variante `[data-theme="dark"] .cat-xxx` ;
2. dans `scripts/generer.mjs`, ajouter `'xxx'` à `COULEURS`.

La couleur `--cat` doit avoir un **contraste d'au moins 4,5:1** sur le fond (blanc en clair, `#1c2431` en sombre).

### Changer les textes de la page d'accueil
Dans `index.html` : le grand titre est le `<h1>` de `.hero` (chaque mot est un `<span style="--w:N">`, la partie soulignée est `.accent`) ;
l'accroche est le `<p>` qui suit ; le pied de page est `<footer>` ; le nom et le sous-titre sont dans `.brand`.
Pour un logo image : déposer `logo.png` dans `charte/`, décommenter la ligne `<img src="charte/logo.png">`, puis `npm run generer`.

### Changer un comportement de l'accueil
`accueil/accueil.js` est une seule fonction découpée en 6 blocs : 1. rendu des outils et du menu ; 2. recherche (insensible aux accents) ;
3. défilement ; 4. effets de souris ; 5. constellation du grand titre (`<canvas>`, en pause hors écran) ; 6. installation et hors ligne.
Les animations passent par des **variables CSS** que le script met à jour. Les réglages d'affichage sont gérés par `charte/charte.js`.

---

## 5. Commandes

Toutes les commandes demandent Node.js 18 ou plus, et **aucun `npm install`**.

| Commande | Rôle |
|---|---|
| `npm run ajouter` | Assistant : crée ou modifie une fiche, puis met la page à jour |
| `npm run generer` | Relit `outils/`, écrit `accueil/outils.js`, met à jour la CSP, le plan du site et `sw.js`, puis lance le contrôle de sécurité |
| `npm run verifier` | Vérifie les fiches sans rien écrire (code de sortie 1 en cas d'erreur) |
| `npm run securite` | Contrôle de sécurité seul |
| `npm run apercu` | `generer`, puis serveur local sur http://localhost:8080 |

Pour tester l'installation et le hors ligne, il faut passer par `npm run apercu` ou par un site en `https://`.

---

## 6. Sécurité

- **Fiches :** `url` en `https://` uniquement ; `page` sans `..` ni `/` au début ; nom de fichier vérifié **en respectant les majuscules** ; catégorie et couleur prises dans une liste fermée.
- **Affichage :** tout texte venant d'une fiche est échappé ; les réglages enregistrés dans le navigateur sont validés (`nettoyer` dans `charte.js`).
- **CSP** dans `index.html` : seuls les scripts du site (`script-src 'self'`) ; les polices ne peuvent venir que du site ou de `cdn.jsdelivr.net` ; aucun `onclick=`.
- **`securite.mjs`** bloque la mise à jour en cas de clés privées, jetons, mots de passe en clair, fichiers `.env`, `.sql`, `.key`, `.pem`, `.bak`, archives `.7z`/`.tar`/`.gz`, ou liens symboliques (sauf `.claude/skills/`, jamais publié). Il signale aussi les ressources en `http://`, les scripts externes sans `integrity`, les `.zip` et documents bureautiques, et les fichiers de plus de 10 Mo.
- **Données personnelles :** ne jamais déposer de données d'élèves dans `outils/`. Tout le contenu de la branche est public.

---

## 7. Publication

- **Forge (GitLab Pages) :** sur `main`, `.gitlab-ci.yml` exécute `npm run generer`, copie `index.html`, `sw.js`, le manifeste,
  `charte/`, `accueil/`, `pages/` et `outils/` (sans `outils/_modele/` ni `categories.json`) dans `public/` et publie.
  Ni `a-integrer/`, ni `scripts/`, ni `docs/`, ni les compétences d'assistants ne sont mis en ligne.
- **Autres branches et demandes de fusion :** `npm run verifier` et `npm run securite`, sans publier.
- **Mise en place :** `docs/PUBLIER-SUR-LA-FORGE.md`.
- **Hors ligne :** chaque changement de contenu modifie `VERSION` dans `sw.js`. `accueil/outils.js`, les pages et les fichiers de `outils/`
  passent d'abord par le réseau (le cache ne sert que hors connexion).

---

## 8. Pièges connus

| Symptôme | Cause et solution |
|---|---|
| Pipeline en attente sans fin | Aucun exécuteur activé : voir `docs/PUBLIER-SUR-LA-FORGE.md`. |
| Erreur 404 ou adresse en `laberun76-xxxx` | Pages pas encore publié, visibilité de Pages, ou option « domaine unique » : voir `docs/PUBLIER-SUR-LA-FORGE.md`. |
| Un outil n'apparaît pas en ligne | Le pipeline a échoué : **Compilation › Pipelines**, cliquer sur la tâche rouge pour lire le message. |
| Un outil n'apparaît pas en local | `accueil/outils.js` n'a pas été régénéré : lancer `npm run generer`. |
| « introuvable, mais X existe » | Erreur de majuscules dans `page` ou dans le nom du dossier. |
| Page sans style ni panneau | Mauvais chemin vers `charte/` (`../` depuis `pages/`, `../../` depuis un outil). |
| Police différente d'Atkinson Hyperlegible | Le CDN jsDelivr est bloqué par le réseau. La police système prend le relais, c'est normal. |
| Ancienne version affichée | Cache du service worker : recharger avec Ctrl + F5, ou vérifier que `sw.js` a bien une nouvelle `VERSION`. |
| Pas de bouton « Installer » | Normal en double-clic (`file://`) et sur iPad ; le panneau affiche alors la marche à suivre pour iOS. |

---

## 9. Consignes pour Claude (et pour tout développeur)

- **Langue :** interface, messages, commentaires et documentation en **français**. Commits en anglais, avec les lignes d'attribution demandées.
- **Aucune dépendance npm.** Les scripts n'utilisent que Node.js et le site n'utilise que des fichiers statiques. « Ouvrir `index.html` = voir la page ».
- **Ne jamais modifier `accueil/outils.js` à la main.** Après toute modification de `outils/`, `charte/`, `pages/` ou de l'accueil, lancer `npm run generer` et commiter les fichiers modifiés.
- **Style du code :** CSS par jetons de la charte et sections numérotées ; JS en une seule fonction autonome, sans bibliothèque ; échapper tout texte injecté ; pas de gestionnaire d'événement dans le HTML.
- **Accessibilité à maintenir :** contraste AA, zones tactiles de 44 px, focus visible, `aria-label` sur les boutons-icônes, respect de `prefers-reduced-motion` et de `[data-motion="reduce"]`. Liste RGAA : `docs/ACCESSIBILITE.md`.
- **Vérifier avant d'envoyer :**
  1. `node --check` sur chaque fichier JS modifié ;
  2. `npm run generer`, qui doit afficher « Aucun problème bloquant » ;
  3. ouvrir l'accueil, les pages, le guide de la charte et les outils : cartes, menu, recherche, thème, panneau, aucune erreur dans la console ;
  4. tester les largeurs 320, 390, 768, 1280 et 1920 px, sans défilement horizontal ;
  5. en cas de modification visuelle, vérifier les modes clair, sombre, contraste renforcé et texte à 130 %.
- **Branches :** `main` est la seule branche de référence, la seule que publie la Forge. **Une branche par travail**
  (`claude/*` pour Claude), fusionnée dans `main` par demande de fusion puis **supprimée**. Pas de branche qui traîne.
- **Fonctionnalités écartées volontairement :** compilation et minification (v3/v4), police Marianne (identité de l'État), flux RSS.

---

## 10. Historique des décisions

| Version | Décision |
|---|---|
| v1 | Fond blanc, bleu-blanc-rouge, sobriété, animations au survol et en fond |
| v2 | Catégories colorées, menu collant, police Marianne, mode sombre, panneau d'accessibilité, application installable et hors ligne |
| v3 | Compilation pour la Forge (abandonnée) |
| v4 | « Un outil = un dossier » avec une fiche `outil.json`, et contrôle de sécurité |
| **Clean** | Page directement à la racine sans compilation, `outils.js` généré automatiquement, zéro dépendance |
| Simplification | Fichiers de l'accueil regroupés dans `accueil/`, `catalogue.mjs` fusionné dans `generer.mjs` |
| UI des outils | UI de référence commune aux outils, réglages partagés avec l'accueil, export Word |
| Relecture | Tirage au sort passé à l'UI de référence, étiquettes déplaçables au doigt et au clavier, plus aucun `onclick` |
| **LabERUN76** | Renommage d'Apps1D76 en LabERUN76, publication sur la Forge uniquement, revue du code |
| Identité propre | Palette « bleu canard & orange », police Atkinson Hyperlegible, nouveau logo |
| Pied de page | Bandeau commun (plan du site, mentions légales, contact, accessibilité, paramètres d'accessibilité) et pages correspondantes |
| **Charte ancrée** | Rangement simplifié (`charte/`, `accueil/`, `pages/`, `outils/`, `a-integrer/`, `docs/`) ; une seule charte (jetons et échelles fixes, en-tête harmonisé, guide visuel, `docs/CHARTE.md`) ; plus aucun script intégré dans l'accueil ; branches fusionnées supprimées |

---

## 11. À faire et rappels

À rappeler à la personne qui maintient le projet à la prochaine occasion (puis retirer la ligne une fois fait) :

- [ ] **Refaire le logo** (demandé le 18/11/2026) : l'actuel (`charte/icones/icon.svg`, « 76 » sur carré bleu canard) est provisoire.
  Régénérer ensuite les PNG d'icônes (voir « Identité visuelle »).
- [ ] **Compléter les informations manquantes** (repérées par « à compléter » / « à définir » sur le site) :
  adresse électronique de contact (`pages/contact.html`, `pages/accessibilite.html`), adresse postale de l'éditeur
  et directrice ou directeur de la publication (`pages/mentions-legales.html`), coordonnées de l'hébergeur.
- [ ] **Adresse définitive du site** : remplacer l'adresse provisoire dans `README.md`, `CLAUDE.md`, `docs/PUBLIER-SUR-LA-FORGE.md`,
  `docs/ACCESSIBILITE.md` et `.gitlab-ci.yml`.
