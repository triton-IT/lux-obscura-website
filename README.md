# Lux Obscura — site

Site public de **Lux Obscura**, logiciel de montage vidéo local édité par Ars
Aeterna.

C’est une page de **présentation produit**, pas une documentation : elle reprend
le ton simple et direct du site `ars-aeterna-website` — phrases courtes, pas de
discours commercial, ce qui est là est dit, ce qui manque aussi. Les capacités
citées sont vérifiées dans le dépôt `lux-obscura` ; les limites et l’état de
version (0.1.0, distribution sur demande) sont publiés tels quels.

## Aperçu local

Aucun build, aucune dépendance, aucun appel réseau à l’exécution.

```sh
cd lux-obscura-website
python3 -m http.server 4173
# http://127.0.0.1:4173/
```

Un serveur local est recommandé pour prévisualiser le site dans les mêmes
conditions qu’en ligne.

Le formulaire de contact n’a pas de backend : il ouvre le logiciel de messagerie
du visiteur avec un courriel prérempli. Le visiteur confirme l’envoi ; aucune
donnée n’est stockée sur le site.

## Structure

```
.
├── index.html                 # page unique : héros, intention, ce que Lux fait, ce qu’il ne fait pas, essayer, contact
├── confidentialite.html
├── mentions-legales.html
├── 404.html
├── assets/
│   ├── site.css               # tokens + mise en page + plaque de montage
│   ├── site.js                # navigation, révélation, contact, année
│   ├── lux-obscura.png        # icône officielle de l’application
│   ├── favicon.svg            # favicon officiel de l’application
│   ├── fonts/                 # Ars Aeterna (SIL OFL) + licence
│   └── lettrines/             # lettrines A–Z (SVG enluminé + sobre) et CSS
├── .github/workflows/pages.yml
├── robots.txt
└── README.md
```

## Ton et composition

- **Héros** : le nom du produit, une phrase de promesse (« Le montage vidéo, sans
  détour »), le schéma de la vue Montage et trois repères : pour qui, quel
  territoire, quelle approche. Le fil d’Ariane et le pied de page renvoient au
  site Ars Aeterna.
- **L’intention** : « Un logiciel de montage. Pas un couteau suisse. » Trois
  paragraphes sur les terrains choisis (parole, multicam, formats courts), le
  local d’abord et l’assistance qui propose sans décider.
- **Ce que Lux fait** : huit cartes courtes — Monter, Monter par le texte,
  Multicam, Color, Audio, Générer un plan, Livrer, Garder le fil — avec des
  étiquettes sobres, sans listes de réglages.
- **Ce que Lux ne fait pas** : huit limites assumées, en une phrase chacune.
- **Essayer** : version 0.1.0, distribution sur demande pour Windows 11 x64 et
  macOS arm64, sans compte ni abonnement.
- **Contact** : formulaire ouvrant la messagerie du visiteur, adresse
  `bonjour@ars-aeterna.studio`.

## Contenu et sources

Les textes s’appuient sur la documentation du dépôt `lux-obscura` :

- `docs/product-decisions.md` : positionnement (parole, multicam, contenus
  courts), plateformes, hors-périmètre V1 et décisions actées ;
- `docs/parcours-et-capacites.md` : parcours, contrat projet, import, proxys,
  sortie, limites opérationnelles et échange ;
- `README.md` : vues, montage, titres, transcript, script, captions et MCP local ;
- `docs/dev/div-05-validation.md` : parcours multicam (synchronisation, viewer
  multi-angles, commutation, export) ;
- `docs/dev/ai-generation.md` : fournisseurs, consentement, plafonds, file,
  provenance et limites de la génération de plans ;
- `docs/transcription-models.md` : modèles locaux, empreintes SHA-256 et absence
  d’appel réseau pendant l’analyse.

Le schéma du héros est une illustration de la vue Montage (programme, timeline,
pistes, sous-titres), pas une capture d’écran ; il est légendé comme tel.

## Identité

Le thème reprend celui des sites `ars-aeterna-website` et
`via-infinita-website`, et du dépôt `ars-aeterna-design-system` :

- fond anthracite `#090b0f` / `#15181d` ;
- or champagne `#f5e8bd`, or profond `#d7b06a` ;
- gris chauds pour le texte secondaire ;
- angles nets, filets fins, ombres sobres ;
- `Ars Aeterna` (Capitalis 0.7) pour tous les textes, titres, étiquettes et données ;
- titres composés en capitales Capitalis (esprit inscrit romain), minuscules humanistes réservées au texte courant ;
- lettrines sobres pour l’ouverture du texte ;
- plaques techniques, grandes compositions typographiques, or réservé aux
  accents et aux états.

Le favicon et l’icône produit sont les fichiers officiels de l’application
(`frontend/public/favicon.svg`, `src-tauri/icons/icon.png`), repris tels quels
depuis le dépôt `lux-obscura`. L’icône accompagne le wordmark dans l’en-tête et
le pied de page, sert de `apple-touch-icon` et illustre la section « Essayer ».

## À personnaliser avant publication

- Adresse de contact : `bonjour@ars-aeterna.studio` (présente dans `index.html`,
  le formulaire et les pages légales).
- Accès à la version de test : remplacer les liens de la section `#essayer` par
  les URLs réelles lorsqu’elles existent, et ajuster le texte « distribution sur
  demande ».
- Mentions légales : hébergeur, immatriculation, responsable de publication.
- Domaine et URLs canoniques / Open Graph.
- Réseaux sociaux éventuels (aucun lien n’est présent aujourd’hui).

## Déploiement

Le workflow `.github/workflows/pages.yml` publie le contenu du dépôt sur GitHub
Pages à chaque poussée sur `main` (ou manuellement via `workflow_dispatch`).

Site en ligne : <https://triton-it.github.io/lux-obscura-website/>

## Accessibilité et qualité

- Structure sémantique, lien d’évitement, focus visible, navigation clavier.
- Contrastes alignés sur la charte (texte courant sur fond sombre).
- `prefers-reduced-motion` respecté : révélation et animations désactivées.
- Aucun cookie, aucun traceur, aucune ressource tierce.
- Le contenu reste visible sans JavaScript (les animations sont additives).

## Licence des polices

La police du site est **Ars Aeterna** (Capitalis 0.7), distribuée sous SIL Open Font License 1.1. Les fichiers embarqués sont `assets/fonts/ars-aeterna-regular.woff2` (texte) et `assets/fonts/ars-aeterna-semibold.woff2` (titres, graisses 500–700), la licence dans `assets/fonts/OFL.txt`.

Les lettrines sont des SVG originaux dérivés des capitales Capitalis ; la feuille de style `assets/lettrines/lettrines.css` fournit les classes `.lettrine`, `.lettrine--a` … `--z` et la variante `.lettrine--sobre`.
