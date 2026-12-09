# agents

Projeto local para **orquestrar agents e automações do Claude Code** nesta máquina: checagens de observabilidade no Datadog, geração de relatórios e publicação no Slack — com disparo manual ou agendado (launchd), sem infraestrutura extra.

```
                    ┌───────────────────────── cajobs ─────────────────────────┐
 launchd (seg       │  run erros-5xx-otc                                        │
  08:30) ou manual ─┼─► claude -p "/erros-5xx production --dias 7"              │
                    │      └─ agent datadog-5xx-order-to-cash-commercial ──► Datadog APM
                    │  grava reports/erros-5xx-otc/AAAA-MM-DD_HHMMSS.md         │
                    │  after: /enviar-5xx-slack                                 │
                    │      └─ skill enviar-report-slack ──► Slack #o2c-commercial-reports
                    └───────────────────────────────────────────────────────────┘
```

## Funcionalidades

- **Agent de erros do `order-to-cash-commercial`** — verifica no Datadog APM as respostas HTTP 5xx **e** as spans com `status:error` que não viraram 5xx (exceções tratadas, banco, chamadas a outros serviços), agrupa por endpoint/operação e tipo de erro e analisa a causa provável nos traces. Traz também a **p95 e a taxa de 5xx dos endpoints `/price-tables`** (EP-01…EP-08), com criar/editar separados por quantidade de itens. Janela de 24h, de N dias (`--dias`) ou de datas; roda toda segunda com os últimos 7 dias. Somente leitura.
- **Baseline do legado da tabela de preço** — p95 (mediana das p95 diárias, métrica sem amostragem), requisições e 5xx do serviço `inventory` por EP equivalente, num período anterior ao Canary; `batch-add-items` por quantidade de itens.
- **Monitoramento da natureza dos serviços** — compara, todo dia útil, a natureza da operação dos serviços no legado e no Nexus das empresas cujo dono mudou nos últimos 3 dias e, para os divergentes, só **gera** o SQL de toque no legado (quem executa é o usuário). Usa um script local fora do git (`scripts/monitor-natureza-servicos.sh`), então só roda na máquina de quem tem o script.
- **Publicação no Slack** — skill reutilizável que envia qualquer relatório de `reports/` para qualquer canal/DM: só o **título** no canal e o **conteúdo na thread**, para não poluir o canal.
- **CLI `cajobs`** — cadastra, executa, agenda (launchd) e acompanha automações; espera pré-requisitos como a VPN (`wait_for`) antes de rodar; também roda qualquer slash command do projeto pelo terminal.
- **Relatórios e histórico** — cada execução gera um `.md` datado com status no cabeçalho; histórico consolidado em `logs/history.tsv`.

## Pré-requisitos

- macOS com **Claude Code** (`claude`) logado na conta claude.ai.
- Conectores do claude.ai autenticados (via `/mcp`): **Datadog** (com acesso de leitura a APM) e **Slack**.
- `jq` instalado.
- Projeto **confiável** no Claude Code: rode `claude` uma vez dentro desta pasta e aceite o diálogo de confiança — sem isso, as permissões de `.claude/settings.json` são ignoradas e as execuções headless não acessam Datadog/Slack.
- Para canais privados do Slack, o app do Claude precisa estar no canal.

## Instalação

```bash
# CLI disponível em qualquer terminal (~/.local/bin já está no PATH)
ln -s ~/repos/local/agents/bin/cajobs ~/.local/bin/cajobs

# confiar no projeto (uma vez)
cd ~/repos/local/agents && claude   # aceite o diálogo e saia com /exit

# agendar as automações
cajobs enable erros-5xx-otc
cajobs enable natureza-servicos   # só com o script local scripts/monitor-natureza-servicos.sh
```

## Estrutura

```
agents/
├── bin/cajobs                          # CLI orquestradora (bash + jq + launchd)
├── bin/cadb                            # acesso a bancos via Vault com cache de credenciais
├── config/databases.example.json       # modelo do catálogo de hosts
├── automations/                        # definições das automações (JSON)
│   ├── erros-5xx-otc.json
│   ├── natureza-servicos.json
│   └── baseline-price-tables.json
├── .claude/
│   ├── agents/                         # subagents
│   │   ├── datadog-5xx-order-to-cash-commercial.md
│   │   └── datadog-baseline-price-tables.md
│   ├── commands/                       # slash commands (prompts prontos)
│   │   ├── erros-5xx.md
│   │   ├── baseline-price-tables.md
│   │   ├── enviar-5xx-slack.md
│   │   ├── monitorar-natureza-servicos.md
│   │   └── enviar-natureza-slack.md
│   ├── skills/
│   │   ├── enviar-report-slack/SKILL.md
│   │   └── consultar-database/SKILL.md
│   └── settings.json                   # permissões pré-aprovadas (headless)
├── scripts/                            # scripts locais de cada usuário (*.sh não versionados)
│   └── out/<script>/                   # saída dos scripts    (não versionado)
├── reports/<automação>/*.md            # relatórios gerados   (não versionado)
├── logs/                               # logs e history.tsv   (não versionado)
├── CLAUDE.md                           # instruções para o Claude neste projeto
└── README.md
```

## Uso

### CLI `cajobs`

| Comando | O que faz |
|---|---|
| `cajobs list` | lista automações, agenda, se está no launchd e a última execução |
| `cajobs run <nome> [args]` | executa a automação agora (args extras vão para o fim do prompt) |
| `cajobs enable <nome>` | agenda no launchd conforme o `schedule` |
| `cajobs disable <nome>` | remove o agendamento |
| `cajobs status [nome]` | estado do job no launchd (execuções, último exit code) |
| `cajobs logs <nome> [linhas]` | últimas linhas dos logs da automação |
| `cajobs last <nome>` | mostra o último relatório |
| `cajobs new <nome>` | cria `automations/<nome>.json` a partir de um template |
| `cajobs commands` | lista os slash commands do projeto |
| `cajobs command <nome> [args]` | executa um slash command em modo headless (modelo via `CAJOBS_MODEL`, default `sonnet`) |

Exemplos:

```bash
cajobs run erros-5xx-otc                      # checa erros + publica no Slack
cajobs last erros-5xx-otc                     # lê o relatório gerado
cajobs command erros-5xx staging              # só a checagem, saída no terminal
cajobs command enviar-5xx-slack --preview     # mostra a mensagem sem enviar
cajobs command enviar-5xx-slack               # publica o último relatório
cajobs run natureza-servicos                  # natureza legado × Nexus + publica no Slack
```

### Dentro do Claude Code

Abra uma sessão nesta pasta (`cd ~/repos/local/agents && claude`) e use:

| Comando | O que faz |
|---|---|
| `/erros-5xx [env] [--dias N \| --de D] [--ate D]` | lista 5xx + `status:error` do `order-to-cash-commercial` nas últimas 24h (ou nos últimos N dias, ou no período), com p95/5xx dos endpoints `/price-tables` nos dias UTC completos da janela (com vários dias, p95 = mediana das p95 diárias + pior dia) |
| `/baseline-price-tables [--de AAAA-MM-DD] [--ate AAAA-MM-DD]` | baseline do legado (`inventory`) da tabela de preço por EP — default 15/09 → 14/10/2026 |
| `/enviar-5xx-slack [--preview]` | envia o último relatório do `erros-5xx-otc` para `#o2c-commercial-reports` |
| `/monitorar-natureza-servicos [--dias N \| --desde AAAA-MM-DD]` | natureza da operação dos serviços, legado × Nexus, das empresas com o dono alterado (default 3 dias); só gera o SQL de toque |
| `/enviar-natureza-slack [--preview]` | envia o último relatório do `natureza-servicos` para `#commercial-divergencias-alerts` |
| `/enviar-report-slack <relatório> <canal> [--titulo "…{data}"] [--preview]` | envia qualquer relatório para qualquer canal/DM |

Parâmetros da skill `enviar-report-slack`:

- `<relatório>`: `erros-5xx-otc` (mais recente) · `erros-5xx-otc/2026-10-22` (mais recente do dia) · `reports/erros-5xx-otc/2026-10-22_093116.md`
- `<canal>`: `#nome`, `nome`, ID `C…`/`G…`, ou `U…` (DM)
- `--titulo`: texto do título; `{data}` vira a data do relatório em `DD/MM/AAAA` (default `Report <automação> - {data}`)

## Automações

Cada automação é um JSON em `automations/`:

```json
{
  "description": "5xx + status:error do order-to-cash-commercial nos últimos 7 dias (production)",
  "prompt": "/erros-5xx production --dias 7",
  "model": "sonnet",
  "timeout_minutes": 15,
  "schedule": { "hour": 8, "minute": 30, "weekdays": [1] },
  "after": ["enviar-5xx-slack"]
}
```

| Campo | Obrigatório | Descrição |
|---|---|---|
| `description` | não | texto exibido no `cajobs list` |
| `prompt` | sim | prompt ou slash command executado com `claude -p` |
| `model` | não | default `sonnet` |
| `timeout_minutes` | não | default `15`; estourou → relatório `FALHOU (timeout)` |
| `schedule` | não | `hour`, `minute`, `weekdays` (0/7=dom, 1=seg … 6=sab; omitido = todo dia). Sem `schedule` = só manual |
| `after` | não | slash commands executados depois que o relatório é gravado (inclusive em falha) |
| `wait_for` | não | `{ "command": "…", "attempts": 20, "interval_seconds": 30 }`: comando que precisa passar antes do `claude -p` (ex.: `bin/cadb query prod <serviço> "select 1"` para esperar a VPN). Tenta de novo a cada `interval_seconds` até `attempts` vezes; se não passar → relatório `FALHOU (pré-requisito)` com o último erro, sem chamar o `claude` |

### Automações

| Automação | Agenda | O que faz |
|---|---|---|
| `baseline-price-tables` | manual | baseline do legado da tabela de preço (`cajobs run baseline-price-tables`) |
| `erros-5xx-otc` | seg 08:30 | checa os erros dos últimos 7 dias (`--dias 7`) e a p95/5xx de `/price-tables` do `order-to-cash-commercial` em `production` e publica em `#o2c-commercial-reports` com o título `Report Semanal De Error De Commercial - DD/MM/AAAA` |
| `natureza-servicos` | seg–sex 09:00 | natureza dos serviços legado × Nexus das empresas com o dono alterado nos últimos 3 dias; gera o SQL de toque (não executa), espera a VPN pelo `wait_for` e publica em `#commercial-divergencias-alerts` com o título `Natureza dos serviços: legado × Nexus - DD/MM/AAAA`. Precisa de `cadb login prod` válido e do script local |

### Criando uma nova automação

1. **Agent** em `.claude/agents/<agent>.md` — frontmatter com `name`, `description`, `tools` (lista explícita, read-only por padrão) e `model`.
2. **Command** em `.claude/commands/<cmd>.md` que chama o agent (e/ou uma skill).
3. **Permissões**: adicione no `allow` de `.claude/settings.json` toda tool MCP que o agent/skill usa — em modo headless não há prompt de permissão, tool fora do `allow` falha.
4. `cajobs new <nome>` → edite `prompt`, `schedule` e `after`.
5. `cajobs run <nome>` para validar → `cajobs enable <nome>` para agendar.

Para publicar no Slack, crie um command como `enviar-5xx-slack.md` apontando para a skill `enviar-report-slack` com relatório, canal e título, e coloque-o no `after` da automação.

## Scripts locais (`scripts/`)

Pasta para scripts que cada pessoa cria para o próprio dia a dia — levantamentos pontuais, geração de SQL para uma correção de dados, conferências pós-deploy. Não são automações nem parte do projeto compartilhado:

- `scripts/*.sh` é **ignorado pelo git** — cada usuário mantém os seus; só o `scripts/.gitkeep` é versionado para a pasta existir.
- A saída vai para `scripts/out/<nome-do-script>/` (também ignorada). Use uma subpasta por script e, quando fizer sentido, por ambiente (ex.: `scripts/out/reativar-servicos-default/prod/`).
- Para ler bancos, use `bin/cadb query` (somente leitura). Se o script gerar SQL de escrita, ele só **gera o arquivo**: a execução fica com quem tem a credencial de escrita, fora do script.
- O que sai em `scripts/out/` pode conter dados de produção (ids, tenants). Por isso a pasta não é versionada — não copie esse conteúdo para dentro do repo, que é público.

Dica: ler o caminho do `cadb` de uma variável (`CADB="${CADB:-$ROOT/bin/cadb}"`) permite testar o script contra um ambiente local trocando só o executável.

## Saídas

- **Relatório**: `reports/<automação>/AAAA-MM-DD_HHMMSS.md`, com cabeçalho (`automação`, `prompt`, `modelo`, `início`, `fim`, `status`).
- **Histórico**: `logs/history.tsv` (`inicio`, `automacao`, `rc`, `status`, `relatorio`) — automações e commands.
- **Logs**: `logs/<automação>.log` (execução e `after`), `logs/<automação>.launchd.log` (saída do launchd), `logs/commands.log` (`cajobs command`).

## Bases de dados (`cadb` + skill `consultar-database`)

Acesso a bases PostgreSQL dos serviços com credenciais dinâmicas do Vault (`database/creds/<svc>-datareader|datawriter`). Cada credencial é **reaproveitada enquanto válida** (TTL do Vault, ~24h, renovando 10 min antes) — sem pedir usuário/senha novos a cada conexão.

### Onde ficam os dados

| Item | Local |
|---|---|
| Catálogo de hosts | `~/.config/cajobs/databases.json` (fora do repo, `chmod 600`) — modelo em `config/databases.example.json` |
| Validade das credenciais | `~/.config/cajobs/db-cache.json` (usuário, lease, obtida/expira — **sem senha**) |
| Senhas, tokens do Vault e GitHub token | macOS Keychain (`cajobs-db`, `cajobs-vault`, `cajobs-github`) |

### Setup (uma vez)

```bash
ln -s ~/repos/local/agents/bin/cadb ~/.local/bin/cadb
cadb init                                                   # cria o catálogo; preencha host/port/dbname
security add-generic-password -s cajobs-github -a github -w # GitHub token (prompt oculto)
cadb login prod && cadb login hml                           # um token do Vault por ambiente
```

Se você já fez login com `login-vault-prod|hml`, a `cadb` reaproveita o `~/.vault-token` quando ele vale para o ambiente.

### CLI `cadb`

| Comando | O que faz |
|---|---|
| `cadb list` | serviços do catálogo por ambiente |
| `cadb login <env>` | login no Vault do ambiente |
| `cadb creds <env> <svc> [--writer] [--refresh]` | garante credencial válida (cache ou Vault); mostra usuário e validade, nunca a senha |
| `cadb status` | credenciais em cache: obtida em, expira em, tempo restante |
| `cadb query <env> <svc> "<sql>"` | SQL **somente leitura** (reader), saída CSV |
| `cadb psql <env> <svc> [--writer]` | `psql` interativo; `--writer` pede confirmação digitando o nome do serviço |
| `cadb forget <env> <svc>` / `--all` | apaga do cache/Keychain e revoga o lease |

Proteções do `cadb query`: só `datareader`; transação `read_only`; `statement_timeout` de 60s; um comando por vez; bloqueia `INSERT/UPDATE/DELETE/DDL/COPY…`; aplica `LIMIT 200` quando não há `LIMIT`. Se o banco recusar a credencial (lease revogado), renova uma vez automaticamente. Log com metadados apenas em `logs/cadb.log`.

### Skill

```
/consultar-database hml order-to-cash-commercial quantas tabelas de preço ativas existem?
/consultar-database prod order-to-cash-commercial SELECT count(*) FROM price_table
```

O Claude só usa `cadb query|list|status` (liberados no `settings.json`), sempre como reader; em prod confirma o SQL antes de executar numa sessão interativa; mascara dados pessoais na resposta.

## Limitações e troubleshooting

| Situação | O que acontece / o que fazer |
|---|---|
| Mac dormindo no horário | o launchd roda **uma vez ao acordar**, inclusive num despertar de manutenção de poucos segundos, sem VPN nem rede confiável. Automação que depende de banco/VPN deve usar `wait_for` |
| Mac desligado ou usuário deslogado | a execução do horário é perdida |
| `status: OK` mas relatório sem dados | `OK` só indica que o `claude` terminou com exit 0 — leia o relatório; geralmente é permissão (projeto não confiável ou tool fora do `allow`) |
| Log com `Ignoring … permissions.allow … not been trusted` | rode `claude` nesta pasta e aceite o diálogo de confiança |
| Erro de autenticação Datadog/Slack | reconecte o conector com `/mcp` numa sessão interativa |
| `já está em execução (lock …)` | outra execução em andamento; se um processo morreu à força, apague `.locks/<nome>` |
| `cajobs: command not found` | confira o link em `~/.local/bin/cajobs` |
| `cadb: sem login válido no Vault de '<env>'` | `cadb login <env>` (VPN ligada) |
| `psql: … timeout expired` | sem rota até o banco: VPN desligada ou Mac sem rede |
| `cadb: host … não preenchido` | complete `~/.config/cajobs/databases.json` |
| Testar o agendamento sem esperar | `launchctl kickstart -k gui/$(id -u)/com.local.agents.<nome>` |

## Segurança

- Agents são **somente leitura** no Datadog; ferramentas de escrita do Datadog não entram no `allow`.
- Bancos: o Claude só executa `cadb query` (reader, transação somente leitura); hosts e credenciais ficam fora do repo (catálogo em `~/.config/cajobs/`, segredos no Keychain). `cadb login`, `psql` e `--writer` não são liberados para o Claude.
- A única escrita liberada é o envio de mensagem no Slack, usada apenas pela skill `enviar-report-slack`, que recusa arquivos fora de `reports/` e para se encontrar segredos no conteúdo.
- Mensagens de erro nos relatórios são truncadas e têm tokens, e-mails, CPF/CNPJ e IDs de tenant mascarados.
