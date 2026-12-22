---
status: Aceito
date: reunião técnica (quinta-feira)
decision-makers: Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança)
---

# ADR-006: Contrato do evento, com payload em snapshot enxuto e headers de entrega

## Status

Aceito.

## Contexto e Problema

Marcos levantou duas perguntas: "E qual o formato do payload?" ([09:43] Marcos) e "Os headers que vão no request?" ([09:44] Marcos). Depois do encerramento formal, Bruno perguntou se a outbox "guarda o payload renderizado já, ou guarda só order_id e renderiza na hora do envio?" ([09:51] Bruno).

Há um limite de tamanho: "64KB de limite, erro caso ultrapasse" ([09:24] Larissa).

No código, segundo `docs/drafts/CODE_DRAFT.md`, os dados do pedido ficam em:
- `model Order` (`orderNumber`, `customerId`, `status`, `totalCents`).
- `model OrderStatusHistory` (`fromStatus`, `toStatus`).
- `enum OrderStatus`.

Os três estão em `prisma/schema.prisma`, com campos em camelCase.

**Problema:** o que vai no corpo do evento, quando ele é montado e quais headers acompanham cada envio?

## Direcionadores da Decisão

- "mantém payload enxuto" ([09:44] Bruno).
- O evento deve refletir "o estado de quando o status mudou" ([09:52] Larissa).
- Um "cliente que tem vários" webhooks precisa "saber qual cadastro caiu naquele envio" ([09:44] Sofia).

## Alternativas Consideradas

1. **Payload enxuto, renderizado na inserção, com headers que identificam evento, assinatura, horário e webhook.** Propostas em [09:43] Diego, [09:44] Diego, [09:44] Sofia e [09:52] Larissa.
2. **Incluir os items do pedido.** Descartada em [09:43] Diego: "Não manda items pra não inflar."
3. **Guardar só o `order_id` e renderizar na hora do envio.** Levantada em [09:51] Bruno e descartada em [09:52] Larissa: "Eu prefiro renderizado já, na hora da inserção."
4. **Truncar payloads grandes.** Levantada e descartada por Sofia: "Trunca? Erra? Eu sou a favor de erra. Se chegou nesse tamanho, tem algo errado" ([09:23] Sofia).
5. **Headers sem `X-Webhook-Id`.** Era a lista original de [09:44] Diego. A inclusão foi pedida em [09:44] Sofia e aceita em [09:45] Diego (MUD-03).

## Decisão

**Opção escolhida: 1.**

- **Payload:** "JSON com event_id, event_type tipo 'order.status_changed', timestamp ISO 8601, order_id, order_number, from_status, to_status, customer_id, e os campos básicos da order tipo total_cents. Não manda items pra não inflar. Se o cliente quiser detalhes, ele bate no GET /orders/:id depois" ([09:43] Diego). Bruno aprovou: "Bom, mantém payload enxuto" ([09:44] Bruno).
- **Snapshot na inserção:** Larissa disse "Eu prefiro renderizado já, na hora da inserção" ([09:52] Larissa). Diego respondeu "Concordo, snapshot na inserção" ([09:52] Diego), e Bruno fechou com "Beleza, snapshot. Decidido" ([09:52] Bruno).
- **Headers:** "X-Event-Id com o UUID, X-Signature com o HMAC, X-Timestamp com o timestamp do envio (pra cliente conseguir detectar replay attack se quiser), Content-Type application/json" ([09:44] Diego). A eles se soma o `X-Webhook-Id`, "com o id do endpoint webhook" ([09:44] Sofia), aceito com "Boa, X-Webhook-Id também" ([09:45] Diego).
- **Limite:** um evento acima de 64KB gera erro e não é enviado ([09:24] Larissa).

## Consequências

**Positivas**
- **Folga no limite:** com o payload enxuto, o limite fica longe: "Nenhum evento nosso vai chegar perto disso" ([09:24] Diego).
- **Fidelidade ao momento:** com o snapshot, "Se o pedido mudar depois, o evento ainda reflete o estado de quando o status mudou. Senão tem caso esquisito" ([09:52] Larissa).
- **Proteção contra replay:** o `X-Timestamp` permite ao cliente "detectar replay attack se quiser" ([09:44] Diego).
- **Identificação do cadastro:** o `X-Webhook-Id` permite ao cliente com vários cadastros saber qual deles gerou o envio ([09:44] Sofia).

**Negativas**
- **Chamada extra para detalhes:** o cliente que precisar dos items faz outra chamada: "ele bate no GET /orders/:id depois" ([09:43] Diego). Essa rota já existe em `src/modules/orders/order.routes.ts` (`CODE_DRAFT.md`, COD-10).
- **Decisão parcial:** o snapshot foi decidido só entre Larissa, Diego e Bruno, quando Marcos e Sofia já tinham saído da call: "Eu prefiro renderizado já, na hora da inserção" ([09:52] Larissa), "Concordo, snapshot na inserção" ([09:52] Diego), "Beleza, snapshot. Decidido" ([09:52] Bruno).

**Trade-off explícito:** a equipe aceita que o cliente faça uma chamada extra para obter detalhes ([09:43] Diego). Em troca, o payload fica enxuto ([09:44] Bruno) e fiel ao momento da mudança ([09:52] Larissa).

## Mais Informações

- Origem no rascunho: DEC-20, DEC-21 e DEC-22. Contexto: RES-08. Alternativas: DESC-08, DESC-10, DESC-13 e MUD-03.
- Ganchos de código (`docs/drafts/CODE_DRAFT.md`): COD-05 (`model Order`), COD-06 (`model OrderStatusHistory`), COD-08 (`enum OrderStatus`) e COD-10 (`GET /orders/:id`).
- Relacionados: [ADR-004](ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md) (`X-Signature`) e [ADR-005](ADR-005-entrega-at-least-once-com-x-event-id.md) (`X-Event-Id`).
