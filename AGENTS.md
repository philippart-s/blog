# Blog de Stéphane Philippart

Blog personnel (articles techniques en français, traductions en anglais, conférences données), généré avec Quarkus Roq et publié sur GitHub Pages sous le chemin `/blog/`.
Repo : <https://github.com/philippart-s/blog> (lien des formules de fin d'article).

## Stack

- Roq 2.1.6 (`quarkus-roq`), Quarkus 3.35.1, Maven wrapper.
- Java : `maven.compiler.release` à 21, mais le `maven-compiler-plugin` force `source`/`target` à 25.
- Thème : `quarkus-roq-theme-default`. Plugins : `tagging`, `lunr` (recherche).
- Coloration syntaxique : `highlight.js` et `highlightjs-line-numbers.js` via mvnpm.
- Devcontainer : `.devcontainer/devcontainer.json` (image `wilda/java-devcontainer`).

## Commandes

- Dev : `./mvnw quarkus:dev`, site sur <http://localhost:8080/blog/>.
- Génération statique et vérification : voir le skill `roq`. Le CLI `roq` n'est pas utilisé dans ce repo, passer par le Maven wrapper.
- Déploiement : automatique à chaque push sur `master` (`.github/workflows/deploy.yml`, action `quarkiverse/quarkus-roq@v1`, puis GitHub Pages). Rien à lancer à la main.

## Configuration

`src/main/resources/application.properties` :
- `quarkus.http.root-path=blog/` : tous les liens internes passent par `{site.url}`.
- Collections :
  - `posts`, layout `post` ;
  - `translations`, layout `post`, articles datés dans le futur visibles (`future=true`) ;
  - `conferences`, layout `conference`, générée depuis `data/conferences.yml` (une page par entrée, identifiant `talksUrl`).
- En dev, les articles datés dans le futur sont visibles (`%dev.site.future=true`).
- Syntaxe Qute **standard** (pas de `alt-expr-syntax`) : les accolades du contenu doivent être échappées, voir le skill `roq`.

## Contenus

- Articles (français) : `content/posts/<année>/<AAAA-MM-JJ>-<slug>/index.md`.
- Traductions (anglais) : `content/translations/<AAAA-MM-JJ>-<slug>-en/index.md`, même date et même slug que l'article d'origine.
- Médias (couverture, images, vidéos) à côté de l'`index.md`, et **copiés** dans le dossier de la traduction.
- Couverture : `cover.<ext>` (`png`, `jpeg`, `webp`…). Le nom dans `image:` doit correspondre exactement au fichier.
- Vidéos : fichiers `.mov`, insérés ainsi (classe définie dans `web/app.css`) :
  ```html
  <video controls class="video-centered">
    <source src="nom.mov" type="video/quicktime">
  </video>
  ```
- Pages fixes : `content/index.html`, `about.md`, `conferences.md`, `talks.md`, `404.html`, `rss.xml`, `search-index.json`.

## Front matter des articles

```yaml
---
title: "Titre, emojis bienvenus"
description: "Une phrase (souvent une citation de film signée ©Personnage)"
link: /AAAA-MM-JJ-slug
image: cover.png
tags:
  - Java
  - IA
author: wildagsx
---
```

- `link` : `/` + nom du dossier ; pour une traduction, le même suivi de `-en`.
- `author` : toujours `wildagsx`.
- `figCaption` : facultatif, crédit de l'image de couverture.
- Traduction : titre et tags traduits (`IA` devient `AI`), même `description`, même `image`.
- Liens croisés, juste après le front matter :
  - dans l'article français :
    `🏴󠁧󠁢󠁥󠁮󠁧󠁿 You can find the English version of this article [here]({site.url}AAAA-MM-JJ-slug-en) 🏴󠁧󠁢󠁥󠁮󠁧󠁿.`
  - dans la traduction :
    `🇫🇷 Vous trouverez la version française de cet article [ici]({site.url}AAAA-MM-JJ-slug) 🇫🇷.`
- Liens vers un autre article du blog : `/blog/<link>` (par exemple `/blog/2026-11-16-java-and-ai-part5`).

## Données

- `data/conferences.yml` : tableau des conférences, **la plus récente en tête**. Chaque entrée :
  - `title` (`🎤 Talks donnés à <Nom> 🎤`), `link` (`/talks/<talksUrl>/`), `description`, `image` (`conferences/<talksUrl>.png`), `author: wilda`, `year`, `date` (`'AAAA-MM-JJ'`), `name`, `postDate`, `talksUrl` (`<nom>-<année>`), `displayDate` (`3 décembre 2026`), `excerpt`, `categories: Conférences` ;
  - `talks` : liste de `title`, `id`, `location` (`Ville (🇫🇷)`), `language`, `date`, `time`, `duration`, `pitch` (bloc `|`), `source`, `slides`, `replay` (vides si inconnus).
- `data/authors.yml` : profil affiché par le thème (clé `roqqy`).
- `data/menu.yml` : menu latéral.
- Images des conférences : `public/images/conferences/`.

## Code et templates propres au site

- `src/main/java/fr/wilda/blog/processor/ConferencesProcessor.java` : bean `myConfs` (vues transverses sur `data/conferences.yml`, utilisées par `content/conferences.md` et `content/talks.md`).
- `src/main/java/fr/wilda/blog/data/filters/Filters.java` : extension Qute `addBr` (retours à la ligne des pitchs).
- `templates/layouts/conference.html` : page d'une conférence ; `templates/layouts/roq-default/` : surcharges du thème ; `templates/fm/rss.html` : flux RSS.
- Styles : `web/app.css` (classes utilitaires comme `video-centered`) ; `src/main/resources/web/_custom.css` (palette du site et couleurs de la coloration syntaxique) ; `src/main/resources/web/app/main.js` (highlight.js).
- `scripts/JekyllToRoq.java` : script de migration depuis Jekyll, historique.

## Procédures

**Ajouter une conférence**
1. Ajouter l'entrée en tête de `data/conferences.yml` (schéma ci-dessus) ; pour un talk déjà donné, reprendre son `id`, son pitch et son `source` d'une conférence précédente.
2. Déposer le logo ou la bannière dans `public/images/conferences/<talksUrl>.png`.
3. Si le talk est nouveau (nouvel `id`), ajouter sa section dans `content/talks.md`, sur le modèle des autres (`cdi:myConfs.getByIds("<id>")`).
4. Commit : `conf: 🎤 <Nom> <année>`.

**Publier la traduction d'un article** : créer le dossier de traduction, copier les médias, ajouter les deux liens croisés (voir « Front matter »).

## Git

- Branche par défaut et déployée : `master`. Ne jamais travailler directement dessus : une branche par changement, puis une PR.
- Messages : `type: emoji sujet`, le numéro de PR étant ajouté au merge. Types utilisés :
  - `blog: 📝 …` pour un article ou une traduction ;
  - `conf: 🎤 …` pour une conférence, `conf: 📽️ …` pour un replay ;
  - `fix: 🐛 …`, `feat: …` pour le site lui-même.
- Ne jamais committer ni pousser sans accord explicite.

## Skills à utiliser

- Toute modification de contenu, de template, de données ou de configuration : `roq`.
- Rédiger, relire ou traduire un article : `blog-post` (avec `roq`).
- Modifier du Java (`src/main/java`, `scripts/`) : `java-dev`.
- Évolution non triviale du thème, des templates ou du code : `methodical-dev`.
