[English](Commands) · [Türkçe](Commands-tr) · **Español** · [Português](Commands-pt) · [Français](Commands-fr) · [Deutsch](Commands-de)

Todos son comandos de un mismo binario, `knowledge`. `knowledge <verb> --help` explica cómo, cuándo y por
qué usar cada uno, y no ejecuta nada. Todas las opciones, con salidas reales:
[docs/verbs.md](https://github.com/atlasatakahraman/knowledge/blob/main/docs/verbs.md). Esta página
es la tabla de comandos del README; un cambio llega primero al repositorio.

| Comando | Cuándo usarlo | Por qué |
|---|---|---|
| `find <query>` | quieres saber qué dice el vault sobre un tema y los MOC no lo aclaran; `--captures`, `--repo` y `--code` buscan en salidas guardadas, documentación de repositorios y símbolos | una sola llamada trae la nota y el pasaje que buscabas, sin cargar archivos enteros en el contexto |
| `graph <note> [<note>]` | quieres saber cómo se relacionan dos notas o quién usa un símbolo (`--code`) | ~25 ms desde el índice, sin leer ningún archivo |
| `grep <regex> [<path>]` | buscas texto en un checkout o una carpeta; `--glob`, `--context`, `--count`, `--files` y `--json` ajustan el resultado | mira solo los archivos que sigue git, así que nada de `target/` ni `node_modules/`; 200 líneas como máximo, y dice qué dejó fuera |
| `files <glob> [<path>]` | buscas archivos por su nombre; `--size` y `--mtime` añaden una columna cada uno | los mismos archivos que mira `grep`, ordenados y sin arrancar git |
| `size [<path>]` | quieres saber cuánto ocupa una carpeta o cuántas líneas tienen los archivos; `--each` da una fila por ruta y `--bytes` se salta el recuento de líneas | bytes, archivos y líneas de lo que mira `grep`, sin sumar `target/` |
| `time -- <program>` | quieres saber cuánto tarda un comando; `--vs <program>` mide otro, alternándolos | lo ejecuta 11 veces y lo arranca directamente, sin el tiempo que añade un shell |
| `keep <label> --q <query>` | la salida de un comando pasa de ~2.000 caracteres y necesitas una parte | al contexto llegan solo las secciones que vienen al caso; en el resto puedes buscar después |
| `fetch <url> --q <query>` | vas a leer una página cuya dirección ya tienes | Markdown recortado a tu consulta; las direcciones privadas se rechazan |
| `code index` · `code duplicate` | quieres poner al día todos los mapas de código de una vez, o buscar copias en un commit de un monorepo | los símbolos se encuentran sin gastar tokens; una copia se detecta antes de que haya que mantener dos |
| `index` | las notas cambiaron fuera de una sesión, o `find` no encuentra una nota que sabes que existe | todas las búsquedas usan este índice; si está atrasado, responde con texto viejo |
| `inject <text>` | un prompt trajo notas que no venían al caso | hace a mano lo mismo que el hook de cada prompt |
| `events <transcript>` | repasas qué se decidió en una sesión anterior | solo los turnos que importan, no un transcript de varios megas |
| `note log` · `note decision` | tu herramienta no ejecuta hooks, o se escapó una decisión | escribe lo mismo que escribirían los hooks |
| `ledger list` · `ledger promote` | al empezar la sesión se avisa de que hay decisiones pendientes | lo capturado pasa a ser un registro de decisión o se descarta |
| `doctor` | lo primero cuando algo parezca raro; también después de instalar o actualizar | el único sitio que dice qué parte se quedó callada |
| `rules packs` · `add` · `lock` · `check` · `guard add` | tu trabajo cambió y ahora te sirve otro grupo de reglas, editaste Hard-Rules, falló la revisión de las reglas, o hay que hacer cumplir una | una regla en un archivo es un consejo; un guard en cada llamada la hace cumplir |
| `setup --plan` · `--apply <id>` | un equipo o una herramienta nuevos, una actualización, un cambio en las reglas | no se escribe nada hasta que hayas leído el plan |
| `update --plan` | quieres ver si hay una versión nueva | sin telemetría ni actualizaciones automáticas |
| `config [<key>]` | un script necesita la ruta del vault, o un hook usa la carpeta equivocada | una sola fuente por equipo, sin rutas escritas a mano |
| `records` | la comprobación `auth` del doctor señala un fallo; normalmente lo ejecutan los hooks | los registros llegan a tu otro equipo; tus propios commits esperan tu sí |
| `flush` · `compile` | salta el aviso de flush, o falta la nota de un día; normalmente los ejecutan los hooks | una sesión sin flush no se recuerda nunca |
| `post-bash --backfill <since>` | hiciste commits en una terminal, sin agente | el porqué de cada commit queda en el vault |
| `hubs` | todavía no se llega a una nota nueva desde `00-MOC-Root` | esas páginas se generan a partir de las carpetas, nunca a mano |
| `usage` | quieres saber cuánto costó un mes, por proyecto o por ventanas de 5 horas | se lee de los transcripts de tu equipo y no se envía a ninguna parte |
| `mcp` | una app habla MCP pero no ejecuta hooks; `setup` la registra | el mismo índice y el mismo mapa del código para apps sin shell |
| `hook <event>` | a mano, nunca: `setup` conecta cada herramienta | un solo binario atiende a todas sobre el mismo vault |
| `--version` | después de instalar o actualizar, y al informar de un error | dice también si funciona la búsqueda (SQLite FTS5) |
