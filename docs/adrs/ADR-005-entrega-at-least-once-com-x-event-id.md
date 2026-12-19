---
status: Aceito
date: reunião técnica (quinta-feira)
decision-makers: Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança)
---

# ADR-005: Entrega at-least-once com deduplicação por X-Event-Id

## Status

Aceito.

## Contexto e Problema

Diego trouxe a garantia de entrega para a discussão: "Voltando à entrega: a gente vai garantir at-least-once. Pode acontecer de o cliente receber o mesmo evento duas vezes. Ele tem que estar preparado" ([09:24] Diego). Bruno perguntou na sequência: "E como ele diferencia?" ([09:25] Bruno).

Sobre ordem, a limitação registrada é: "Não é garantia de ordering global, só por order_id e enquanto for single-worker" ([09:13] Larissa).

**Problema:** qual garantia de entrega a plataforma oferece, e como o cliente identifica eventos repetidos?

## Direcionadores da Decisão

- "é o padrão de mercado. Stripe faz assim, GitHub faz assim" ([09:25] Diego).
- Exactly-once "exigiria coordenação dos dois lados e fica muito mais complexo" ([09:25] Diego).

## Alternativas Consideradas

1. **At-least-once com um `event_id` único por evento.** Proposta em [09:24] e [09:25] Diego.
2. **Exactly-once.** Descartada em [09:25] Diego: "Garantir exactly-once exigiria coordenação dos dois lados e fica muito mais complexo."

## Decisão

**Opção escolhida: 1.** "At-least-once com X-Event-Id pra dedup do lado do cliente. Decisão" ([09:26] Larissa).

- **Identificador do evento:** "A gente manda um event_id no header, X-Event-Id, com um UUID gerado quando o evento entra na outbox. É único por evento" ([09:25] Diego).
- **Deduplicação no cliente:** "Se o cliente recebeu duas vezes, ele dedupica pelo event_id do lado dele" ([09:25] Diego).
- **Documentação:** "Eu posso documentar isso bem destacado no portal de desenvolvedor pros clientes, sem problema" ([09:26] Marcos).
- O resumo confirma: "Idempotência por X-Event-Id, garantia at-least-once" ([09:48] Larissa).

## Consequências

**Positivas**
- **Padrão conhecido:** segue o que o mercado pratica ("Stripe faz assim, GitHub faz assim", [09:25] Diego).
- **Simplicidade:** evita a coordenação entre os dois lados que exactly-once exigiria ([09:25] Diego).
- **Cobertura suficiente:** "At-least-once com event_id resolve 99% dos casos" ([09:25] Diego).

**Negativas**
- **Duplicatas:** o cliente pode receber o mesmo evento duas vezes e "tem que estar preparado" ([09:24] Diego).
- **Responsabilidade do cliente:** Sofia apontou que "Isso joga responsabilidade pro cliente" ([09:25] Sofia), e Diego confirmou: "Joga" ([09:25] Diego).
- **Dependência de documentação:** a garantia precisa ser comunicada com destaque no portal de desenvolvedor ([09:26] Marcos).

**Trade-off explícito:** a equipe aceita transferir a deduplicação para o cliente ([09:25] Sofia e [09:25] Diego). Em troca, evita a complexidade de exactly-once e fica no padrão de mercado ([09:25] Diego).

## Mais Informações

- Origem no rascunho: DEC-10. Contexto: RES-06. Alternativas: DESC-09.
- Fatos de código (`docs/drafts/CODE_DRAFT.md`):
  - O pacote `uuid` já é usado (`v4`) em `src/middlewares/request-logger.middleware.ts` para gerar o `requestId` (COD-27).
  - Os modelos usam `@id @default(uuid()) @db.Char(36)` em `prisma/schema.prisma` (COD-26).
- A lista completa de headers está no [ADR-006](ADR-006-contrato-do-evento-payload-e-headers.md).
