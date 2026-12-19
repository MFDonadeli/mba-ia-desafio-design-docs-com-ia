---
status: Aceito
date: reunião técnica (quinta-feira)
decision-makers: Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança)
---

# ADR-001: Padrão outbox no MySQL com inserção atômica na mudança de status

## Status

Aceito.

## Contexto e Problema

Três clientes B2B querem ser notificados quando o status dos pedidos deles muda. Hoje eles consultam a API periodicamente: "Hoje eles ficam batendo no GET /orders de tempos em tempos pra ver se mudou alguma coisa, e isso tá deixando a integração lenta e cara pra eles" ([09:00] Marcos). Para eles, "qualquer coisa abaixo de 10 segundos já é 'tempo real'" ([09:02] Marcos).

A primeira pergunta da reunião foi: "a gente dispara isso sincronamente no service de orders quando o status muda, ou faz algum tipo de fila/outbox?" ([09:03] Larissa).

A transação de mudança de status "hoje já é pesada — atualiza orders, insere na order_status_history, decrementa stock_quantity dos produtos do pedido" ([09:04] Bruno). No código, ela é o `OrderService.changeStatus`, em `src/modules/orders/order.service.ts`:
- O método abre `this.prisma.$transaction(async (tx) => …)`.
- Os helpers internos recebem o `tx` tipado como `TxClient` (`Prisma.TransactionClient`).
- No banco, a coluna de estoque se chama `stockQuantity`, e não `stock_quantity` (`docs/drafts/CODE_DRAFT.md`, Seção 5).

O banco é MySQL (`datasource db` com `provider = "mysql"` em `prisma/schema.prisma`), e "a gente é um time pequeno" ([09:07] Diego).

**Problema:** como registrar o evento de mudança de status sem colocar uma chamada HTTP dentro da transação, e sem que status e evento fiquem inconsistentes?

## Direcionadores da Decisão

- "qualquer cliente lento vai travar mudança de status pra outros pedidos" se a chamada HTTP ficar no meio da transação ([09:04] Bruno).
- "Não pode ter caso de status mudar e evento não sair" ([09:40] Bruno).
- Sem infraestrutura nova: "Subir Redis Cluster pra isso é overengineering" ([09:07] Diego).

## Alternativas Consideradas

1. **Outbox em tabela no MySQL existente, gravada na mesma transação da mudança de status.** Proposta em [09:06] Diego.
2. **Disparo síncrono dentro do service de orders.** Levantada em [09:03] Larissa e descartada:
   - "Síncrono não rola" ([09:04] Bruno).
   - "se o cliente tiver fora do ar, o que a gente faz, dá rollback na mudança de status? Não dá" ([09:04] Bruno).
   - "Síncrono está fora de questão" ([09:06] Diego).
3. **Redis Streams ou similar.** "A alternativa seria botar Redis Streams ou alguma coisa parecida, mas a gente acabaria precisando subir mais infra" ([09:07] Larissa). Descartada em [09:07] Diego: "Subir Redis Cluster pra isso é overengineering."
4. **Passar um repository de webhook para o `OrderService`**, em vez de uma função. É uma alternativa para a forma de integração, levantada em [09:41] Bruno ("Vai me obrigar a passar um repository do webhook pro OrderService ou uma função de 'enqueue event'"). Descartada em [09:41] Diego: "Não precisa injetar repository inteiro."

## Decisão

**Opção escolhida: 1.** "Tá decidido então: outbox em MySQL" ([09:08] Larissa). A decisão foi confirmada no resumo: "Padrão outbox no MySQL, transação atômica com mudança de status" ([09:48] Larissa).

- **Inserção atômica:** "dentro da mesma transação SQL que atualiza orders e order_status_history, a gente também insere uma linha numa tabela tipo webhook_outbox com o evento. Um worker separado fica lendo essa tabela e disparando as chamadas HTTP" ([09:06] Diego).
- **Ponto de integração:** "a alteração crítica é dentro do service de orders, no método changeStatus [...] A gente vai inserir na webhook_outbox dentro da mesma transação. Se a outbox falhar de inserir, rollback" ([09:40] Bruno). Diego reforçou: "Essencial. Se ficar fora da transação, perde a garantia toda" ([09:41] Diego).
- **Forma de integração:** "uma função publishWebhookEvent(tx, order, fromStatus, toStatus) que aceita o tx client da transação atual" ([09:41] Bruno), aprovada com "Boa, função pura recebendo o tx" ([09:41] Diego).
- **Filtro na inserção:** "Na inserção. Se nenhum webhook do customer quer aquele status, nem insere" ([09:34] Bruno). Antes, Marcos já tinha dito "a gente filtra na hora de inserir na outbox" ([09:33] Marcos), e Diego concordou em [09:34] Diego.
- O funcionamento do worker está no [ADR-002](ADR-002-worker-processo-separado-polling.md).

## Consequências

**Positivas**
- **Consistência entre status e evento:** "Garante que se a transação principal commitou, o evento foi registrado, e se ela deu rollback, o evento some junto. Não tem inconsistência possível" ([09:06] Diego).
- **Sem infraestrutura nova:** "Outbox no MySQL existente resolve" ([09:07] Diego).
- **Menos linhas gravadas:** com o filtro na inserção, "Economiza linha na tabela" ([09:34] Bruno).

**Negativas**
- **Alteração em código sensível:** o `changeStatus` muda: "a alteração crítica é dentro do service de orders, no método changeStatus" ([09:40] Bruno).
- **Crescimento da tabela:** a dúvida foi levantada em [09:07] Bruno ("Se acumular muito evento na tabela, o worker não fica lento?"). A resposta foi indexar status e `created_at`, mas o arquivamento ficou fora desta entrega: "Linhas entregues a gente arquiva depois de 30 dias ou assim, fora do escopo dessa feature" ([09:08] Diego, ADI-03).
- **Entrega não imediata:** a entrega passa a depender do ciclo do worker, com a latência aceita em [09:10] Larissa (ver ADR-002).

**Trade-off explícito:** a equipe aceita mexer no `changeStatus` e ter uma tabela que cresce sem arquivamento nesta entrega ([09:08] Diego). Em troca, ganha consistência entre status e evento ([09:06] Diego) sem subir infraestrutura ([09:07] Diego).

## Mais Informações

- Origem no rascunho: DEC-01, DEC-02, DEC-17 e DEC-18. Contexto: RF-01, RES-01, RES-04 e TEC-02. Alternativas: DESC-01, DESC-02 e DESC-12. Consequências: ADI-03.
- Ganchos de código (`docs/drafts/CODE_DRAFT.md`): COD-01 (`OrderService.changeStatus`), COD-03 (`TxClient`), COD-06 (`model OrderStatusHistory`), COD-07 (`stockQuantity`) e COD-25 (datasource MySQL).
- Relacionados: [ADR-002](ADR-002-worker-processo-separado-polling.md) e [ADR-006](ADR-006-contrato-do-evento-payload-e-headers.md).
