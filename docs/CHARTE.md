# Charte graphique LabERUN76

Une seule source pour tout le site : **`charte/charte.css`** (apparence) et **`charte/charte.js`** (réglages d'affichage,
thème, panneau « Affichage », étapes repliables, export Word). L'accueil, les pages (`pages/`) et chaque outil (`outils/`)
chargent ces deux fichiers. Le **guide visuel** `charte/index.html` montre tout en direct (couleurs avec leur contraste,
tailles de texte, espacements, composants) en clair, en sombre et en contraste renforcé.

> Règle d'or : **jamais de couleur, de taille ou d'arrondi en dur.** On écrit `var(--primary)`, `var(--t-s)`, `var(--r-l)`.
> Pour changer l'apparence du site, on change **un jeton** dans la section 2 de `charte.css`.

## 1. Identité

| Élément | Règle |
|---|---|
| Nom | « LabERUN » en bleu canard (`--primary`), « 76 » en orange (`--accent`) |
| Logo | `charte/icones/icon.svg` : carré bleu canard, « 76 » blanc, bulle et trait orange (**provisoire**, à refaire) |
| Police | Atkinson Hyperlegible 400 et 700 (licence OFL), conçue pour la lisibilité ; le zéro barré est voulu |
| Filet | trait bleu canard → orange de 3 px, **tout en haut** de chaque page (`<div class="filet">`) |
| À éviter | bleu-blanc-rouge et police Marianne (identité de l'État) |

## 2. Couleurs (des rôles, pas des teintes)

| Jeton | Clair | Sombre | Rôle |
|---|---|---|---|
| `--primary` | `#0b5a73` | `#7cc4d9` | titres, liens, boutons, en-têtes de tableau |
| `--accent` | `#c2410c` | `#ff8a5c` | mot mis en avant, « 76 », bouton principal d'un outil (`.btn-accent`) |
| `--danger` | `#b42318` | `#ff8a80` | **uniquement** erreurs, absences, suppressions |
| `--green` | `#18753c` | `#3fcf7a` | réussite, présent, validé |
| `--orange` | `#a94700` | `#ff914d` | avertissement, information à compléter |
| `--text`, `--muted` | | | texte, texte secondaire |
| `--bg`, `--surface`, `--surface-2`, `--surface-alpha`, `--border` | | | fond de page, cartes, zones secondaires, verre dépoli, bordures |
| `--on-accent` | blanc | `#141a24` | texte posé sur `--primary` ou `--accent` |

Chaque couleur a sa version douce `-soft` pour les fonds (`--primary-soft`, `--accent-soft`…).
Tous les textes passent le **contraste AA (4,5:1)** dans les trois modes : le guide visuel le vérifie en direct.

## 3. Échelles fixes

| Famille | Jetons |
|---|---|
| Texte | `--t-xs` .78 · `--t-s` .88 · `--t-m` 1 · `--t-l` 1.2 · `--t-xl` 1.5 rem ; titres fluides `--t-titre` (pages, outils) et `--t-titre-accueil` |
| Espacements | `--e-1` .25 · `--e-2` .5 · `--e-3` .75 · `--e-4` 1 · `--e-5` 1.5 · `--e-6` 2 · `--e-7` 3 rem |
| Arrondis | `--r-s` .5 · `--r-m` .75 · `--r-l` 1 · `--r-xl` 1.25 rem · `--r-pill` (pilule) |
| Ombres | `--o-1` cartes et champs · `--o-2` survol · `--o-3` boîtes de dialogue |
| Tailles | `--cible` 2.75 rem (zone tactile de 44 px minimum) · `--largeur` contenu · `--largeur-entete` en-tête et pied |

Une page peut changer `--largeur` (largeur de son contenu), jamais les autres jetons.

## 4. Structure commune d'une page

```html
<body>
<div class="filet" aria-hidden="true"></div>            ← toujours en premier
<a class="skip" href="#contenu">Aller au contenu</a>
<header class="site-header">                             ← barre de marque seule, identique partout
  <div class="container brandbar">
    <a class="brand" href="…/index.html">← logo + LabERUN76</a>
    <div class="actions"><button id="theme-toggle">…</button></div>   ← charte.js ajoute « Affichage »
  </div>
</header>
<main class="container" id="contenu" tabindex="-1">
  <div class="titre-page"><h1>Mot <span class="accent">mis en avant</span></h1><p>Sous-titre</p></div>
  …
</main>
<footer class="footer">…bandeau .pied-liens…</footer>
```

- **Accueil** : même en-tête (transparent grâce à `<body class="accueil">`), suivi du grand titre animé `.hero`.
- **Point de départ d'un outil** : copier `outils/_modele/` (liens en `../../`). Pour une page de `pages/`, les liens sont en `../`.
- **Pied de page** : Plan du site, Mentions légales, Contact, Accessibilité : non conforme, Paramètres d'accessibilité ;
  lien de la page courante en `aria-current="page"`.

## 5. Composants

`.card`, `.step` (étape repliable), `.form-row`, `.toggle-wrap`, `.btn` / `.btn-ghost` / `.btn-accent` / `.btn-block` /
`.btn-remove` / `.btn-row`, `.table-wrap` + `.table`, `.alert-info` / `-warning` / `-error`, `.hint`, `.a-definir`, `.prose`.
En JavaScript : `Outil.esc`, `Outil.telecharger`, `Outil.word` (export .docx sans dépendance).
Événements : `charte:affichage` (un réglage a changé), `charte:pret` (le panneau est créé ; un bloc propre à la page
peut aller dans `[data-panneau-extra]`).

## 6. Accessibilité (rappel)

Contraste AA, zones tactiles de 44 px, focus visible, `aria-label` sur les boutons-icônes, pas de `onclick="…"`,
respect de `prefers-reduced-motion` et du réglage « Animations réduites ». Liste complète : [ACCESSIBILITE.md](ACCESSIBILITE.md).

## 7. Modifier la charte

1. Changer le jeton dans `charte/charte.css` (section 2), en clair **et** en sombre.
2. Ouvrir `charte/index.html` : vérifier les contrastes en clair, sombre et contraste renforcé.
3. Vérifier l'accueil, les pages et **chaque outil** (la charte les change tous), puis `npm run generer`.
