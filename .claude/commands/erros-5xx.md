---
description: Lista os erros (HTTP 5xx + status:error) do order-to-cash-commercial e a p95/5xx dos endpoints /price-tables — últimas 24h por padrão, os últimos N dias com --dias N, ou um período com --de/--ate (via agent datadog-5xx-order-to-cash-commercial)
argument-hint: "[env] [--dias N | --de AAAA-MM-DD] [--ate AAAA-MM-DD]"
---

Use o subagent `datadog-5xx-order-to-cash-commercial` para verificar e listar todos os erros (HTTP 5xx e `status:error` sem 5xx) do serviço `order-to-cash-commercial` no Datadog, incluindo a seção de latência (p95) e 5xx dos endpoints `/price-tables`.

Argumentos recebidos: `$ARGUMENTS` → `[env] [--dias N | --de AAAA-MM-DD] [--ate AAAA-MM-DD]`, em qualquer ordem.

- **Env**: o argumento que não começa com `--` (ex.: `production`). Sem env, não filtre e agrupe o resultado por env.
- **Janela** (horário de Brasília, `-03:00`):
  - sem `--dias`/`--de`/`--ate` → últimas 24 horas (`now-24h` → `now`);
  - `--dias N` (inteiro de 1 a 30) → últimos N dias corridos até agora (`now-<N>d` → `now`; ex.: `--dias 7` às 08:30 de segunda cobre de segunda anterior 08:30 até agora). Não combina com `--de`/`--ate`;
  - `--de AAAA-MM-DD` → início em `AAAA-MM-DDT00:00:00-03:00`;
  - `--ate AAAA-MM-DD` → fim em `AAAA-MM-DDT23:59:59-03:00`; sem `--ate`, o fim é `now`.
  - Data inválida, `--de` depois de `--ate`, `--dias` fora de 1–30 ou `--dias` junto com `--de`/`--ate` → não consulte; devolva o erro no relatório.
- Passe a janela ao agent em ISO 8601 (`from`/`to`) e use-a no título do relatório (ex.: `15/10/2026 00:00 → agora`; com `--dias 7`, `últimos 7 dias (02/12/2026 08:30 → agora)`).

Devolva o relatório do agent exatamente no formato que ele produz, sem resumir nem omitir tabelas.

A resposta deve conter **somente** o relatório. Não acrescente nada antes nem depois dele — em especial:
- nenhuma mensagem de espera ou de andamento (ex.: "Aguardando o agent…", "O agent ainda está consultando o Datadog"). O agent pode rodar em segundo plano: espere a notificação de que ele terminou **sem escrever nada** e só então responda com o relatório. Todo texto que você escrever, inclusive enquanto espera, entra no relatório publicado no Slack;
- nenhum comentário sobre o ambiente/sessão (modo `sdk-cli`, não interativo, plugins como pattern-library, skills, hooks);
- nenhuma menção a conectores/servidores MCP sem autenticação ou indisponíveis que não sejam o Datadog;
- nenhum separador `---` ou nota de rodapé.

Exceção: se a consulta ao Datadog falhar, informe o erro dentro do próprio relatório.
