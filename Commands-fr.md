[English](Commands) · [Türkçe](Commands-tr) · [Español](Commands-es) · [Português](Commands-pt) · **Français** · [Deutsch](Commands-de)

Toutes appartiennent à un seul binaire, `knowledge`. `knowledge <verb> --help` explique comment, quand et
pourquoi utiliser chacune d’elles, et n’exécute rien. Toutes les options, avec de vraies sorties :
[docs/verbs.md](https://github.com/atlasatakahraman/knowledge/blob/main/docs/verbs.md).
Cette page est la table des commandes du README ; une modification arrive d’abord dans le dépôt.

| Commande | Quand l’utiliser | Pourquoi |
|---|---|---|
| `find <query>` | vous voulez savoir ce que le vault dit d’un sujet et les MOC n’ont pas suffi ; `--captures`, `--repo` et `--code` cherchent dans les sorties conservées, la documentation des dépôts et les symboles | un seul appel donne la note et le bon passage, sans charger des fichiers entiers dans le contexte |
| `graph <note> [<note>]` | vous voulez savoir comment deux notes sont reliées, ou ce qui utilise un symbole (`--code`) | ~25 ms depuis l’index, sans lire aucun fichier |
| `grep <regex> [<path>]` | vous cherchez du texte dans un checkout ou un dossier ; `--glob`, `--context`, `--count`, `--files` et `--json` règlent la sortie | seuls les fichiers suivis par git sont lus, donc ni `target/` ni `node_modules/` ; 200 lignes au plus, et il dit ce qu’il a laissé de côté |
| `files <glob> [<path>]` | vous cherchez des fichiers par leur nom ; `--size` et `--mtime` ajoutent chacun une colonne | les mêmes fichiers que `grep`, triés, sans démarrer git |
| `size [<path>]` | vous voulez connaître la taille d’un dossier ou le nombre de lignes des fichiers ; `--each` donne une ligne par chemin, `--bytes` saute le compte des lignes | octets, fichiers et lignes de ce que `grep` parcourt, sans `target/` dans le total |
| `time -- <program>` | vous voulez savoir combien de temps prend une commande ; `--vs <program>` en mesure une autre, en alternance | la commande est lancée 11 fois, directement, sans le temps qu’un shell ajoute |
| `keep <label> --q <query>` | la sortie d’une commande dépasse ~2 000 caractères et il vous en faut une partie | seules les sections utiles entrent dans le contexte ; vous pouvez chercher dans le reste plus tard |
| `fetch <url> --q <query>` | vous allez lire une page dont vous avez l’adresse | du Markdown réduit à votre question ; les adresses privées sont refusées |
| `code index` · `code duplicate` | vous voulez mettre à jour toutes les cartes de code d’un coup, ou chercher des copies dans un commit de monorepo | les symboles se trouvent sans dépenser de tokens ; une copie est repérée avant de devenir deux choses à entretenir |
| `index` | des notes ont changé hors d’une session, ou `find` ne trouve pas une note dont vous savez qu’elle existe | toutes les recherches passent par cet index ; s’il est en retard, il répond avec un vieux texte |
| `inject <text>` | un prompt a ramené des notes sans rapport | fait à la main ce que fait le hook de chaque prompt |
| `events <transcript>` | vous relisez ce qui a été décidé dans une session passée | seulement les échanges qui comptent, pas un transcript de plusieurs mégaoctets |
| `note log` · `note decision` | votre outil n’exécute pas de hooks, ou une décision a été manquée | écrit la même chose que les hooks |
| `ledger list` · `ledger promote` | le début de session signale des décisions en attente | ce qui a été capturé devient une vraie fiche de décision, ou est écarté |
| `doctor` | en premier, dès que quelque chose paraît bizarre ; aussi après une installation ou une mise à jour | le seul endroit qui dit quelle partie s’est tue |
| `rules packs` · `add` · `lock` · `check` · `guard add` | votre travail a changé et un autre groupe de règles vous irait, vous avez modifié Hard-Rules, la vérification des règles échoue, ou une règle doit vraiment s’appliquer | une règle dans un fichier est un conseil ; un guard sur chaque appel la fait respecter |
| `setup --plan` · `--apply <id>` | une nouvelle machine, un nouvel outil, une mise à jour, un changement de règles | rien n’est écrit avant que vous ayez lu le plan |
| `update --plan` | vous voulez voir s’il y a une nouvelle version | ni télémétrie ni mise à jour automatique |
| `config [<key>]` | un script a besoin du chemin du vault, ou un hook utilise le mauvais dossier | une seule source par machine, aucun chemin écrit en dur |
| `records` | le contrôle `auth` du doctor signale un échec ; d’ordinaire, ce sont les hooks qui le lancent | les journaux arrivent sur votre autre machine ; vos propres commits attendent votre accord |
| `flush` · `compile` | l’alerte de flush apparaît, ou la note d’un jour manque ; d’ordinaire, ce sont les hooks qui les lancent | une session sans flush est oubliée pour toujours |
| `post-bash --backfill <since>` | vous avez fait des commits dans un terminal, sans agent | la raison de chaque commit arrive dans le vault |
| `hubs` | une nouvelle note n’est pas encore accessible depuis `00-MOC-Root` | ces pages sont générées à partir des dossiers, jamais à la main |
| `usage` | vous voulez savoir ce qu’un mois a coûté, par projet ou par tranche de 5 heures | lu dans les transcripts de votre machine, sans rien envoyer nulle part |
| `mcp` | une app parle MCP mais n’exécute pas de hooks ; `setup` l’enregistre | le même index et la même carte du code pour les apps sans shell |
| `hook <event>` | jamais à la main : `setup` y relie chaque outil | un seul binaire sert tous les outils sur le même vault |
| `--version` | après une installation ou une mise à jour, et dans un rapport de bug | dit aussi si la recherche (SQLite FTS5) fonctionne |
