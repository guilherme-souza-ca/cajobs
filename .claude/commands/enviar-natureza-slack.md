---
description: Envia o último relatório do natureza-servicos para o canal #commercial-divergencias-alerts (via skill enviar-report-slack)
argument-hint: "[--preview]"
---

Use a skill `enviar-report-slack` com estes parâmetros:

- Relatório: `natureza-servicos` (o mais recente de `reports/natureza-servicos/`).
- Canal: `C0CQHPK533M` (`#commercial-divergencias-alerts`). Use o ID direto, sem buscar o canal.
- Título: `Natureza dos serviços: legado × Nexus - {data}`, em que `{data}` é a data do relatório em DD/MM/AAAA. O título vai sozinho no canal, entre crases, e o relatório vai na thread.
- Opções extras: `$ARGUMENTS` (por exemplo, `--preview` para só montar a mensagem, sem enviar).

Ou seja: `/enviar-report-slack natureza-servicos C0CQHPK533M --titulo "Natureza dos serviços: legado × Nexus - {data}" $ARGUMENTS`

Se a ferramenta `Skill` não devolver as instruções da skill (por exemplo, só "Execute skill: enviar-report-slack"), não pare: leia `.claude/skills/enviar-report-slack/SKILL.md` com `Read` e siga o passo a passo dele com os parâmetros acima.

Responda apenas com a linha de resultado da skill (ou com o preview), sem comentários extras: nada sobre a sessão ou o ambiente (`sdk-cli`, plugins, hooks).
