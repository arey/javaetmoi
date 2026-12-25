# Java & Moi — Blog Hugo

Blog personnel [javaetmoi.com](https://javaetmoi.com) d'Antoine Rey, migré de WordPress vers [Hugo](https://gohugo.io/) avec le thème [Hugo Clarity](https://github.com/chipzoller/hugo-clarity).

## Prérequis

- [Hugo Extended](https://gohugo.io/installation/) ≥ 0.160
- [Dart Sass](https://sass-lang.com/dart-sass/) (requis par Hugo Clarity depuis la migration Dart Sass : `brew install dart-sass`)
- Git (avec support des submodules)

```bash
# Cloner avec le submodule du thème
git clone --recurse-submodules <repo-url>

# Ou, après un clone sans --recurse-submodules
git submodule update --init --recursive
```

## Commandes

```bash
# Serveur de développement (live reload sur http://localhost:1313)
hugo serve

# Build de production (sortie dans public/)
hugo

# Build avec affichage des erreurs uniquement
hugo --logLevel error
```

La validation se fait via `hugo --logLevel error` : exit code 0 et aucune ligne `ERROR`.

## Structure du projet

```
config/_default/        Configuration Hugo (hugo.toml, params.toml, markup.toml, menus/)
content/
  posts/                Articles de blog (fichiers .md plats)
  pages/                Pages statiques (about, spring) en leaf bundles
data/
  comments.yaml         Commentaires WordPress exportés
  library.yaml          Données bibliothèque
static/wp-content/      Images des articles (chemins WordPress conservés)
layouts/                Overrides et templates custom (voir ci-dessous)
assets/sass/            Overrides SASS du thème
themes/hugo-clarity/    Thème (git submodule)
nginx.conf              Redirections legacy WordPress (?p=ID → slug)
```

---

## Mise à jour du thème Hugo Clarity

Le thème est installé en **git submodule**. Tes personnalisations sont toutes dans le projet racine et ne sont **jamais** écrasées par une mise à jour du thème.

### 1. Inspecter les changements amont

```bash
# Voir les commits disponibles sur le thème
git -C themes/hugo-clarity fetch
git -C themes/hugo-clarity log HEAD..origin/master --oneline
```

### 2. Vérifier l'impact sur les overrides locaux

Avant de mettre à jour, vérifier si Clarity a modifié les partials qu'on surcharge :

```bash
git -C themes/hugo-clarity diff HEAD origin/master -- \
  layouts/_default/single.html \
  layouts/partials/header.html \
  layouts/partials/sidebar.html \
  layouts/partials/footer.html \
  layouts/partials/head.html \
  layouts/partials/opengraph.html \
  layouts/partials/favicon.html \
  layouts/partials/analytics.html \
  layouts/partials/figure.html \
  layouts/partials/scripts/index.html \
  layouts/partials/search/scripts.html
```

Si un de ces fichiers a changé, **fusionner manuellement** les modifications de Clarity avec nos ajouts (voir section [Overrides locaux](#overrides-locaux) ci-dessous).

### 3. Appliquer la mise à jour

```bash
git submodule update --remote themes/hugo-clarity

# Vérifier que le build est toujours clean
hugo --logLevel error

# Committer la montée de version
git add themes/hugo-clarity
git commit -m "chore: upgrade hugo-clarity theme to $(git -C themes/hugo-clarity rev-parse --short HEAD)"
```

---

## Traduire un article en anglais

Le français reste la langue par défaut, à la racine du site. L'anglais est servi sous `/en/` (`config/_default/languages.toml`).

1. Créer `index.en.md` à côté de `index.md` (les images du bundle sont partagées).
2. Renseigner `url:` **sans `/` initial** (ex. `url: 2025/07/my-slug/`) : Hugo ajoute alors le préfixe `/en/`. Avec un `/` initial, une URL identique à celle de l'article français écrase la page française, sans erreur de build.

La bascule sous le titre, celle de la barre de navigation et les balises `hreflang` sont générés automatiquement.

---

## Overrides locaux du thème

Hugo résout les templates dans cet ordre de priorité : **projet > thème**. Tous les fichiers ci-dessous surchargent leur équivalent dans `themes/hugo-clarity/` sans modifier le thème.

| Fichier projet | Surcharge | Raison |
|---|---|---|
| `layouts/partials/header.html` | `themes/.../header.html` | Bannière HTML/CSS au-dessus de la nav (typographie Metropolis nette en Retina + illustrations WebP 2× mug `</>` et Duke avec dimensions anti-CLS ; aligné sur `.Language.Label` de [#539](https://github.com/chipzoller/hugo-clarity/pull/539)) |
| `layouts/partials/sidebar.html` | `themes/.../sidebar.html` | Widgets Devoxx + Blogs Java, photo auteur redimensionnée en WebP |
| `layouts/partials/footer.html` | `themes/.../footer.html` | Perf & UI : logo Duke transparent clair/sombre (`footer-duke.png` / `footer-duke-dark.png`) redimensionné en WebP (`70×70`), dimensions `35×35` et `loading="lazy"` |
| `layouts/_default/single.html` | `themes/.../single.html` | TOC déplacé en sidebar |
| `layouts/_default/_markup/render-link.html` | *(nouveau — candidat PR upstream)* | A11y & Agentic Browsing : place `<a>` à l'intérieur de `<figure>` sur les images liées (`[![alt](img)](url)`) pour éviter la création d'un lien `<a>` vide `0×0` par le parseur HTML5 (`link-name` et `agent-accessibility-tree`) |
| `layouts/partials/figure.html` | `themes/.../figure.html` | Perf & CLS : variantes WebP responsives (`srcset`), image à la une en `eager`/`fetchpriority=high` (l'extraction des dimensions SVG est désormais intégrée dans le thème via [#535](https://github.com/chipzoller/hugo-clarity/pull/535)) |
| `layouts/partials/head.html` | `themes/.../head.html` | Perf & SEO : suppression du preload du bundle JS, `<title>` enrichi sur l'accueil, `noindex` sur `404.html`/taxonomies et suppression de `rel="canonical"` sur les pages `noindex` (le déblocage du zoom mobile `viewport` est intégré dans le thème via [#537](https://github.com/chipzoller/hugo-clarity/pull/537)) |
| `layouts/partials/opengraph.html` | `themes/.../opengraph.html` | SEO & Open Graph : correction du bug `author` (`:=` → `=` + support map), `plainify` sur `description`/JSON-LD, descriptions de repli sur catégories/listes/404, résolution fiable des images OG (bundles + `static/`, exclusion SVG, `og:image:width`/`height`/`alt`), JSON-LD `https://schema.org` (`WebSite`/`Person`, `ProfilePage`, `BlogPosting`, `BreadcrumbList`) |
| `layouts/partials/favicon.html` | `themes/.../favicon.html` | SEO & PWA : favicons mug `</>` transparent (`favicon.ico`, `16×16`, `32×32`, `192×192`) et `apple-touch-icon` Duke (`180×180`) |
| `static/icons/site.webmanifest` | `themes/.../site.webmanifest` | PWA : `name`/`short_name` (`Java & Moi`) et icônes Duke (`192×192`, `256×256`, `512×512`, `any maskable`) |
| `layouts/robots.txt` | *(nouveau)* | SEO : déclaration explicite de `Sitemap: https://javaetmoi.com/sitemap.xml` |
| `layouts/index.llms.txt` | *(nouveau)* | SEO / AI : génération dynamique de `/llms.txt` (format [llmstxt.org](https://llmstxt.org/)) via le format de sortie `LLMS` |
| `layouts/partials/analytics.html` | `themes/.../analytics.html` | Analytics : ajout du support GoatCounter (`params.goatcounter`, sans cookies, script léger en `async`) |
| `layouts/partials/scripts/index.html`, `layouts/partials/search/scripts.html` | `themes/.../scripts/index.html`, `themes/.../search/scripts.html` | Perf : scripts en `defer` |
| `layouts/partials/hooks/head-end.html` | *(hook vide du thème)* | Mode sombre appliqué en inline (le JS est différé) + preload des polices |
| `layouts/partials/func/staticImage.html` | *(nouveau)* | Charge une image de `static/` comme ressource Hugo (dimensions, resize WebP) |
| `assets/sass/_custom.sass` | `themes/.../sass/_custom.sass` | Styles bannière + nav sticky, footer compact avec logo clair/sombre, listes dans les extraits, TOC en sidebar, `content-visibility: auto` (le contraste WCAG AA et le soulignement des liens sont intégrés dans le thème via [#537](https://github.com/chipzoller/hugo-clarity/pull/537)) |
| `layouts/rss.xml` | `themes/.../rss.xml` | Feed servi en `/feed.xml` (compat. WordPress) |
| `layouts/partials/translation-link.html` | *(nouveau)* | Bascule de langue en tête des métadonnées de l'article, avec Duke en curseur (`static/images/duke-avatar.webp`) ; absente si l'article n'est pas traduit et sur les pages statiques |
| `layouts/partials/nav-language.html` | *(nouveau)* | Bascule de langue compacte dans la barre de navigation ; masquée sur les articles traduits, qui ont déjà celle du titre |
| `i18n/fr.toml`, `i18n/en.toml` | *(complètent ceux du thème)* | Textes propres au blog (sidebar, descriptions SEO, titre d'accueil) |
| `layouts/shortcodes/` | *(shortcodes custom)* | gallery, catlist, audio, googlemaps, parallaxblur |

### Fichiers SASS officiellement supportés pour l'override

Clarity documente deux points d'extension SASS à créer à la racine du projet :

- **`assets/sass/_custom.sass`** — styles additionnels et overrides généraux
- **`assets/sass/_override.sass`** — override des variables CSS du thème (`$theme`, couleurs, etc.)

Ces deux fichiers sont fusionnés automatiquement par Hugo dans le pipeline SASS.

---

## Mise à jour de Hugo

```bash
# macOS avec Homebrew
brew upgrade hugo

# Vérifier la version
hugo version

# Valider le build après upgrade
hugo --logLevel error
```

> ⚠️ Hugo Extended est requis (compilation SASS). La version standard ne suffit pas.
