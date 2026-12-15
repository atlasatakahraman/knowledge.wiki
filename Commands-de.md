[English](Commands) · [Türkçe](Commands-tr) · [Español](Commands-es) · [Português](Commands-pt) · [Français](Commands-fr) · **Deutsch**

Alle gehören zu einem einzigen Programm, `knowledge`. `knowledge <verb> --help` erklärt, wie, wann und warum
du einen Befehl benutzt, und führt nichts aus. Alle Optionen mit echten Ausgaben:
[docs/verbs.md](https://github.com/atlasatakahraman/knowledge/blob/main/docs/verbs.md).
Diese Seite ist die Befehlstabelle des README; eine Änderung landet zuerst im Repository.

| Befehl | Wann | Warum |
|---|---|---|
| `find <query>` | du willst wissen, was der Vault zu einem Thema sagt, und die MOCs halfen nicht weiter; `--captures`, `--repo` und `--code` durchsuchen gespeicherte Ausgaben, die Dokumentation von Repositorys und Symbole | ein Aufruf bringt die Notiz und die passende Stelle, ohne ganze Dateien in den Kontext zu laden |
| `graph <note> [<note>]` | du willst wissen, wie zwei Notizen zusammenhängen oder wer ein Symbol benutzt (`--code`) | ~25 ms aus dem Index, keine Datei wird gelesen |
| `grep <regex> [<path>]` | du suchst Text in einem Checkout oder Ordner; `--glob`, `--context`, `--count`, `--files` und `--json` bestimmen die Ausgabe | durchsucht nur Dateien, die Git verfolgt, also weder `target/` noch `node_modules/`; höchstens 200 Zeilen, und es sagt, was es weggelassen hat |
| `files <glob> [<path>]` | du suchst Dateien nach ihrem Namen; `--size` und `--mtime` ergänzen je eine Spalte | dieselben Dateien wie bei `grep`, sortiert und ohne Git zu starten |
| `size [<path>]` | du willst wissen, wie groß ein Ordner ist oder wie viele Zeilen Dateien haben; `--each` gibt eine Zeile je Pfad aus, `--bytes` lässt das Zählen der Zeilen weg | Bytes, Dateien und Zeilen von allem, was `grep` durchsucht, ohne `target/` in der Summe |
| `time -- <program>` | du willst wissen, wie lange ein Befehl braucht; `--vs <program>` misst im Wechsel einen zweiten | startet den Befehl 11-mal und direkt, also ohne die Zeit, die eine Shell dazugibt |
| `keep <label> --q <query>` | die Ausgabe eines Befehls ist länger als ~2.000 Zeichen, und du brauchst einen Teil davon | nur die passenden Abschnitte kommen in den Kontext, den Rest kannst du später durchsuchen |
| `fetch <url> --q <query>` | du willst eine Seite lesen, deren Adresse du schon hast | Markdown, auf deine Frage gekürzt; private Adressen werden abgelehnt |
| `code index` · `code duplicate` | du willst alle Code-Karten auf einmal aktualisieren oder in einem Monorepo-Commit nach Kopien suchen | Symbole werden gefunden, ohne Tokens zu verbrauchen; eine Kopie fällt auf, bevor du zwei Stellen pflegen musst |
| `index` | Notizen wurden außerhalb einer Sitzung geändert, oder `find` übersieht eine Notiz, die es sicher gibt | jede Suche läuft über diesen Index; ist er veraltet, kommt alter Text zurück |
| `inject <text>` | ein Prompt hat unpassende Notizen gebracht | macht von Hand dasselbe wie der Hook bei jedem Prompt |
| `events <transcript>` | du willst nachsehen, was in einer früheren Sitzung entschieden wurde | nur die wichtigen Stellen, kein Transkript von mehreren Megabyte |
| `note log` · `note decision` | dein Tool führt keine Hooks aus, oder eine Entscheidung wurde nicht erfasst | schreibt dasselbe, was die Hooks schreiben würden |
| `ledger list` · `ledger promote` | beim Start der Sitzung heißt es, dass Entscheidungen warten | aus dem Erfassten wird ein richtiger Eintrag, oder es wird verworfen |
| `doctor` | als Erstes, wenn etwas komisch wirkt; auch nach Installation und Update | die einzige Stelle, die sagt, welcher Teil still geworden ist |
| `rules packs` · `add` · `lock` · `check` · `guard add` | deine Arbeit hat sich geändert und eine weitere Regelgruppe passt, du hast Hard-Rules bearbeitet, die Regelprüfung schlägt fehl, oder eine Regel soll wirklich gelten | eine Regel in einer Datei ist ein Rat, ein Guard bei jedem Aufruf setzt sie durch |
| `setup --plan` · `--apply <id>` | ein neuer Rechner, ein neues Tool, ein Update, eine Änderung an den Regeln | es wird nichts geschrieben, bevor du den Plan gelesen hast |
| `update --plan` | du willst sehen, ob es eine neue Version gibt | keine Telemetrie, keine automatischen Updates |
| `config [<key>]` | ein Skript braucht den Pfad zum Vault, oder ein Hook nimmt den falschen Ordner | eine Quelle je Rechner, nirgends fest eingetragene Pfade |
| `records` | die `auth`-Prüfung des Doctors meldet einen Fehler; normalerweise führen ihn die Hooks aus | die Aufzeichnungen kommen auf deinen anderen Rechner; deine eigenen Commits warten auf dein Ja |
| `flush` · `compile` | die Flush-Warnung erscheint, oder die Notiz eines Tages fehlt; normalerweise führen sie die Hooks aus | eine Sitzung ohne Flush ist für immer vergessen |
| `post-bash --backfill <since>` | du hast ohne Agenten im Terminal committet | der Grund jedes Commits landet im Vault |
| `hubs` | eine neue Notiz ist von `00-MOC-Root` aus noch nicht erreichbar | diese Seiten entstehen aus den Ordnern, nie von Hand |
| `usage` | du willst wissen, was ein Monat gekostet hat, nach Projekt oder in 5-Stunden-Fenstern | wird aus den Transkripten auf deinem Rechner gelesen und nirgendwohin geschickt |
| `mcp` | eine App spricht MCP, führt aber keine Hooks aus; `setup` trägt sie ein | derselbe Index und dieselbe Code-Karte für Apps ohne Shell |
| `hook <event>` | nie von Hand: `setup` schließt jedes Tool daran an | ein Programm bedient alle Tools am selben Vault |
| `--version` | nach Installation oder Update und für einen Fehlerbericht | sagt auch, ob die Suche (SQLite FTS5) funktioniert |
