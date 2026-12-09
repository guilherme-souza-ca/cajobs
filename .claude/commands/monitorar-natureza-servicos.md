---
description: Monitoramento diário da natureza da operação dos serviços (legado × Nexus). Acha os serviços de empresas com o dono alterado cuja natureza divergiu e gera o SQL de toque no legado, sem executar.
argument-hint: "[--dias N | --desde AAAA-MM-DD]"
---

Rode com a ferramenta Bash, a partir da raiz do projeto:

```
scripts/monitor-natureza-servicos.sh plano $ARGUMENTS
```

Sem argumentos, o script olha as empresas com o dono alterado nos últimos 3 dias.

Devolva o relatório assim:
- primeira linha: `## Natureza dos serviços: legado × Nexus`;
- em seguida, a saída do script **exatamente como veio**, sem resumir nem omitir tabelas.

Se o script falhar, o relatório diz que a execução falhou e traz a mensagem de erro. Por exemplo, sem login no Vault, oriente a rodar `cadb login prod`.

Regras:
- **Nunca execute o SQL gerado.** A execução é do usuário, no primário do legado, com credencial de escrita.
- A resposta contém **somente** o relatório: nada sobre a sessão ou o ambiente (modo `sdk-cli`, plugins, hooks, conectores MCP) e nenhum separador `---` ou nota de rodapé.
