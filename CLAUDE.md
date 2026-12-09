# agents

Projeto local de agents do Claude Code para automações de observabilidade (Datadog) e de consistência de dados entre o legado e o Nexus (bancos via `bin/cadb`).

## Estrutura

- `.claude/agents/*.md` — subagents do projeto (carregados ao abrir o Claude Code neste diretório).
- `.claude/commands/*.md` — prompts prontos (slash commands) que disparam os agents. Ex.: `/erros-5xx [env] [--dias N]`, `/enviar-5xx-slack [--preview]` (último report do `erros-5xx-otc` → `#o2c-commercial-reports`), `/monitorar-natureza-servicos [--dias N | --desde AAAA-MM-DD]` (natureza dos serviços, legado × Nexus), `/enviar-natureza-slack [--preview]` (último report do `natureza-servicos` → `#commercial-divergencias-alerts`).
- `.claude/skills/*/SKILL.md` — skills do projeto. Ex.: `/enviar-report-slack <relatório> <canal> [--preview]`.
- `.claude/settings.json` — permissões pré-aprovadas: ferramentas **de leitura** do MCP `claude.ai Datadog` (spans, traces e `get_datadog_metric`) + busca de canais e envio de mensagem do `claude.ai Slack` (usado pela skill `enviar-report-slack`) + `bin/cadb query|list|status` + `scripts/monitor-natureza-servicos.sh plano` (só leitura).
- `scripts/` — scripts locais de cada usuário para o dia a dia. `scripts/*.sh` e `scripts/out/` são ignorados pelo git (só o `.gitkeep` é versionado).

## Scripts locais (`scripts/`)

- Script novo de uso pessoal vai em `scripts/<nome>.sh`; a saída em `scripts/out/<nome>/` (subpasta por ambiente quando houver). Não versionar, não mover para `bin/` nem transformar em automação sem o usuário pedir.
- Leitura de banco só via `bin/cadb query`. Script que produz SQL de escrita apenas **gera o arquivo** — nunca executá-lo; a execução é do usuário, com credencial de escrita.
- `scripts/out/` pode ter dados de produção: nunca copiar esse conteúdo para arquivos versionados, commits, PRs ou serviços externos.

## Agents

| Agent | O que faz |
|---|---|
| `datadog-5xx-order-to-cash-commercial` | Verifica e lista erros do serviço `order-to-cash-commercial` (APM): HTTP 5xx + spans `status:error` sem 5xx, agrupados por endpoint/operação e tipo de erro; mais p95/5xx dos endpoints `/price-tables` (EP-01…EP-08) nos dias UTC completos da janela (com vários dias, mediana das p95 diárias e pior dia), com POST/PUT por quantidade de itens. |
| `datadog-baseline-price-tables` | Baseline do legado (`inventory`) da tabela de preço por EP: requisições, p95 (mediana das p95 diárias, métrica sem amostragem) e 5xx antes do Canary; `batch-add-items` por quantidade de itens. Comando `/baseline-price-tables [--de] [--ate]`, automação manual `baseline-price-tables`. |

## Skills

| Skill | Uso | O que faz |
|---|---|---|
| `consultar-database` | `/consultar-database hml order-to-cash-commercial <pergunta ou SQL>` | Consulta PostgreSQL **somente leitura** via `bin/cadb query` com credenciais do Vault cacheadas (~24h). |
| `enviar-report-slack` | `/enviar-report-slack erros-5xx-otc #meu-canal` | Envia um relatório de `reports/` (mais recente da automação, de uma data, ou caminho) para um canal/DM do Slack: só o título (`--titulo`, aceita `{data}`) no canal e o conteúdo na thread, dividido em partes se passar de 5.000 caracteres. `--preview` só mostra. |

## Bases de dados (`bin/cadb`)

- Catálogo de hosts em `~/.config/cajobs/databases.json` (nunca no repo — o repo é público); modelo em `config/databases.example.json`.
- Credenciais: `cadb` reaproveita a credencial do Vault até 10 min antes de expirar; validade em `~/.config/cajobs/db-cache.json`, senha no Keychain.
- O Claude só pode usar `cadb query|list|status`. Nunca `cadb login`, `cadb psql`, `--writer`, `vault`, `psql` ou `security` diretamente; nunca exibir senhas/tokens.
- Sem login no Vault → instruir o usuário a rodar `cadb login <env>`.

## Convenções

- Responder em PT-BR; identificadores técnicos em inglês.
- Agents são somente leitura por padrão: nunca criar/alterar/apagar recursos no Datadog sem confirmação explícita.
- Ferramentas de escrita do Datadog **não** entram no `allow` do `settings.json`. A única escrita liberada é `slack_send_message`, e só a skill `enviar-report-slack` deve usá-la.
- Novo agent: um arquivo `.claude/agents/<nome>.md` com frontmatter `name`, `description`, `tools` (lista explícita) e `model`.

## Automações (`bin/cajobs` + launchd)

Cada automação é um JSON em `automations/<nome>.json`, executado em modo headless (`claude -p`) a partir da raiz deste projeto — então herda agents, commands, `CLAUDE.md` e o `allow` do `settings.json`.

```json
{
  "description": "texto curto",
  "prompt": "/meu-command args",
  "model": "sonnet",
  "timeout_minutes": 15,
  "wait_for": { "command": "bin/cadb query prod meu-servico \"select 1\"", "attempts": 20, "interval_seconds": 30 },
  "schedule": { "hour": 9, "minute": 0, "weekdays": [1, 2, 3, 4, 5] },
  "after": ["meu-command-de-envio"]
}
```

- `after` (opcional): slash commands rodados em sequência depois que o relatório é gravado (mesmo efeito de `cajobs command <nome>`), inclusive quando a execução falha. Ex.: `erros-5xx-otc` usa `["enviar-5xx-slack"]` para publicar no Slack. Falha num `after` faz o `cajobs run` sair com código ≠ 0 e fica registrada em `logs/<nome>.log`.
- `wait_for` (opcional): comando que precisa passar antes do `claude -p` (ex.: VPN até o banco). O `cajobs` tenta de novo a cada `interval_seconds` (default 30), até `attempts` vezes (default 20); se não passar, o relatório sai `FALHOU (pré-requisito)` com o último erro, sem chamar o `claude`, e o `after` roda normalmente. Conta tentativas, não tempo: com o Mac dormindo, o processo fica congelado.
- `erros-5xx-otc` (segunda, 08:30) roda `/erros-5xx production --dias 7`: erros dos últimos 7 dias e p95/5xx de `/price-tables` nos 7 dias UTC completos. O relatório vai para o `#o2c-commercial-reports` com o título `Report Semanal De Error De Commercial - {data}` pelo `after: ["enviar-5xx-slack"]`.
- `natureza-servicos` (dias úteis, 09:00) roda `/monitorar-natureza-servicos`, que chama o script local `scripts/monitor-natureza-servicos.sh plano`. O script fica fora do git, então essa automação só funciona na máquina de quem tem o script. Ele compara a natureza da operação dos serviços, no legado e no Nexus, das empresas cujo dono foi alterado nos últimos 3 dias. Para os divergentes, só **gera** o SQL de toque no legado, em `scripts/out/monitor-natureza-servicos/`; quem executa é o usuário, com credencial de escrita. Depois do toque, confira com `scripts/monitor-natureza-servicos.sh conferir`. A automação precisa de login válido no Vault (`cadb login prod`) e espera a VPN pelo `wait_for` (`select 1` no `search-engine`). O relatório vai para o `#commercial-divergencias-alerts` (`C0CQHPK533M`) pelo `after: ["enviar-natureza-slack"]`.
- `schedule` omitido = só disparo manual. `weekdays`: 0/7=dom, 1=seg … 6=sab; omitido = todo dia.
- Saída: `reports/<nome>/AAAA-MM-DD_HHMMSS.md` (cabeçalho com status). Histórico: `logs/history.tsv`. Stderr: `logs/<nome>.log`; launchd: `logs/<nome>.launchd.log`.

| Comando | O que faz |
|---|---|
| `cajobs list` | automações, agenda, se está no launchd, última execução |
| `cajobs run <nome> [args]` | executa agora (args extras vão para o fim do prompt) |
| `cajobs enable <nome>` / `cajobs disable <nome>` | agenda/remove em `~/Library/LaunchAgents/com.local.agents.<nome>.plist` |
| `cajobs status [nome]` | estado no launchd (runs, last exit code) |
| `cajobs logs <nome>` / `cajobs last <nome>` | logs / último relatório |
| `cajobs new <nome>` | cria o JSON a partir do template |
| `cajobs command <nome> [args]` | executa o slash command `.claude/commands/<nome>.md` em headless (ex.: `cajobs command enviar-5xx-slack --preview`); modelo via `CAJOBS_MODEL` (default `sonnet`); log em `logs/commands.log` |
| `cajobs commands` | lista os slash commands do projeto |

Teste o job pelo launchd sem esperar o horário: `launchctl kickstart -k gui/$(id -u)/com.local.agents.<nome>`.

### Nova automação

1. Agent em `.claude/agents/<agent>.md` (tools explícitas, read-only por padrão).
2. Command em `.claude/commands/<cmd>.md` que chama o agent. Em `-p`, todo texto que o Claude escreve vira o relatório: o command deve proibir mensagem de espera ou de andamento (o agent pode rodar em segundo plano) e qualquer comentário fora do relatório.
3. Tools que o agent usa no `allow` do `.claude/settings.json` — em `-p` não há prompt de permissão: tool fora do `allow` falha.
4. `cajobs new <nome>` → editar prompt/schedule → `cajobs run <nome>` → `cajobs enable <nome>`.

### Limitações

- O projeto precisa estar **confiável** (trust dialog aceito uma vez rodando `claude` aqui), senão o `allow` é ignorado.
- launchd só roda com seu usuário logado. Mac dormindo no horário → roda uma vez ao acordar, inclusive num despertar de manutenção de poucos segundos, sem VPN (para isso existe o `wait_for`); desligado → execução perdida.
- `status: OK` significa que o `claude` terminou com exit 0; leia o relatório para o resultado em si.
- Lock por automação em `.locks/<nome>`; se um processo morrer à força, apague o diretório.
