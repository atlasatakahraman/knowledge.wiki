**English** · [Türkçe](Commands-tr) · [Español](Commands-es) · [Português](Commands-pt) · [Français](Commands-fr) · [Deutsch](Commands-de)

Every command is a verb of one binary, `knowledge`. `knowledge <verb> --help` prints the verb's
usage, when to use it and why, and runs nothing. Every flag, with real output:
[docs/verbs.md](https://github.com/atlasatakahraman/knowledge/blob/main/docs/verbs.md). This page
is the README's Commands table; a change to it lands in the repository first.

| Command | Use it when | Why |
|---|---|---|
| `find <query>` | you want what the vault says about X and the MOCs did not answer; `--captures`, `--repo` and `--code` search kept output, repo docs and symbols | one call returns the note and the passage that matched, instead of files read into context |
| `graph <note> [<note>]` | you want how two notes connect, or what uses a symbol (`--code`) | ~25 ms from the index, and no file is read |
| `grep <regex> [<path>]` | you search a checkout or a folder for text; `--glob`, `--context`, `--count`, `--files` and `--json` shape it | a checkout's tracked files, so no `target/` or `node_modules/`; 200 lines at most, and it says what it left out |
| `files <glob> [<path>]` | you want the files whose name matches; `--size` and `--mtime` add a column | the same files `grep` searches, sorted, without starting git |
| `size [<path>]` | you want to know how big a folder is or how many lines files have; `--each` gives a row per path, `--bytes` skips the line count | bytes, files and lines from the files `grep` searches, without `target/` in the sum |
| `time -- <program>` | you want to know how long a command takes; `--vs <program>` times a second one in turn | it runs the command 11 times and starts it directly, without the time a shell adds |
| `keep <label> --q <query>` | a command's output is over ~2,000 chars and you need part of it | only the matching sections reach the context; the rest stays searchable |
| `fetch <url> --q <query>` | you are reading a page whose address you have | Markdown cut to your query; private addresses are refused |
| `code index` · `code duplicate` | you level every code map at once, or check a monorepo commit for copies | symbol answers at zero tokens; a copy is caught before it is two things to maintain |
| `index` | notes changed outside a session, or `find` misses a note you know is there | every reader uses this index; a stale row answers with an old passage |
| `inject <text>` | a prompt brought the wrong notes | it is the prompt hook's own path, run by hand |
| `events <transcript>` | you review what a past session decided | only the turns that matter, not a transcript of megabytes |
| `note log` · `note decision` | your harness runs no hooks, or the capture missed a decision | the same write-back the hooks do |
| `ledger list` · `ledger promote` | the session start says decisions are waiting | a raw capture becomes a decision record, or is ruled out |
| `doctor` | first, whenever something seems off; after setup or an update | the one place that says which part went quiet |
| `rules packs` · `add` · `lock` · `check` · `guard add` | your work changed and a rule group fits it now, you edited Hard-Rules, the rules check failed, or a rule needs enforcing | a rule in a file is advice; a guard on every tool call is enforcement |
| `setup --plan` · `--apply <id>` | a new machine or harness, an update, a rules change | nothing is written before you have read the plan |
| `update --plan` | you choose to check for a new version | no telemetry and no auto-update |
| `config [<key>]` | a script needs the vault path, or a hook uses the wrong folder | one source per machine, no hard-coded paths |
| `records` | the doctor's `auth` check names a failed run; the hooks run it otherwise | records reach your other machine; your own commits wait for your yes |
| `flush` · `compile` | the flush canary fires, or a day was missed; the hooks run both | a session never flushed is never remembered |
| `post-bash --backfill <since>` | you committed in a terminal with no agent | every commit's why-body lands in the vault |
| `hubs` | a new note is not yet reachable from `00-MOC-Root` | the hubs are written from the folders, never by hand |
| `usage` | you want what a month cost, by project or by 5-hour window | read from local transcripts, sent nowhere |
| `mcp` | an app speaks MCP but runs no hooks; `setup` registers it | the same index and code map for apps without a shell |
| `hook <event>` | not by hand: `setup` wires each harness to it | one binary runs every harness on the same vault |
| `--version` | after an install or update, and in a bug report | says whether search (SQLite FTS5) works |
