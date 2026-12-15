[English](Commands) · [Türkçe](Commands-tr) · [Español](Commands-es) · **Português** · [Français](Commands-fr) · [Deutsch](Commands-de)

Todos são comandos de um único binário, o `knowledge`. `knowledge <verb> --help` explica como, quando e por
que usar cada um, e não executa nada. Todas as opções, com saídas reais:
[docs/verbs.md](https://github.com/atlasatakahraman/knowledge/blob/main/docs/verbs.md). Esta página
é a tabela de comandos do README; uma mudança entra primeiro no repositório.

| Comando | Quando usar | Por quê |
|---|---|---|
| `find <query>` | você quer saber o que o vault diz sobre um assunto e os MOCs não resolveram; `--captures`, `--repo` e `--code` buscam em saídas guardadas, documentação de repositórios e símbolos | uma chamada traz a nota e o trecho que interessa, sem carregar arquivos inteiros no contexto |
| `graph <note> [<note>]` | você quer saber como duas notas se ligam ou quem usa um símbolo (`--code`) | ~25 ms a partir do índice, sem ler nenhum arquivo |
| `grep <regex> [<path>]` | você procura um texto num checkout ou numa pasta; `--glob`, `--context`, `--count`, `--files` e `--json` ajustam o resultado | só olha os arquivos que o git acompanha, então nada de `target/` ou `node_modules/`; no máximo 200 linhas, e diz o que ficou de fora |
| `files <glob> [<path>]` | você procura arquivos pelo nome; `--size` e `--mtime` acrescentam uma coluna cada | os mesmos arquivos que o `grep` olha, em ordem e sem iniciar o git |
| `size [<path>]` | você quer saber o tamanho de uma pasta ou quantas linhas os arquivos têm; `--each` dá uma linha por caminho e `--bytes` pula a contagem de linhas | bytes, arquivos e linhas do que o `grep` olha, sem `target/` na soma |
| `time -- <program>` | você quer saber quanto tempo um comando leva; `--vs <program>` mede outro, alternando os dois | roda o comando 11 vezes e o inicia direto, sem o tempo que um shell acrescenta |
| `keep <label> --q <query>` | a saída de um comando passa de ~2.000 caracteres e você precisa de uma parte | só as seções que interessam chegam ao contexto; no resto você pode buscar depois |
| `fetch <url> --q <query>` | você vai ler uma página e já tem o endereço | Markdown cortado para a sua pergunta; endereços privados são recusados |
| `code index` · `code duplicate` | você quer atualizar todos os mapas de código de uma vez, ou procurar cópias num commit de monorepo | os símbolos são encontrados sem gastar tokens; uma cópia é pega antes de virar duas coisas para manter |
| `index` | as notas mudaram fora de uma sessão, ou o `find` não acha uma nota que você sabe que existe | todas as buscas usam este índice; se ele estiver atrasado, responde com texto velho |
| `inject <text>` | um prompt trouxe notas que não tinham nada a ver | faz à mão o mesmo que o hook de cada prompt |
| `events <transcript>` | você está revendo o que foi decidido numa sessão passada | só os turnos que importam, não um transcript de vários megabytes |
| `note log` · `note decision` | sua ferramenta não roda hooks, ou uma decisão escapou | escreve o mesmo que os hooks escreveriam |
| `ledger list` · `ledger promote` | o começo da sessão avisa que há decisões esperando | o que foi capturado vira um registro de decisão ou é descartado |
| `doctor` | é o primeiro passo quando algo parece estranho; também depois de instalar ou atualizar | o único lugar que diz qual parte ficou em silêncio |
| `rules packs` · `add` · `lock` · `check` · `guard add` | seu trabalho mudou e outro grupo de regras passou a servir, você editou o Hard-Rules, a verificação das regras falhou, ou uma regra precisa valer de verdade | uma regra num arquivo é um conselho; um guard em cada chamada faz com que ela valha |
| `setup --plan` · `--apply <id>` | uma máquina ou ferramenta nova, uma atualização, uma mudança nas regras | nada é escrito antes de você ler o plano |
| `update --plan` | você quer ver se saiu uma versão nova | sem telemetria e sem atualização automática |
| `config [<key>]` | um script precisa do caminho do vault, ou um hook usa a pasta errada | uma só fonte por máquina, sem caminhos escritos à mão |
| `records` | a verificação `auth` do doctor aponta uma falha; normalmente quem roda são os hooks | os registros chegam à sua outra máquina; os seus próprios commits esperam o seu sim |
| `flush` · `compile` | aparece o aviso de flush, ou falta a nota de um dia; normalmente quem roda são os hooks | uma sessão sem flush nunca é lembrada |
| `post-bash --backfill <since>` | você fez commits num terminal, sem agente | o motivo de cada commit fica no vault |
| `hubs` | ainda não dá para chegar a uma nota nova a partir de `00-MOC-Root` | essas páginas são geradas a partir das pastas, nunca à mão |
| `usage` | você quer saber quanto custou um mês, por projeto ou por janelas de 5 horas | lido dos transcripts da sua máquina, sem enviar nada a lugar nenhum |
| `mcp` | um app fala MCP mas não roda hooks; o `setup` faz o registro | o mesmo índice e o mesmo mapa do código para apps sem shell |
| `hook <event>` | nunca à mão: o `setup` conecta cada ferramenta a ele | um só binário atende todas as ferramentas no mesmo vault |
| `--version` | depois de instalar ou atualizar, e ao relatar um erro | diz também se a busca (SQLite FTS5) funciona |
