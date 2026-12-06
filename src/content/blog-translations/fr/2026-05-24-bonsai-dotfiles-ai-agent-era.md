---
title: Des dotfiles bonsaï pour l'ère des AI Agents
summary: Comment je rassemble Nix, mise, chezmoi et la configuration des AI Agents dans mes dotfiles pour entretenir, comme un bonsaï, un environnement de développement qui change vite.
headerAlt: Plante en pot
legacyAnchors:
  'agent-est-le-présupposé-donné-à-lia': 'rassembler-dans-agent-les-présupposés-destinés-à-lia'
---

## Introduction

J'aime beaucoup les dotfiles, cet ensemble de fichiers de configuration pour divers outils placés dans le répertoire personnel.

Plus que de l'affection, c'est devenu quelque chose que je ne peux plus laisser de côté. Autrefois, quelques alias (des raccourcis de commandes du shell) et ma configuration pour l'éditeur de texte Neovim suffisaient largement. Mais récemment, en multipliant les machines, en travaillant sous Linux, en changeant d'AI Agent et en suivant les mises à jour d'outils CLI, de petits décalages ont fini par apparaître entre ce qui est installé d'un environnement à l'autre.

Ce constat se retrouve directement dans les commits récents de mon dépôt `dotfiles`. Le 2026-04-25, j'ai migré vers chezmoi (un outil qui déploie et gère les fichiers de configuration du répertoire personnel) et réorganisé la partie Nix (qui décrit les paquets et l'environnement de manière déclarative). Depuis, en plus de Nix et de mise (un gestionnaire de versions pour les outils de développement), je continue d'ajuster la configuration des AI Agents, les skills (des procédures de travail réutilisables), les evals qui en mesurent la qualité et les hooks exécutés avant et après chaque action.

En passant sans cesse d'une machine et d'un agent à l'autre, les dotfiles sont devenus l'infrastructure quotidienne de mon travail, qui se dégrade vite dès qu'on cesse de s'en occuper. Voici comment j'entretiens cet ensemble, à la manière d'un bonsaï.

## Le problème

Je circule régulièrement entre plusieurs environnements : mon macOS principal, des environnements CLI sous Linux, ainsi que des répertoires distincts pour la recherche et les cours. J'utilise aussi plusieurs AI Agents, dont `codex`, `claude-code`, `copilot`, `cursor-agent`, `devin`, `hermes` et `opencode`. Plus les outils s'accumulent, plus j'ai l'impression de faire le même travail alors que les présupposés de départ diffèrent.

La solution la plus simple consiste à corriger chaque machine et chaque outil sur le moment, mais elle atteint vite ses limites. On finit par ne plus savoir ce qui est installé où ni quel prompt lit chaque agent, tandis qu'un outil qu'on pensait à jour reste ancien sur un autre poste.

Quand seul un humain utilise l'environnement, la mémoire compense quelques écarts. Dès qu'on confie le travail à un AI Agent, sa sortie dépend directement des configurations et des fichiers qu'il trouve sur place. Si l'environnement dérive, les résultats dérivent avec lui.

Pour garder tout cela aligné, j'organise désormais mes dotfiles autour de trois axes :

- Absorber autant que possible les différences d'OS et de machine grâce à Nix, un gestionnaire de paquets déclaratif
- Rassembler les prompts, skills et hooks des AI Agents dans le répertoire `.agent`
- Gérer les outils CLI qui évoluent vite avec mise, un gestionnaire de versions

Pris séparément, chacun de ces points reste classique. Réunis, ils me permettent de repartir sur les mêmes bases en changeant de machine.

## Décider ce que Nix doit aligner

Mes dotfiles distinguent deux profils : `full` pour macOS et `cli` pour Linux. `full` associe nix-darwin (qui gère les réglages système et applications macOS via Nix) et Home Manager (qui gère les outils et configurations au niveau utilisateur) pour couvrir les applications graphiques, les réglages système `defaults` de macOS, les fichiers de configuration, mise et Neovim. Le profil `cli` se concentre sur la ligne de commande et reste pratique sur des systèmes Linux comme Ubuntu.

Vouloir rendre macOS et Linux strictement identiques coince vite sur les applications graphiques et les réglages propres à chaque OS, mais aligner le confort en ligne de commande change déjà beaucoup de choses. Retrouver partout le shell `zsh`, `git` pour le suivi de version, `rg` pour la recherche rapide, `mise` pour gérer les outils, `uv` pour les paquets Python et Neovim réduit nettement le dépaysement quand on passe sur une autre machine.

C'est pourquoi `flake.nix` (qui centralise la configuration et les dépendances Nix) couvre quatre cibles : `aarch64-darwin` et `x86_64-darwin` pour macOS, `aarch64-linux` et `x86_64-linux` pour Linux. Sur macOS, j'utilise nix-darwin avec Home Manager ; sur Linux, uniquement Home Manager.

Je garde en parallèle une frontière nette entre Nix et chezmoi. Ce que je veux figer de façon déclarative, comme `zsh` et Neovim, va dans Nix. Ce qui a sa place naturellement dans le répertoire personnel, comme la configuration du terminal, les fichiers de démarrage bash, la configuration de `mise` ou les modèles locaux, reste géré par chezmoi. Cette répartition évite d'hésiter sur l'endroit où appliquer une modification.

Pour moi, Nix sert à ce qui doit être installé à l'identique partout. Y placer des réglages encore en phase d'essai rend chaque ajustement trop lourd.

## Rassembler dans `.agent` les présupposés destinés à l'IA

Les fichiers liés aux AI CLI agents sont regroupés dans `dotfiles/.agent/` : `AGENTS.md` (le fichier d'instructions commun remis à chaque agent), `apps/` pour les réglages propres à chaque agent, `hooks/` pour les scripts communs exécutés avant et après une tâche, `skills/` pour les agents compatibles Codex et Waza (un outil d'évaluation de skills), ainsi que `evals/` pour tester le comportement de chaque skill.

Quand on utilise des AI Agents, on regarde surtout la qualité du modèle ou la formulation des prompts. Tout cela compte, mais à l'usage répété, la différence se joue souvent sur des détails plus terre-à-terre : un agent dispose des consignes récentes alors qu'un autre lit encore une ancienne version, ou une machine possède un skill indispensable absent sur une autre. Et si les hooks réagissent différemment selon l'outil, une même demande laisse des journaux et des traces de vérification différents.

Ce qui paraît anodin pour un humain change complètement le contexte lisible par un agent, et des présupposés différents produisent des résultats différents.

J'ai donc cessé de déposer prompts et skills directement dans le répertoire de chaque outil pour faire des dotfiles la source de vérité. `dotfiles/.agent/sync.sh` appelle `scripts/setup_agent_files.sh` afin de créer dans le dossier de configuration de chaque outil des liens symboliques (symlinks) pointant vers les fichiers réels. Ainsi, quel que soit le poste ou l'agent, tous lisent exactement les mêmes prompts et skills. Si les AI Agents font partie de l'environnement de développement, les présupposés qu'on leur fournit doivent aussi être versionnés.

## Suivre les changements rapides avec mise

Les outils CLI liés aux agents évoluent très vite, c'est pourquoi j'ajoute mise à Nix et `.agent`. Des outils comme `codex`, `claude-code`, `opencode`, `cursor-agent` ou `devin` changent vite dès qu'on les laisse de côté. Le gestionnaire de paquets du système ne suit pas ce rythme, et les réinstaller à la main fait vite oublier les mises à jour.

Je confie donc la gestion des versions des outils de développement et des CLI IA à mise. `config/mise/config.toml` regroupe des outils classiques comme `bun`, `node`, `go`, `python`, `uv`, `rust` et `chezmoi`, ainsi que des CLI IA : `codex`, `claude-code`, `opencode`, `npm:@github/copilot`, `npm:openclaw`, Hermes Agent installé via `pipx`, `http:devin` et `http:cursor-agent`.

Passer par mise permet de consigner dans un fichier la branche de version suivie pour chaque outil. En gardant ce fichier aligné avec le modèle chezmoi `home/.chezmoitemplates/mise-config.toml`, il correspond directement à la configuration réellement déployée dans le répertoire personnel.

Les tâches de mise à jour sont aussi séparées par périmètre : `mise run nix-update` met à jour ce que gère Nix, `mise run mise-update` met à jour ce que gère mise, et `mise run package-update` fait les deux d'un coup. Pour monter une branche majeure comme `node@22`, je modifie d'abord explicitement `config/mise/config.toml`.

Ce rythme me convient bien. Arrêter les mises à jour rend vite l'environnement obsolète, tandis que tout monter sans réfléchir casse ce qui fonctionnait la veille. Les noter dans mise permet au moins de voir chaque changement sous forme de diff.

## Les dotfiles comme bonsaï

Au fond, je trouve que les dotfiles ressemblent à un bonsaï. Même une fois la forme trouvée, on continue de tailler les branches qui dépassent, de changer de pot et d'ajuster peu à peu.

À force de seulement ajouter de nouveaux outils, l'environnement s'encombre vite. Je retire donc de la liste les applications graphiques que je n'utilise plus et je déplace vers Nix ce qui peut quitter Homebrew (le gestionnaire de paquets macOS). Dès que je modifie le prompt d'un agent, je vérifie la synchronisation et les tests. Quand j'intègre un skill externe, je note sa source et son commit figé dans `upstreams.json` et je relis son contenu avant toute mise à jour.

Ces derniers temps, j'ai encore fait plusieurs de ces petits entretiens : résoudre dynamiquement le nom d'utilisateur côté Nix, corriger le réglage `primary user` de nix-darwin, retirer Discord, Cinebench et Bitwarden des applications gérées, et formaliser les règles de journalisation des agents ainsi que l'usage du local wiki.

Prise isolément, chaque modification paraît modeste. Mises bout à bout, elles ajustent peu à peu l'environnement à ma façon actuelle de travailler.

## Conclusion

Plus on confie de tâches aux AI Agents, moins on écrit peut-être de code soi-même, mais l'entretien de l'environnement qui sert de socle gagne en importance.

Concrètement, tout repose sur l'emplacement des prompts lus par l'agent, la version des skills, la cohérence des hooks d'une machine à l'autre, la granularité des mises à jour CLI et la possibilité de revenir en arrière, ainsi que la répartition des rôles entre Nix, mise et chezmoi. Tant que ces points restent flous, la reproductibilité du travail confié à l'IA l'est aussi. Une fois qu'ils sont clairs, les AI Agents deviennent des outils fiables.

Mes dotfiles sont devenus l'endroit où j'entretiens ensemble les paquets Nix sur plusieurs machines, les outils mise, les fichiers chezmoi ainsi que les prompts, skills, hooks et evals de mes AI Agents. Y revenir de temps en temps, retirer ce qui ne correspond plus à mes habitudes et ajouter ce qui est devenu utile : c'est cet entretien ordinaire que je compte poursuivre.
