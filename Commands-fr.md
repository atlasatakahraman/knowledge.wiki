[English](Commands) · [Türkçe](Commands-tr) · [Español](Commands-es) · [Português](Commands-pt) · **Français** · [Deutsch](Commands-de)

Chaque commande est un verbe d'un seul binaire, `knowledge`. `knowledge <verb> --help` affiche
l'usage du verbe, quand l'utiliser et pourquoi, et n'exécute rien. Chaque flag, avec une sortie
réelle : [docs/verbs.md](https://github.com/atlasatakahraman/knowledge/blob/main/docs/verbs.md).
Cette page est la table des commandes du README ; une modification arrive d'abord dans le dépôt.

| Commande | Utilisez-la quand | Pourquoi |
|---|---|---|
| `find <query>` | vous voulez ce que le vault dit de X et les MOC n'ont pas répondu ; `--captures`, `--repo` et `--code` cherchent dans les sorties gardées, les docs des repos et les symboles | un appel renvoie la note et le passage trouvé, au lieu de fichiers lus dans le contexte |
| `graph <note> [<note>]` | vous voulez savoir comment deux notes sont liées, ou ce qui utilise un symbole (`--code`) | ~25 ms depuis l'index, aucun fichier n'est lu |
| `grep <regex> [<path>]` | vous cherchez du texte dans un checkout ou un dossier ; `--glob`, `--context`, `--count`, `--files` et `--json` règlent la sortie | les fichiers suivis du checkout, donc ni `target/` ni `node_modules/` ; 200 lignes au plus, et il dit ce qu'il a laissé de côté |
| `files <glob> [<path>]` | vous voulez les fichiers dont le nom correspond ; `--size` et `--mtime` ajoutent une colonne | les mêmes fichiers que `grep`, triés, sans lancer git |
| `size [<path>]` | vous voulez savoir la taille d'un dossier ou le nombre de lignes des fichiers ; `--each` donne une ligne par chemin, `--bytes` saute le compte des lignes | octets, fichiers et lignes des fichiers où `grep` cherche, sans `target/` dans la somme |
| `time -- <program>` | vous voulez savoir combien de temps prend une commande ; `--vs <program>` en mesure une seconde, tour à tour | la commande est exécutée 11 fois et lancée directement, sans le temps qu'un shell ajoute |
| `keep <label> --q <query>` | la sortie d'une commande dépasse ~2 000 caractères et il vous en faut une partie | seules les sections trouvées entrent dans le contexte ; le reste reste cherchable |
| `fetch <url> --q <query>` | vous lisez une page dont vous avez l'adresse | du Markdown coupé selon votre requête ; les adresses privées sont refusées |
| `code index` · `code duplicate` | vous remettez à niveau toutes les cartes de code, ou cherchez des copies dans un commit de monorepo | des réponses sur les symboles à zéro token ; une copie est repérée avant de devenir deux choses à maintenir |
| `index` | des notes ont changé hors d'une session, ou `find` rate une note que vous savez présente | chaque lecteur utilise cet index ; une ligne périmée répond avec un ancien passage |
| `inject <text>` | un prompt a ramené les mauvaises notes | c'est le chemin même du hook de prompt, lancé à la main |
| `events <transcript>` | vous relisez ce qu'une session passée a décidé | seulement les tours qui comptent, pas un transcript de plusieurs mégaoctets |
| `note log` · `note decision` | votre harness n'exécute pas de hooks, ou la capture a manqué une décision | la même écriture que font les hooks |
| `ledger list` · `ledger promote` | le début de session signale des décisions en attente | une capture brute devient un enregistrement de décision, ou est écartée |
| `doctor` | d'abord, dès que quelque chose semble anormal ; après setup ou une mise à jour | le seul endroit qui dit quelle partie s'est tue |
| `rules lock` · `check` · `guard add` | vous avez modifié Hard-Rules, la vérification des règles échoue, ou une règle doit être imposée | une règle dans un fichier est un conseil ; un guard sur chaque appel d'outil est une contrainte |
| `setup --plan` · `--apply <id>` | une nouvelle machine ou un nouveau harness, une mise à jour, un changement de règles | rien n'est écrit avant que vous ayez lu le plan |
| `update --plan` | vous choisissez de chercher une nouvelle version | pas de télémétrie, pas de mise à jour automatique |
| `config [<key>]` | un script a besoin du chemin du vault, ou un hook utilise le mauvais dossier | une seule source par machine, aucun chemin codé en dur |
| `records` | la vérification `auth` du doctor nomme une exécution échouée ; sinon les hooks la lancent | les enregistrements atteignent votre autre machine ; vos propres commits attendent votre oui |
| `flush` · `compile` | le canari du flush se déclenche, ou un jour a été manqué ; les hooks lancent les deux | une session jamais vidée n'est jamais retenue |
| `post-bash --backfill <since>` | vous avez commité dans un terminal sans agent | le texte « pourquoi » de chaque commit arrive dans le vault |
| `hubs` | une nouvelle note n'est pas encore atteignable depuis `00-MOC-Root` | les hubs sont écrits depuis les dossiers, jamais à la main |
| `usage` | vous voulez ce qu'un mois a coûté, par projet ou par fenêtre de 5 heures | lu dans les transcripts locaux, envoyé nulle part |
| `mcp` | une app parle MCP mais n'exécute pas de hooks ; `setup` l'enregistre | le même index et la même carte de code pour les apps sans shell |
| `hook <event>` | pas à la main : `setup` y relie chaque harness | un binaire exécute chaque harness sur le même vault |
| `--version` | après une installation ou une mise à jour, et dans un rapport de bug | indique si la recherche (SQLite FTS5) fonctionne |
