---
title: J'ai presque entièrement confié à l'IA la migration de Next.js vers Astro
summary: Le récit de la migration de ce site de Next.js vers Astro, presque entièrement confiée à Codex, de l'implémentation à la vérification.
headerAlt: Un écran affichant du code
legacyAnchors:
  'chiffres': 'les-chiffres-avant-et-après'
  'prendre-un-baseline-dabord': 'prendre-une-baseline-dabord'
---

## Introduction

J'ai migré ce site de Next.js vers Astro.

Le site se limite à un blog, une page de liens, une liste de publications, un changement de langue et un mode sombre : en pratique, c'est presque un site statique. Pourtant, je traînais l'App Router de Next.js, l'export statique, l'optimisation d'images et toute la configuration pour Cloudflare Pages, ce qui paraissait surdimensionné pour cette taille de site. Tout fonctionnait, mais l'ensemble embarquait plus de mécanique que nécessaire.

Plutôt que de tout réécrire petit à petit moi-même, j'ai presque tout confié à Codex d'un bloc : l'implémentation, les mesures avant et après migration, les tests, les corrections après échec et la prise en compte des retours du reviewer. Le titre parle de délégation quasi complète, mais mon rôle a consisté à préciser en détail ce qui ne devait surtout pas casser et à m'assurer que tout aille jusqu'au bout.

## Ce que je voulais changer

La majorité des pages de ce site sont figées au moment du build, sans authentification ni besoin réel d'assembler les pages dynamiquement côté serveur. L'interface utilise des composants React, mais il est inutile de faire tourner du JavaScript côté navigateur en permanence sur toute la page. Une architecture pensée d'emblée pour le statique simplifie les choses.

Avec Astro, les pages se rangent dans `src/pages/**` et Astro gère le layout commun. Le site sort en HTML statique, tout en intégrant comme éléments indépendants les seuls composants React qui ont besoin d'interactions côté navigateur, comme un clic. Astro appelle ce mécanisme des islands, et ce découpage collait bien au site.

Reste qu'une migration de framework ne se résume pas à conserver l'apparence. Les URL, le SEO, les métadonnées OGP, le sitemap, le flux RSS, la configuration Cloudflare Pages, l'accessibilité, le sélecteur de langue et le changement de thème sont autant de points faciles à oublier.

## Comment j'ai demandé à Codex

Je ne me suis pas contenté de dire à Codex de « migrer vers Astro ». Je lui ai donné dès le départ l'ensemble des exigences suivantes :

- Préserver l'apparence existante, les URL, le SEO, l'accessibilité et le déploiement sur Cloudflare Pages
- Comparer le temps de build, la taille des fichiers générés et les scores Lighthouse avant et après migration
- Faire passer le lint, le contrôle de types, Vitest, les tests E2E et une vérification sur un environnement de preview
- Faire relire le diff final par un autre reviewer en lecture seule, sans modifier le code

Quand on confie une migration à une IA, donner uniquement une piste d'implémentation ne suffit pas pour être serein. Les pages peuvent très bien s'afficher alors que le sitemap est cassé, que des balises meta OGP manquent ou que les en-têtes de cache Cloudflare pointent encore vers d'anciens chemins. J'ai donc fixé les critères d'acceptation avant les détails d'implémentation.

## Prendre une baseline d'abord

Avant de commencer la migration, j'ai demandé à Codex de mesurer la version Next.js existante pour disposer d'une baseline (une référence chiffrée de départ). Les mesures portaient sur `bun run build`, la taille des fichiers générés, le poids des principales pages HTML, le lint, Vitest, les tests E2E Playwright ainsi que les résultats Lighthouse sur mobile et ordinateur.

L'étape est peu spectaculaire, mais avec le recul c'est peut-être celle qui a été la plus utile. Migrer revient à remplacer quelque chose qui fonctionne déjà : sans point de comparaison, impossible de savoir si le résultat s'améliore vraiment, s'il casse un détail en silence ou s'il fonctionne par hasard. Comme le temps de build et la taille de sortie ont nettement baissé, prendre cette baseline en amont valait la peine.

## Ce qui a changé

L'App Router Next.js dans `src/app/**` a disparu au profit des pages Astro dans `src/pages/**`. Le layout commun a migré vers `BaseLayout.astro`, et les composants React existants ne restent que là où une interaction est nécessaire, sous forme d'islands Astro. Les composants d'interface ont été conservés autant que possible ; seule la frontière avec le framework a été remplacée.

De petits wrappers locaux remplacent `next/link`, `next/image` et `next/navigation`. J'ai aussi retiré `next-themes` (pour le changement de thème) et `nuqs` (une bibliothèque qui gère les paramètres de requête URL comme état), pour ne garder en local que le strict nécessaire. Le flux RSS, le sitemap, `robots`, les métadonnées, l'OGP et le JSON-LD sont désormais générés côté Astro, et le workflow Cloudflare Pages s'appuie sur le build Astro.

Pris un par un, ces changements sont simples ; retirer les dépendances au framework précédent a surtout consisté en ce type de remplacements.

## Là où ça a coincé

Le principal blocage a été l'hydratation (hydration), c'est-à-dire l'étape qui relie le JavaScript côté navigateur au HTML statique pour rendre les contrôles interactifs. Des composants qui tournaient tout seuls côté client sous Next.js restent inertes dans Astro sans directive explicite comme `client:load` pour s'activer au chargement. Les premiers tests E2E ont donc échoué d'emblée.

Tous les problèmes relevés étaient du genre qu'on manque facilement en parcourant le site à l'œil nu :

- L'état actif du sélecteur de langue était décalé sur les pages anglaises
- Le bouton de changement de thème restait bloqué en placeholder
- Le filtre de la page Publications ne répondait pas
- En ouvrant un article de blog depuis une page anglaise, la date restait formatée en japonais

En lisant les logs d'échec E2E, Codex a corrigé chaque point l'un après l'autre : transmettre le pathname courant depuis Astro vers le Header, placer le theme provider à l'intérieur de l'island Header et hydrater la page Publications elle-même. La démarche ressemblait à ce que j'aurais fait à la main, mais la boucle allait beaucoup plus vite : lire les logs, formuler une hypothèse, corriger et relancer les tests.

## Ce que le reviewer a trouvé

Une fois le site fonctionnel, j'ai demandé à un reviewer distinct en lecture seule d'examiner le diff, ce qui a fait ressortir plusieurs oublis. Le sitemap contenait encore des URL de détail de publications qui n'existent pas, des balises meta OGP comme `article:published_time` manquaient sur les articles de blog, et les en-têtes Cloudflare visaient toujours `/_next/static/*` au lieu de `/_astro/*`.

Ces défauts passent facilement inaperçus en naviguant normalement : les pages s'affichent et les liens marchent, alors que le SEO et les détails de déploiement sont cassés.

Suite à ces remarques, Codex a corrigé le sitemap, les métadonnées d'article, les en-têtes de cache et la gestion du base path, puis a ouvert directement le HTML généré pour vérifier que les balises meta étaient bien présentes. Une IA qui relit son propre code peut garder les mêmes angles morts ; ajouter un regard séparé change la nature des erreurs détectées.

## Les chiffres avant et après

Au final, toutes les vérifications sont passées :

- TypeScript
- lint
- Vitest : 42 files / 152 tests
- Chromium E2E : 50 tests
- Build Storybook
- Build Astro
- Visual smoke tests avec Playwright

Voici la comparaison du temps de build et de la taille de sortie avant et après migration :

| Élément | Next.js | Astro |
| --- | ---: | ---: |
| build time | 26.74s | 3.41s |
| static output | 11M | 5.5M |
| framework cache/output | `.next` 184M | `.astro` 12K |

Le temps de build a été divisé par huit et la taille des fichiers statiques réduite de moitié.

Du côté de Lighthouse, les scores sur ordinateur ont progressé sur toutes les routes mesurées, et presque toutes les routes mobiles se sont aussi améliorées. Le score de performance de la page d'article a reculé d'un point (`72 -> 71`), mais le LCP (temps d'affichage de l'élément principal de la page) est passé de `11040ms` à `8836ms`, et le TBT (temps cumulé pendant lequel la page reste trop chargée pour répondre aux actions) de `65ms` à `28ms`. Pour un site personnel de cette taille, le résultat est largement satisfaisant.

## Conclusion

Ce que je retiens surtout de cette migration, c'est que plus le périmètre confié à l'IA est large, plus les critères de fin doivent être rédigés avec soin. Demander simplement de « migrer vers Astro » suffit sans doute à obtenir des pages qui s'affichent, mais préserver les URL, le SEO, le déploiement, les performances, les tests E2E et la revue demande de poser ces conditions dès le début.

Mon principal travail, côté humain, a été de définir ce qui ne devait pas casser, et je n'ai presque pas écrit de code. Sur un site personnel doté d'un build et de tests fiables, une migration de framework pilotée par l'IA est tout à fait réaliste. En revanche, sans critère clair sur ce que signifie « terminé », on risque vite une migration qui ne tient qu'en apparence.

La prochaine fois que j'entreprendrai ce type de migration, j'ajouterai d'abord des tests snapshot pour les métadonnées SEO et les URL du sitemap. Ce sont précisément les points que le reviewer a rattrapés cette fois-ci, et je veux qu'ils soient protégés automatiquement dès le départ.
