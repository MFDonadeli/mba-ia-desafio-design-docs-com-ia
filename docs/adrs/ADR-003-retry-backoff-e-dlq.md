---
status: Aceito
date: reunião técnica (quinta-feira)
decision-makers: Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança)
---

# ADR-003: Retry com backoff exponencial, timeout de 10s e DLQ em tabela separada

## Status

Aceito.

## Contexto e Problema

A discussão começou com a pergunta: "Se o cliente tá offline, o que a gente faz?" ([09:14] Larissa). Na mesma linha, o timeout veio de outra pergunta: "Timeout do HTTP call do worker. Quanto?" ([09:42] Sofia).

Diego trouxe um caso real: "Já tinha cliente nosso com indisponibilidade de duas horas em manutenção planejada" ([09:16] Diego).

**Problema:** quantas vezes tentar, com que intervalo, quando uma chamada conta como falha, e para onde vão os eventos que esgotaram as tentativas?

## Direcionadores da Decisão

- Evitar "o problema de evento ficar pendurado pra sempre se o cliente sumiu" ([09:15] Diego).
- Cobrir indisponibilidades como a de duas horas citada em [09:16] Diego.
- Manter a outbox legível: "Mais limpa a leitura da outbox principal" ([09:18] Diego).

## Alternativas Consideradas

1. **Backoff exponencial com teto de 5 tentativas e DLQ em tabela separada.** Propostas em [09:15], [09:17] e [09:18] Diego.
2. **Retry indefinido com backoff.** "Algumas pessoas defendem retry indefinido com backoff, mas isso traz o problema de evento ficar pendurado pra sempre se o cliente sumiu" ([09:15] Diego). Descartada.
3. **3 tentativas.** Proposta por Bruno: "3 não é melhor? Mais agressivo" ([09:16] Bruno). Descartada em [09:16] Diego: "3 é pouco. Se o cliente teve indisponibilidade de manhã, a gente retentaria três vezes em 30 minutos e mataria."
4. **DLQ marcando "failed" na própria outbox.** Opção levantada por Larissa: "Faz numa tabela separada ou marca como 'failed' na própria outbox?" ([09:17] Larissa). Descartada em favor da tabela separada ([09:18] Diego).

## Decisão

**Opção escolhida: 1.**

- **Retry:** "Backoff exponencial. Tenta de novo depois de algum tempo, vai aumentando o intervalo, e depois de um teto de tentativas considera falha permanente e move pra DLQ" ([09:15] Diego). Diego sugeriu 5 tentativas ([09:15] Diego), Larissa concordou ("Cinco fica bom", [09:16] Larissa) e a decisão foi registrada em "Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h" ([09:17] Larissa).
- **Timeout:** "10 segundos. Cliente lento que não responde em 10s a gente trata como falha e marca pra retry" ([09:42] Diego), com aprovação de Sofia ("Bom", [09:42] Sofia).
- **DLQ:** "uma tabela webhook_dead_letter separada, com a payload, motivo da falha e timestamp" ([09:18] Diego), com "Faz sentido" de Bruno ([09:18] Bruno). O resumo confirma: "depois DLQ persistida em tabela separada" ([09:48] Larissa).
- **Reprocessamento:** "Manual via endpoint admin. Tipo um POST /admin/webhooks/dead-letter/:id/replay. Recoloca na outbox como pendente" ([09:18] Diego). Larissa pediu: "Anota também. Endpoint admin pra replay manual de DLQ" ([09:19] Larissa). A autorização desse endpoint está no [ADR-008](ADR-008-autorizacao-endpoints-e-customer-id.md).

## Consequências

**Positivas**
- **Janela de retentativa:** "Cinco já dá pra cobrir uma janela de até 12 ou 24 horas" ([09:15] Diego). Com a progressão escolhida, o total fica em "quase 15 horas entre primeira falha e última tentativa" ([09:17] Diego).
- **Fim definido para cada evento:** nenhum evento fica pendurado indefinidamente. Esse foi o motivo para descartar o retry infinito em [09:15] Diego.
- **Outbox limpa e evidência de falha:** a DLQ separada deixa a outbox "Mais limpa", e o evento "fica como evidence pra debug e reprocessamento" ([09:18] Diego).
- **Cliente lento não segura a fila:** quem não responde em 10s conta como falha e vai para retry ([09:42] Diego).

**Negativas**
- **Atraso para cliente fora do ar:** um cliente indisponível pode ficar até quase 15 horas sem receber o evento ([09:17] Diego). Marcos aceitou esse cenário: "Se um cliente meu cair por 15 horas, ele já tá com problema sério dele. Acho aceitável" ([09:17] Marcos).
- **Reprocessamento só manual:** o evento que vai para a DLQ só volta à outbox por ação manual ([09:18] Diego).
- **Sem aviso proativo:** Marcos pediu um aviso por email depois de falhas seguidas ([09:37] Marcos), mas ele ficou fora: "Email tá fora de escopo dessa fase. Talvez próxima fase, depois que a gente medir o impacto" ([09:37] Larissa, ADI-01). O resumo reforça: "Email como fallback fica pra próxima fase" ([09:48] Larissa).

**Trade-off explícito:** a equipe aceita que um cliente fora do ar fique até quase 15 horas sem receber o evento ([09:17] Diego e [09:17] Marcos) e que a recuperação via DLQ seja manual ([09:18] Diego). Em troca, nenhum evento fica pendurado para sempre ([09:15] Diego) e toda falha deixa evidência ([09:18] Diego).

## Mais Informações

- Origem no rascunho: DEC-07, DEC-08 e DEC-19. Contexto: RF-06 e RF-08. Alternativas: DESC-04, DESC-05 e DESC-06. Consequências: ADI-01.
- No `docs/drafts/CODE_DRAFT.md`, o retry, a DLQ e o cliente HTTP de saída aparecem como itens novos (Seção 2). A Seção 5 registra que hoje não há dependência nem uso de cliente HTTP de saída no projeto.
- Relacionados: [ADR-002](ADR-002-worker-processo-separado-polling.md) e [ADR-008](ADR-008-autorizacao-endpoints-e-customer-id.md).
