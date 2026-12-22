# FDD — Feature Design Document: Webhooks de notificação de mudança de status de pedidos

| Campo | Valor |
|---|---|
| **Responsável pelo documento de design** | Larissa (Tech Lead): "Eu vou abrir o doc de design da feature e marcar uma sessão pro Bruno e o Diego revisarem comigo antes da gente começar a codar" ([09:50] Larissa, TEC-10) |
| **Status** | Em revisão. Os revisores combinados são Bruno e Diego ([09:50] Larissa). A revisão de segurança de Sofia vem antes do deploy ([09:46] Sofia) |
| **Data** | reunião técnica (quinta-feira) |
| **Documentos relacionados** | [RFC](RFC.md), [ADR-001](adrs/ADR-001-outbox-no-mysql.md) a [ADR-008](adrs/ADR-008-autorizacao-endpoints-e-customer-id.md), `docs/drafts/DECISIONS_DRAFT.md`, `docs/drafts/CODE_DRAFT.md` |

## Fontes, verificação e convenções

**Fontes lidas:**
- `TRANSCRICAO.md`: fonte primária.
- `docs/RFC.md` e `docs/adrs/ADR-001` a `ADR-008`.
- `docs/drafts/DECISIONS_DRAFT.md`: os identificadores `DEC`, `RF`, `RES`, `DESC`, `ADI`, `ABE`, `TEC` e `MUD` vêm dele.
- `docs/drafts/CODE_DRAFT.md`: os identificadores `COD` vêm dele.
- Todo o código em `src/`, além de `prisma/schema.prisma`, `package.json`, `tsconfig*.json`, `vitest.config.ts`, `tests/` e `.env.example`.

Nenhuma fonte obrigatória faltou. O conteúdo original de `docs/FDD.md` era só um placeholder (`<!-- documento a ser elaborado -->`), sem informação a preservar.

**Verificação do código:** cada caminho, classe e método marcado como **Existente** foi aberto e conferido em `src/`, `prisma/`, `tests/` ou `package.json`.

**Formato de citação:**
- Fala da reunião: `[hh:mm] Nome`.
- Decisão arquitetural: link relativo para o ADR.
- Código: caminho real do arquivo e o símbolo.

**Etiquetas de classificação usadas no documento:**

| Etiqueta | Significado |
|---|---|
| **[DECISÃO]** | Decisão aprovada na reunião |
| **[REQUISITO]** | Requisito ou restrição aprovado na reunião |
| **[EXISTENTE]** | Comportamento presente hoje no código, verificado |
| **[PROPOSTA PROP-nn]** | Proposta de implementação derivada de uma decisão ou requisito. A tabela consolidada está na §17.2 |
| **[PENDÊNCIA PEND-nn]** | Informação necessária que ficou sem decisão. A tabela está na §17.4 |
| **[DESCARTADO]**, **[ADIADO]**, **[FORA DO ESCOPO]** | Ver §3.3 |

---

## 1. Contexto e motivação técnica

### 1.1 Sistema existente [EXISTENTE]

O projeto `order-management-api` é uma API REST em Express e TypeScript (ESM, Node >= 20), com Prisma 5.22 sobre MySQL:
- `package.json`;
- `datasource db { provider = "mysql" }` em `prisma/schema.prisma`.

**Organização por domínio:** cada domínio é um módulo em `src/modules/<domínio>/`, com `controller`, `service`, `repository`, `routes` e `schemas` (COD-21). Os controllers são instanciados manualmente em `buildControllers` (`src/app.ts`), e as rotas são montadas sob `/api/v1` por `buildApiRouter` (`src/routes/index.ts`).

**Mudança de status:** fica em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`), dentro de `this.prisma.$transaction(async (tx) => …)`. O método:
1. carrega o pedido com os items;
2. valida a transição com `canTransition` (`src/modules/orders/order.status.ts`);
3. debita ou repõe o estoque (`debitStock` e `replenishStock`);
4. atualiza `order.status`;
5. cria um registro em `orderStatusHistory`.

Isso confirma a descrição da reunião: "atualiza orders, insere na order_status_history, decrementa stock_quantity" ([09:04] Bruno). No schema, a coluna se chama `stockQuantity` (DIV-01).

### 1.2 Problema técnico

- **Integração atual por polling:** os clientes B2B "ficam batendo no GET /orders de tempos em tempos pra ver se mudou alguma coisa, e isso tá deixando a integração lenta e cara pra eles" ([09:00] Marcos, TEC-01).
- **Requisito de latência:** a notificação precisa chegar em menos de 10 segundos ([09:02] Marcos, RES-01).
- **Sem precedente no código [EXISTENTE]:** a busca descrita no `CODE_DRAFT.md` e a releitura de `src/` mostram que hoje não há nenhum mecanismo de saída:
  - nenhum cliente HTTP de saída (nem `fetch(`, nem `axios`/`undici` no `package.json`);
  - nenhum uso de `crypto`;
  - nenhum processo além do servidor (`src/server.ts` é o único entry-point);
  - nenhuma tabela de eventos.

### 1.3 Limitações da arquitetura atual

| Limitação | Evidência |
|---|---|
| Uma chamada HTTP dentro de `changeStatus` travaria a transação: "qualquer cliente lento vai travar mudança de status pra outros pedidos" | [09:04] Bruno; código: `OrderService.changeStatus` |
| Não é possível desfazer a mudança de status se o cliente estiver fora do ar: "dá rollback na mudança de status? Não dá" | [09:04] Bruno |
| O MySQL "não tem listener nativo tipo o NOTIFY/LISTEN do Postgres" | [09:09] Diego |
| O processo da API não pode hospedar o worker: "se a API reinicia, perde o worker" | [09:11] Diego |
| O JWT é do usuário operador, não do cliente, e não carrega `customer_id` | [09:32] Bruno; código: `authenticate` em `src/middlewares/auth.middleware.ts` preenche só `id`, `email` e `role` |

### 1.4 Decisões arquiteturais adotadas

Esta tabela não repete as justificativas: o contexto e os trade-offs estão nos ADRs.

| Decisão [DECISÃO] | Origem | ADR |
|---|---|---|
| Outbox no MySQL, gravada na mesma transação de `changeStatus`, com o filtro aplicado na inserção | [09:08] Larissa, [09:40] Bruno, [09:34] Bruno | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| Worker em processo separado, com polling de 2s, um único worker e `PrismaClient` próprio | [09:10] Larissa, [09:11] Diego, [09:12] Diego, [09:30] Bruno | [ADR-002](adrs/ADR-002-worker-processo-separado-polling.md) |
| 5 tentativas com backoff de 1m/5m/30m/2h/12h, timeout de 10s e DLQ em `webhook_dead_letter` | [09:17] Larissa, [09:42] Diego, [09:18] Diego | [ADR-003](adrs/ADR-003-retry-backoff-e-dlq.md) |
| HMAC-SHA256 sobre o corpo, secret por endpoint e rotação com 24h de grace period | [09:22] Sofia | [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md) |
| Entrega at-least-once, com `X-Event-Id` para deduplicação | [09:26] Larissa | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| Payload enxuto em snapshot na inserção, com os headers `X-Event-Id`, `X-Signature`, `X-Timestamp` e `X-Webhook-Id` | [09:43] Diego, [09:45] Diego, [09:52] Bruno | [ADR-006](adrs/ADR-006-contrato-do-evento-payload-e-headers.md) |
| Reuso dos padrões existentes: módulo em `src/modules/webhooks`, prefixo `WEBHOOK_` e UUID | [09:30] Larissa, [09:29] Larissa, [09:51] Larissa | [ADR-007](adrs/ADR-007-reuso-dos-padroes-existentes.md) |
| Replay só para ADMIN, CRUD aberto a qualquer usuário autenticado e `customer_id` informado na requisição | [09:36] Larissa, [09:37] Sofia, [09:32] Larissa | [ADR-008](adrs/ADR-008-autorizacao-endpoints-e-customer-id.md) |

### 1.5 Benefícios técnicos esperados

- **Consistência entre status e evento:** "se a transação principal commitou, o evento foi registrado, e se ela deu rollback, o evento some junto" ([09:06] Diego).
- **Sem infraestrutura nova:** "Outbox no MySQL existente resolve" ([09:07] Diego, RES-04).
- **Latência dentro do requisito:** "Polling de 2 segundos atende o requisito de 'abaixo de 10 segundos' tranquilo" ([09:09] Diego).
- **Isolamento da API:** um cliente lento não segura o fluxo de pedidos. A chamada HTTP sai da transação, e o timeout é de 10s ([09:42] Diego).
- **Erros sem mudança no middleware:** os erros do módulo passam pelo `errorMiddleware` existente "sem precisar mudar nada" ([09:29] Bruno).

---

## 2. Objetivos técnicos

### 2.1 Objetivos da implementação

| # | Objetivo | Origem |
|---|---|---|
| OBJ-01 | Gerar um evento `order.status_changed` a cada mudança de status de pedido feita por `changeStatus`, de forma atômica com a mudança | RF-01 ([09:00] Marcos); DEC-02 ([09:40] Bruno) |
| OBJ-02 | Entregar o evento por HTTPS ao endpoint cadastrado, assinado com HMAC-SHA256 | DEC-09 ([09:22] Sofia); RES-07 ([09:23] Sofia) |
| OBJ-03 | Retentar as falhas com o backoff definido e levar para a DLQ os eventos que esgotarem as tentativas | DEC-07 ([09:17] Larissa); DEC-08 ([09:18] Diego) |
| OBJ-04 | Expor o CRUD de configuração, a rotação de secret, o histórico de entregas e o replay da DLQ | RF-02, RF-03, RF-05, RF-06, RF-07 |
| OBJ-05 | Seguir os padrões do projeto, sem dependências novas de logging nem infraestrutura nova | DEC-11 ([09:30] Larissa); RES-04 ([09:07] Diego) |

### 2.2 Requisitos funcionais

| ID | Requisito [REQUISITO] | Origem | Componente (§5 e §13) |
|---|---|---|---|
| RF-01 | Notificar o cliente quando o status de um pedido dele muda | [09:00] Marcos | `publishWebhookEvent` e o processador do worker |
| RF-02 | Cadastro por POST com `url` e lista de status. A secret é gerada pela plataforma e devolvida na criação | [09:31] Marcos | CT-01 |
| RF-03 | PATCH para editar, DELETE para remover e GET para listar os webhooks de um customer | [09:33] Bruno | CT-02, CT-03, CT-04 |
| RF-04 | Filtro de eventos: lista de status por webhook | [09:33] Marcos | Campo `events` e `publishWebhookEvent` |
| RF-05 | `GET /webhooks/:id/deliveries` com os últimos 100 envios: sucesso/falha, payload, response e tempo de resposta | [09:34] Marcos | CT-06 |
| RF-06 | Replay manual da DLQ por `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente | [09:18] Diego, [09:35] Diego | CT-07 |
| RF-07 | Endpoint de rotação de secret, com a secret antiga válida por 24h | [09:21] Sofia | CT-05 |
| RF-08 | O replay registra em log quem o executou, para auditoria | [09:36] Sofia | CT-07 e §9 |

### 2.3 Requisitos não funcionais e restrições

| ID | Restrição [REQUISITO] | Origem |
|---|---|---|
| RES-01 | Latência abaixo de 10s | [09:02] Marcos |
| RES-02 | Só outbound | [09:02] Marcos |
| RES-04 | Sem infraestrutura nova: usar o MySQL existente | [09:07] Diego |
| RES-05 | O worker usa o mesmo banco e a mesma stack da API, mas em outro processo | [09:11] Diego |
| RES-06 | A ordem só é garantida por `order_id` e enquanto houver um único worker | [09:13] Larissa |
| RES-07 | A URL precisa ser https. URLs http são recusadas com erro de validação no schema Zod | [09:23] Sofia |
| RES-08 | Payload limitado a 64KB, com erro se ultrapassar | [09:24] Larissa |
| RES-09 | Pelo menos dois dias úteis de revisão de segurança antes do deploy | [09:46] Sofia |
| DEC-19 | Timeout de 10s na chamada HTTP | [09:42] Diego |

### 2.4 Garantias técnicas oferecidas

| Garantia | Limite | Origem |
|---|---|---|
| **Atomicidade:** nenhum status muda sem o evento correspondente, e nenhum evento existe sem a mudança | Só para os status que algum webhook ativo do customer escuta (DEC-17) | [09:40] Bruno, [09:41] Diego, [09:34] Bruno |
| **At-least-once:** o cliente pode receber o mesmo evento mais de uma vez | A deduplicação é responsabilidade do cliente, por `X-Event-Id` | [09:24] Diego, [09:25] Diego |
| **Ordem por pedido** | Só com um único worker, sem garantia de ordem global. Ver também PEND-06 | [09:12] Diego, [09:13] Larissa |
| **Autenticidade e integridade** | HMAC-SHA256 sobre o corpo | [09:22] Sofia |
| **Fim definido para cada evento** | Entregue ou levado para a DLQ, nunca pendente para sempre | [09:15] Diego |

---

## 3. Escopo e exclusões

### 3.1 Funcionalidades contempladas

- Geração do evento de outbox em `changeStatus` (DEC-02 e DEC-17).
- Worker em processo separado, com polling de 2s, entrega assinada, retry com backoff, timeout e DLQ (DEC-03 a DEC-09 e DEC-19).
- CRUD de configuração, rotação de secret, histórico de entregas e replay da DLQ (RF-02 a RF-08).
- Validação de https (RES-07) e do limite de 64KB (RES-08).

### 3.2 Componentes

**Novos** (todos **[PROPOSTA PROP-07]**, exceto quando o nome foi dito na reunião):

| Componente | Caminho proposto | Base |
|---|---|---|
| Módulo de webhooks | `src/modules/webhooks/` | DEC-13 ([09:27] Bruno) |
| Routes, Controller, Service, Repository, Schemas | `webhook.routes.ts`, `webhook.controller.ts`, `webhook.service.ts`, `webhook.repository.ts`, `webhook.schemas.ts` | DEC-13; padrão de `src/modules/orders/` |
| Publicação do evento | `webhook.publisher.ts`, com a função `publishWebhookEvent(tx, order, fromStatus, toStatus)` (assinatura dita na reunião) | DEC-18 ([09:41] Bruno) |
| Assinatura e geração de secret | `webhook.signature.ts` | DEC-09 |
| Regras de retry | `webhook.retry.ts`, no formato de `order.status.ts` (funções puras de regra) | DEC-07 |
| Processador do worker | `src/modules/webhooks/webhook.worker.ts` **ou** `webhook.processor.ts`. O nome está em aberto (TEC-11, **PEND-16**). Neste documento ele aparece como "processador", com a classe `WebhookProcessor` | [09:28] Bruno |
| Entry-point do worker | `src/worker.ts` e o script `npm run worker` | TEC-05 ([09:11] Larissa) |
| Tabelas | `webhooks`, `webhook_outbox`, `webhook_deliveries` e `webhook_dead_letter`. Os nomes `webhook_outbox` e `webhook_dead_letter` foram ditos na reunião ([09:06] Diego, [09:18] Diego) | §6 |
| Classes de erro `WEBHOOK_*` | Em `src/shared/errors/http-errors.ts` | DEC-12; padrão de `InvalidStatusTransitionError` |

**Existentes que serão modificados:**
- `src/modules/orders/order.service.ts`
- `src/app.ts`
- `src/routes/index.ts`
- `src/shared/errors/http-errors.ts`
- `src/shared/errors/index.ts`
- `src/shared/logger/index.ts`
- `prisma/schema.prisma`
- `package.json`
- `tests/setup.ts`

O detalhe de cada alteração está na §12.

**Responsabilidades do módulo `webhooks`:**
- manter a configuração dos webhooks;
- gerar o evento dentro da transação de pedidos;
- entregar, assinar, retentar e mandar para a DLQ;
- expor o histórico de entregas e o replay.

O módulo **não** altera regras de transição de status, de estoque ou de autenticação.

### 3.3 Exclusões

Os itens abaixo não fazem parte do desenho técnico e não aparecem em outras seções como proposta.

| # | Item excluído | Classificação | Motivo registrado | Referência |
|---|---|---|---|---|
| EXC-01 | Arquivamento das linhas entregues da outbox (cerca de 30 dias) e política de retenção ligada a ele | Fora do escopo / adiado (ADI-03) | "fora do escopo dessa feature" | [09:08] Diego |
| EXC-02 | Vários workers em paralelo | Adiado (ADI-02) | "isso é problema do futuro, não agora" | [09:13] Diego |
| EXC-03 | Mecanismos de concorrência para vários workers (particionar por `order_id`, lock pessimista) | Adiado (ADI-02) | Idem | [09:13] Diego |
| EXC-04 | Email como fallback depois de falhas seguidas | Adiado (ADI-01) | "Talvez próxima fase, depois que a gente medir o impacto" | [09:37] Larissa, [09:48] Larissa |
| EXC-05 | Rate limiting de saída | Não decidido, fica em observação (ABE-01) | "A gente observa e implementa se virar problema" | [09:39] Diego, [09:39] Larissa, [09:48] Larissa |
| EXC-06 | Dashboard ou painel visual para o cliente | Fora do escopo (DESC-11) | "Painel é projeto separado do time de frontend" | [09:40] Larissa, [09:48] Larissa |
| EXC-07 | Webhooks inbound | Fora do escopo (RES-02) | "Só saindo da gente pra eles" | [09:02] Marcos |
| EXC-08 | Endurecer as permissões do CRUD | Adiado (ADI-04) | "Mais pra frente a gente pode endurecer" | [09:37] Sofia |
| EXC-09 | Disparo síncrono dentro do service de orders | Descartado (DESC-01) | Transação pesada, e não há como desfazer a mudança se o cliente estiver fora | [09:04] Bruno, [09:06] Diego |
| EXC-10 | Redis Streams ou Redis Cluster | Descartado (DESC-02) | "overengineering" | [09:07] Larissa, [09:07] Diego |
| EXC-11 | Trigger do banco para tornar o worker reativo | Descartado (DESC-03) | Sem listener nativo, e o polling de 2s basta | [09:09] Diego |
| EXC-12 | Worker no processo da API | Descartado | "se a API reinicia, perde o worker" | [09:11] Diego |
| EXC-13 | Retry indefinido | Descartado (DESC-04) | "evento ficar pendurado pra sempre" | [09:15] Diego |
| EXC-14 | 3 tentativas | Descartado (DESC-05) | "3 é pouco" | [09:16] Diego |
| EXC-15 | DLQ só como "failed" na própria outbox, sem tabela separada | Descartado (DESC-06) | Leitura mais limpa da outbox, além de evidência para debug. Ver DIV-05 | [09:17] Larissa, [09:18] Diego |
| EXC-16 | Secret global da plataforma | Descartado (DESC-07) | "se vaza uma, vaza tudo" | [09:21] Sofia |
| EXC-17 | Truncar payloads acima do limite | Descartado (DESC-08) | "Eu sou a favor de erra" | [09:23] Sofia, [09:24] Larissa |
| EXC-18 | Exactly-once | Descartado (DESC-09) | "muito mais complexo" | [09:25] Diego |
| EXC-19 | Items do pedido no payload | Descartado (DESC-10) | "Não manda items pra não inflar" | [09:43] Diego |
| EXC-20 | Injetar o repository inteiro no `OrderService` | Descartado (DESC-12) | "Não precisa injetar repository inteiro" | [09:41] Diego |
| EXC-21 | Guardar só o `order_id` e renderizar o payload no envio | Descartado (DESC-13) | "Senão tem caso esquisito" | [09:51] Bruno, [09:52] Larissa |
| EXC-22 | Id auto incremental na outbox | Descartado (DESC-14) | "Tudo é uuid" | [09:51] Diego, [09:51] Larissa |
| EXC-23 | `customer_id` implícito no JWT | Descartado (MUD-01) | "o JWT atual é do usuário operador" | [09:31] Marcos, [09:32] Bruno, [09:32] Larissa |
| EXC-24 | Jitter no backoff, prevenção de SSRF, distributed tracing e alertas operacionais | Fora do desenho: não discutidos na reunião | Não há fala que os aprove | — (ausência de fala; ver §8, §9 e §10) |

---

## 4. Arquitetura e fluxos detalhados

### 4.1 Visão de componentes

```mermaid
flowchart LR
  subgraph API["Processo API (src/server.ts) [EXISTENTE + alterações]"]
    OR["PATCH /api/v1/orders/:id/status<br/>OrderController.changeStatus"] --> OS["OrderService.changeStatus<br/>prisma.$transaction(tx)"]
    OS --> PUB["publishWebhookEvent(tx, ...)<br/>[PROPOSTA]"]
    WR["/api/v1/webhooks/*<br/>/api/v1/admin/webhooks/*<br/>[PROPOSTA]"] --> WS["WebhookService"]
  end
  subgraph DB["MySQL existente"]
    T1[(orders / order_status_history / products)]
    T2[(webhooks)]
    T3[(webhook_outbox)]
    T4[(webhook_deliveries)]
    T5[(webhook_dead_letter)]
  end
  subgraph WK["Processo Worker (src/worker.ts) [PROPOSTA]"]
    LOOP["loop de polling 2s"] --> PROC["WebhookProcessor"]
  end
  OS --> T1
  PUB --> T2
  PUB --> T3
  WS --> T2
  WS --> T4
  WS --> T5
  WS --> T3
  PROC --> T3
  PROC --> T4
  PROC --> T5
  PROC -- "HTTPS POST + HMAC<br/>timeout 10s" --> CLI["Endpoint do cliente"]
```

### 4.2 Máquina de estados da outbox

Os estados vêm de TEC-03: "pendente, processando, falhou, entregue" ([09:08] Diego). Os nomes do enum (`PENDING`, `PROCESSING`, `FAILED`, `DELIVERED`) são **[PROPOSTA PROP-03]**, seguindo o padrão de enums em inglês de `OrderStatus`. O uso de `FAILED` junto com a tabela de DLQ está explicado em DIV-05 e PEND-10.

```mermaid
stateDiagram-v2
  [*] --> PENDING: publishWebhookEvent (na transação de changeStatus)
  PENDING --> PROCESSING: worker seleciona no ciclo de polling
  PROCESSING --> DELIVERED: resposta 2xx
  PROCESSING --> PENDING: falha e ainda há intervalo de backoff (attempts++, nextAttemptAt)
  PROCESSING --> FAILED: falha sem intervalo restante (cópia em webhook_dead_letter)
  FAILED --> PENDING: replay ADMIN (POST /admin/webhooks/dead-letter/:id/replay)
  DELIVERED --> [*]
```

| Estado | Significado | Quem escreve |
|---|---|---|
| `PENDING` | Aguarda envio. `nextAttemptAt` indica quando ele pode ser selecionado | `publishWebhookEvent`, o processador (retry) e o replay |
| `PROCESSING` | Selecionado pelo worker no ciclo atual | Processador |
| `DELIVERED` | O cliente respondeu 2xx (PROP-15) | Processador |
| `FAILED` | Tentativas esgotadas. O evento foi copiado para `webhook_dead_letter` | Processador |

### 4.3 FL-01: Geração do evento e criação na outbox (dentro de `changeStatus`)

- **Gatilho:** `PATCH /api/v1/orders/:id/status` → `OrderController.changeStatus` → `OrderService.changeStatus` [EXISTENTE].
- **Componentes:** `OrderService.changeStatus` [EXISTENTE, alterado] e `publishWebhookEvent` [PROPOSTA, assinatura de DEC-18].
- **Limite transacional:** a mesma `prisma.$transaction(async (tx) => …)` que já existe em `changeStatus` ([09:40] Bruno, DEC-02). A função recebe o `tx` ([09:41] Bruno, [09:41] Diego).

```mermaid
sequenceDiagram
  participant C as OrderController.changeStatus
  participant S as OrderService.changeStatus
  participant TX as prisma.$transaction(tx)
  participant P as publishWebhookEvent
  C->>S: changeStatus(id, {toStatus, reason}, userId)
  S->>TX: início da transação
  TX->>TX: findUnique(order + items), canTransition, debit/replenishStock
  TX->>TX: order.update(status) + orderStatusHistory.create
  S->>P: publishWebhookEvent(tx, order, from, to)
  P->>TX: webhook.findMany({customerId, active: true})
  alt nenhum webhook escuta "to" (DEC-17)
    P-->>S: retorna sem inserir
  else há webhooks que escutam "to"
    P->>TX: webhookOutbox.create (1 linha por webhook, PROP-01)
  end
  TX->>TX: findUnique(refreshed)
  TX-->>S: commit (ou rollback se qualquer passo lançar)
  S-->>C: 200 + pedido atualizado
```

**Sequência:**
1. Os passos existentes de `changeStatus` não mudam: carregar, validar, mexer no estoque, atualizar e gravar o histórico.
2. **Novo:** depois de `tx.orderStatusHistory.create(...)` e antes da releitura `refreshed`, `changeStatus` chama `await publishWebhookEvent(tx, order, from, to)`. **[PROPOSTA PROP-22]**: a função é importada direto em `order.service.ts`. O construtor de `OrderService` e `buildControllers` não mudam, já que se trata de uma "função pura recebendo o tx" ([09:41] Diego).
3. `publishWebhookEvent`:
   1. Busca os webhooks **ativos** do `order.customerId` (`tx.webhook.findMany`). O campo "estado ativo" vem de TEC-06 ([09:21] Bruno, [09:21] Sofia).
   2. Mantém só os que têm `toStatus` na lista `events` (RF-04, [09:33] Marcos).
   3. Se não sobrar nenhum, **não insere nada** ([09:34] Bruno, DEC-17).
   4. Para cada webhook restante, monta o payload já renderizado ([09:52] Larissa, DEC-22) e grava uma linha em `webhook_outbox` com `status = PENDING`, `attempts = 0` e `nextAttemptAt = now()`. O id é um UUID gerado na inserção, que também é o `event_id` ([09:25] Diego; **[PROPOSTA PROP-02]**).
4. Antes de gravar, o tamanho do payload é verificado contra o limite de 64KB (RES-08). O ponto e o efeito dessa verificação são **[PENDÊNCIA PEND-04]**.

**Validações:**
- O customer vem de `order.customerId`, que já existe no pedido.
- A lista `events` é validada na gravação do webhook (CT-01). Ver PROP-04.

**Sucesso:** o commit grava ao mesmo tempo o status, o histórico e as N linhas da outbox.

**Falha:** qualquer exceção dentro de `publishWebhookEvent` (erro do Prisma, por exemplo) desfaz a transação inteira: status, histórico e estoque. "Se a outbox falhar de inserir, rollback" ([09:40] Bruno). O erro chega ao `errorMiddleware` [EXISTENTE] e vira 500 `INTERNAL_SERVER_ERROR`, a menos que seja um `AppError`.

**Resultado esperado:** um pedido com status novo tem uma linha `PENDING` por webhook interessado. Um rollback não deixa linha nenhuma.

**Pseudocódigo [PROPOSTA]:**

```ts
// src/modules/orders/order.service.ts (trecho de changeStatus) — alteração proposta
await tx.orderStatusHistory.create({ data: { orderId: id, fromStatus: from, toStatus: to, changedById: userId, reason: input.reason ?? null } });
await publishWebhookEvent(tx, order, from, to); // NOVO (DEC-02, DEC-18)
const refreshed = await tx.order.findUnique({ /* inalterado */ });
```

```ts
// src/modules/webhooks/webhook.publisher.ts — proposto
import type { Order, OrderStatus, Prisma } from '@prisma/client';
import { v4 as uuidv4 } from 'uuid'; // dependência já existente (COD-27)

export const WEBHOOK_EVENT_TYPE = 'order.status_changed'; // [09:43] Diego
export const WEBHOOK_MAX_PAYLOAD_BYTES = 64 * 1024;      // [09:24] Larissa (RES-08)

export async function publishWebhookEvent(
  tx: Prisma.TransactionClient,
  order: Pick<Order, 'id' | 'orderNumber' | 'customerId' | 'totalCents'>,
  fromStatus: OrderStatus,
  toStatus: OrderStatus,
): Promise<void> {
  const webhooks = await tx.webhook.findMany({ where: { customerId: order.customerId, active: true } });
  const targets = webhooks.filter((w) => parseEvents(w.events).includes(toStatus));
  if (targets.length === 0) return; // DEC-17: "nem insere"

  const timestamp = new Date().toISOString(); // PROP-26
  for (const webhook of targets) {
    const eventId = uuidv4();                 // PROP-02: id da outbox = event_id
    const payload = buildOrderStatusChangedPayload({ eventId, timestamp, order, fromStatus, toStatus });
    assertPayloadWithinLimit(payload);        // RES-08 — efeito em PEND-04
    await tx.webhookOutbox.create({
      data: { id: eventId, webhookId: webhook.id, orderId: order.id, eventType: WEBHOOK_EVENT_TYPE, payload },
    });
  }
}
```

### 4.4 FL-02: Identificação e seleção dos eventos pelo worker

- **Gatilho:** o loop do processo `src/worker.ts` a cada 2 segundos ([09:09] Diego, [09:10] Larissa, DEC-03).
- **Componentes:** `src/worker.ts` [PROPOSTA] e `WebhookProcessor.runCycle()` [PROPOSTA].

**Sequência [PROPOSTA PROP-16]:**
1. `findMany` em `webhook_outbox` com `status = PENDING` e `nextAttemptAt <= now`, ordenado por `createdAt ASC`, com `take = 10`. Isso implementa a fala "lê só os pendentes em batch pequeno" e "busca os eventos pendentes mais antigos" ([09:08] Diego, [09:09] Diego). O tamanho 10 é proposta, porque a reunião só disse "batch pequeno".
2. `updateMany` dos ids selecionados para `PROCESSING`, com a condição `status = PENDING`.
3. Os eventos são processados **sequencialmente**, na ordem de `createdAt`, pelo FL-03. Isso preserva a ordem por pedido enquanto houver um único worker ([09:12] Diego).
4. Ao fim do ciclo, o worker espera 2s e recomeça.

**Concorrência e duplicidade:**
- Roda **uma única instância** do worker ([09:12] Diego, DEC-06).
- Não há lock, partição nem nenhum mecanismo para vários workers (EXC-02, EXC-03).
- O estado `PROCESSING` só marca o que está em andamento dentro do ciclo.
- Rodar duas instâncias ao mesmo tempo **não é suportado**. Essa é uma premissa operacional (PREM-02) e aparece como risco na §16.

**Resultado esperado:** com o cliente respondendo, um evento é entregue no máximo cerca de 2s depois do commit, somados ao tempo de envio dos eventos anteriores do mesmo batch. O limite de RES-01 é 10s.

### 4.5 FL-03: Entrega do webhook

- **Gatilho:** o evento selecionado no FL-02.
- **Componentes:** `WebhookProcessor.process(event)`, `signPayload` (`webhook.signature.ts`) e o cliente HTTP (`fetch` nativo do Node, **[PROPOSTA PROP-12]**).

```mermaid
sequenceDiagram
  participant W as WebhookProcessor
  participant DB as MySQL
  participant CL as Endpoint do cliente
  W->>DB: carrega webhook (url, secret) do evento
  W->>W: body = JSON.stringify(payload snapshot)
  W->>W: X-Signature = HMAC-SHA256(secret, body)
  W->>CL: POST url (headers X-Event-Id, X-Signature, X-Timestamp, X-Webhook-Id, Content-Type) — timeout 10s
  alt 2xx
    W->>DB: $transaction[ delivery(success) , outbox → DELIVERED ]
  else não-2xx / erro de rede / timeout
    W->>DB: delivery(falha) + FL-05 (retry) ou FL-06 (DLQ)
  end
```

**Sequência:**
1. Carrega o webhook pelo `webhookId` do evento. Os campos `url` e `secret` vêm de TEC-06.
2. Serializa o payload snapshot (`JSON.stringify`). O mesmo texto é assinado e enviado. A assinatura é "sobre o corpo do request" ([09:22] Sofia).
3. Monta os headers do contrato CT-08 (DEC-21).
4. Faz o POST com `signal: AbortSignal.timeout(10_000)` ([09:42] Diego, DEC-19) e mede `durationMs`.
5. Grava uma linha em `webhook_deliveries` com o resultado, para atender RF-05 (**[PROPOSTA PROP-17]**: uma linha por tentativa).

**Classificação da resposta [PROPOSTA PROP-15]:**
- Sucesso = status HTTP 2xx.
- Falha = qualquer outra resposta, erro de rede ou TLS, ou timeout.

A reunião só fixou explicitamente que "Cliente lento que não responde em 10s a gente trata como falha e marca pra retry" ([09:42] Diego). A regra de 2xx é uma proposta.

### 4.6 FL-04: Resposta bem-sucedida

- **Condição:** status HTTP 2xx.
- **Operações** (uma transação curta, no formato de lote `$transaction([...])` [EXISTENTE] usado em `OrderRepository.list`):
  - `webhookDelivery.create({ success: true, statusCode, responseBody, durationMs, attempt })`;
  - `webhookOutbox.update({ status: DELIVERED, deliveredAt: now, attempts: attempts + 1 })`.
- **Resultado:** o evento sai da seleção do FL-02. O arquivamento das linhas entregues está fora do escopo (EXC-01).

### 4.7 FL-05: Falha, retry e backoff

- **Condição:** falha (PROP-15) e ainda há intervalo no cronograma.
- **Cronograma [DECISÃO]:** "5 tentativas, backoff 1m/5m/30m/2h/12h" ([09:17] Larissa, DEC-07).
- **[PENDÊNCIA PEND-02]:** a reunião lista **cinco intervalos** e fala em "5 tentativas". Diego descreveu a progressão como "Total de quase 15 horas entre primeira falha e última tentativa" ([09:17] Diego). Para usar os cinco intervalos ditos, este FDD faz o envio inicial seguido de **uma retentativa depois de cada intervalo**, nesta ordem:
  - envio 1 (inicial) falha → aguarda 1m;
  - envio 2 falha → aguarda 5m;
  - envio 3 falha → aguarda 30m;
  - envio 4 falha → aguarda 2h;
  - envio 5 falha → aguarda 12h;
  - envio 6 falha → DLQ.

  Precisa ser confirmado se "5 tentativas" quer dizer 5 retentativas (o que dá 6 envios) ou 5 envios no total. Na segunda leitura, o intervalo de 12h nunca seria usado. A constante fica isolada em `webhook.retry.ts`, para que o ajuste seja de uma linha.

**Operações [PROPOSTA PROP-05]:**

```ts
// src/modules/webhooks/webhook.retry.ts — proposto (mesmo estilo de order.status.ts)
export const WEBHOOK_BACKOFF_SCHEDULE_MS = [
  1 * 60_000, 5 * 60_000, 30 * 60_000, 2 * 3_600_000, 12 * 3_600_000,
] as const; // [09:17] Larissa — interpretação de contagem em PEND-02

/** attemptsMade = envios já feitos, incluindo o que acabou de falhar */
export function nextAttemptAt(attemptsMade: number, now: Date): Date | null {
  const delay = WEBHOOK_BACKOFF_SCHEDULE_MS[attemptsMade - 1];
  return delay === undefined ? null : new Date(now.getTime() + delay); // null → DLQ (FL-06)
}
```

Em uma única `$transaction([...])`:
- `webhookDelivery.create({ success: false, statusCode?, errorCode, durationMs, attempt })`;
- `webhookOutbox.update({ status: PENDING, attempts: attemptsMade, nextAttemptAt, lastError })`.

**Jitter:** não definido na reunião e não aplicado (EXC-24).

**Resultado:** o evento volta a ser selecionável no FL-02 quando chegar `nextAttemptAt`.

### 4.8 FL-06: Encaminhamento para a DLQ

- **Condição:** falha, e `nextAttemptAt(...)` retorna `null`.
- **Operações** (uma `$transaction([...])`):
  1. `webhookDelivery.create({ success: false, ... })`.
  2. `webhookDeadLetter.create({ outboxId, webhookId, payload, failureReason, failedAt })`. A tabela separada guarda "a payload, motivo da falha e timestamp" ([09:18] Diego, DEC-08). O `failureReason` usa o código `WEBHOOK_MAX_ATTEMPTS_EXCEEDED` mais o último erro (§7).
  3. `webhookOutbox.update({ status: FAILED, attempts, lastError })`. Ver DIV-05 e PEND-10.
- **Log:** `webhook_dead_lettered` em nível `warn` (§9).
- **Resultado:** o evento só volta a ser enviado por replay manual ([09:18] Diego).

### 4.9 FL-07: Replay manual da DLQ

- **Gatilho:** `POST /api/v1/admin/webhooks/dead-letter/:id/replay` (CT-07), feito por um usuário com role ADMIN ([09:36] Larissa, DEC-14).
- **Sequência [PROPOSTA PROP-18]:**
  1. `authenticate` → `requireRole('ADMIN')` [EXISTENTE] → `validate({ params })`.
  2. Carrega a linha da DLQ. Se não existir, retorna 404 `WEBHOOK_DEAD_LETTER_NOT_FOUND`. Se `replayedAt` já estiver preenchido, retorna 409 `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`.
  3. Em `prisma.$transaction(async (tx) => …)`:
     - `webhookOutbox.update({ where: { id: outboxId }, data: { status: PENDING, attempts: 0, nextAttemptAt: now, lastError: null } })`. Isso é o "Recoloca na outbox como pendente" ([09:18] Diego). O evento mantém o mesmo id e, portanto, o mesmo `X-Event-Id`, o que é coerente com a deduplicação do cliente ([09:25] Diego).
     - `webhookDeadLetter.update({ replayedAt: now, replayedById: req.user.id })`.
  4. Log de auditoria `webhook_dead_letter_replayed`, com `userId`, `deadLetterId` e `eventId` ([09:36] Sofia, RF-08).
- **Resultado:** o evento volta ao FL-02 com o cronograma de retry completo.

### 4.10 FL-08: Idempotência

- **Na entrega:** o `event_id` (= id da linha da outbox, PROP-02) é igual em todas as retentativas e no replay. O cliente deduplica por `X-Event-Id` ([09:25] Diego, [09:26] Larissa, DEC-10). Exactly-once foi descartado (EXC-18).
- **Na API:** os endpoints de escrita não têm chave de idempotência. Isso não foi discutido e não é adicionado. Repetir um `POST` de cadastro cria outro webhook. Um replay repetido é barrado por `replayedAt` (409).

### 4.11 FL-09: Recuperação após falha ou interrupção

| Cenário | Comportamento | Classificação |
|---|---|---|
| A API reinicia | O worker não é afetado, porque roda em outro processo ([09:11] Diego). Os eventos já gravados continuam na outbox | [DECISÃO] |
| O worker para e reinicia | Os eventos `PENDING` continuam no MySQL e são selecionados no primeiro ciclo depois da volta | Consequência de DEC-01 e DEC-03 |
| O worker recebe `SIGINT`/`SIGTERM` | **[PROPOSTA PROP-23]:** o processador termina o evento em andamento, não começa outro ciclo e chama `prisma.$disconnect()`, como no `shutdown` de `src/server.ts` [EXISTENTE] | Proposta |
| O worker cai com eventos em `PROCESSING` (crash, kill -9) | **[PENDÊNCIA PEND-05]:** a reunião não definiu como esses eventos voltam para `PENDING`. A entrega at-least-once ([09:24] Diego) admite reenvio. Qualquer solução precisa respeitar DEC-06 (um único worker), sem mecanismos de vários workers | Pendência |
| O banco fica indisponível | O ciclo lança erro. O worker registra `webhook_worker_cycle_failed` e tenta de novo no ciclo seguinte (**[PROPOSTA PROP-16]**) | Proposta |

### 4.12 FL-10: Ordem de entrega

- Com um único worker e seleção por `createdAt ASC`, "o cliente recebe em ordem" ([09:12] Diego).
- **[PENDÊNCIA PEND-06]:** se o evento A de um pedido entra em backoff, o evento B do mesmo pedido (mais novo, `PENDING`, com `nextAttemptAt <= now`) pode ser entregue antes de A. A reunião não tratou essa interação entre retry e ordem. Nenhum bloqueio por pedido é introduzido.

---

## 5. Contratos públicos

### 5.1 Convenções [EXISTENTE] e propostas

- **Prefixo:** todas as rotas ficam sob `/api/v1` (`src/app.ts` e `src/routes/index.ts`). O replay, dito como "Tipo um POST /admin/webhooks/dead-letter/:id/replay" ([09:18] Diego), fica em `/api/v1/admin/webhooks/...` (**[PROPOSTA PROP-08]**, DIV-04).
- **Autenticação:** `Authorization: Bearer <JWT>`, verificado por `authenticate` (`src/middlewares/auth.middleware.ts`). A falta do header gera 401 `UNAUTHORIZED`.
- **Formato de sucesso:** o próprio objeto, sem envelope. Listas vêm em `{ data: [...] }`. **[PROPOSTA PROP-09]**: as listagens desta feature não são paginadas: a de deliveries tem o limite fixo de 100 (RF-05), e paginação não foi discutida.
- **Formato de erro [EXISTENTE]:** `{ "error": { "code", "message", "details?" } }`, gerado por `errorMiddleware`. Uma falha de `validate(...)` gera 400 `VALIDATION_ERROR`, com `details: [{ path, message }]`.
- **Campos JSON da API REST:** camelCase, como as respostas existentes, que serializam os modelos Prisma. O **payload enviado ao cliente** (CT-08) usa os nomes ditos na reunião, em snake_case ([09:43] Diego). Ver DIV-02.
- **Autorização:**
  - CT-01 a CT-06 aceitam qualquer usuário autenticado ([09:37] Sofia, DEC-15; PREM-03 para CT-06).
  - CT-07 exige ADMIN ([09:36] Larissa).
  - Nenhum endpoint verifica se o usuário "representa" o customer, porque não há vínculo `User`↔`Customer` no schema (ver §16 e PEND-14).

### 5.2 Origem do `customer_id` [PENDÊNCIA PEND-01]

"o customer_id é passado no body ou no path. Não vem do JWT" ([09:32] Larissa). A reunião não escolheu entre body e path, como também registra o [ADR-008](adrs/ADR-008-autorizacao-endpoints-e-customer-id.md), e este FDD **não** escolhe. Os endpoints que dependem do `customer_id` (CT-01 e CT-02) aparecem nas duas variantes. Os demais trabalham com o `:id` do webhook, que já carrega o `customerId`.

| Endpoint | Variante A: body | Variante B: path |
|---|---|---|
| Cadastro | `POST /api/v1/webhooks` com `customerId` no body | `POST /api/v1/customers/:customerId/webhooks` |
| Listagem | GET não tem body convencional. A forma (path ou query) também depende de PEND-01 | `GET /api/v1/customers/:customerId/webhooks` |

Na variante B, o router precisa ser montado em `buildApiRouter` antes de `router.use('/customers', ...)`, ou usar `Router({ mergeParams: true })`.

### 5.3 CT-01: Cadastrar webhook (RF-02, RF-04, RES-07)

| Item | Especificação |
|---|---|
| Método e rota | `POST /api/v1/webhooks` (variante A) ou `POST /api/v1/customers/:customerId/webhooks` (variante B) |
| Responsabilidade | Cria a configuração e gera a secret ([09:31] Marcos) |
| Auth | `authenticate`, qualquer role ([09:37] Sofia) |
| Headers | `Authorization` (obrigatório) e `Content-Type: application/json` |
| Validação (`webhook.schemas.ts`, **PROP-04**) | `url`: `z.string().url()` com refine `startsWith('https://')` ([09:23] Sofia). `events`: `z.array(z.nativeEnum(OrderStatus)).min(1)`. `customerId`: `z.string().uuid()` (no body ou no params, conforme PEND-01) |
| Regras | O customer precisa existir. Se não existir, retorna 404 `WEBHOOK_CUSTOMER_NOT_FOUND`. A secret é gerada pela plataforma (**PROP-13**) e devolvida **só** nesta resposta e na rotação (**PROP-19**) |
| Sucesso | 201 |
| Erros | 400 `VALIDATION_ERROR` (incluindo URL http, ver PEND-09), 401 `UNAUTHORIZED`, 404 `WEBHOOK_CUSTOMER_NOT_FOUND` |
| Idempotência | Não idempotente |

Request (variante A):

```http
POST /api/v1/webhooks HTTP/1.1
Authorization: Bearer <JWT>
Content-Type: application/json

{
  "customerId": "3f2b8c1e-6d4a-4f7b-9a10-2c5e8d7f1a23",
  "url": "https://integracao.atlas.example/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"]
}
```

Response 201:

```json
{
  "id": "b1e4c7d2-0a9f-4e6b-8c3d-5f2a1b7e9c40",
  "customerId": "3f2b8c1e-6d4a-4f7b-9a10-2c5e8d7f1a23",
  "url": "https://integracao.atlas.example/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
  "createdAt": "2026-11-05T12:00:00.000Z",
  "updatedAt": "2026-11-05T12:00:00.000Z"
}
```

Response 400 (URL http, formato [EXISTENTE] de `validate`):

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Validation failed", "details": [{ "path": "url", "message": "URL must use https" }] } }
```

### 5.4 CT-02: Listar webhooks de um customer (RF-03)

| Item | Especificação |
|---|---|
| Método e rota | `GET /api/v1/customers/:customerId/webhooks` (variante B). Na variante A, a forma depende de PEND-01 |
| Auth | `authenticate`, qualquer role |
| Validação | `customerId`: `z.string().uuid()` |
| Sucesso | 200, com `{ data: Webhook[] }` ordenado por `createdAt` desc. **Sem** `secret` nem `previousSecret` (PROP-19) |
| Erros | 400 `VALIDATION_ERROR`, 401 `UNAUTHORIZED`, 404 `WEBHOOK_CUSTOMER_NOT_FOUND` |

Request (variante B; na variante A, a forma da listagem depende de PEND-01):

```http
GET /api/v1/customers/3f2b8c1e-6d4a-4f7b-9a10-2c5e8d7f1a23/webhooks HTTP/1.1
Authorization: Bearer <JWT>
```

Response 200:

```json
{
  "data": [
    {
      "id": "b1e4c7d2-0a9f-4e6b-8c3d-5f2a1b7e9c40",
      "customerId": "3f2b8c1e-6d4a-4f7b-9a10-2c5e8d7f1a23",
      "url": "https://integracao.atlas.example/webhooks/pedidos",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-11-05T12:00:00.000Z",
      "updatedAt": "2026-11-05T12:00:00.000Z"
    }
  ]
}
```

### 5.5 CT-03: Editar webhook (RF-03)

| Item | Especificação |
|---|---|
| Método e rota | `PATCH /api/v1/webhooks/:id` |
| Auth | `authenticate`, qualquer role |
| Validação | `id`: uuid. Body com pelo menos um destes campos: `url` (https), `events` (lista não vazia de `OrderStatus`) e `active` (boolean). Os campos editáveis vêm de TEC-06 e RF-04 (**PROP-09**). A secret não é editável: muda só pela rotação (CT-05) |
| Sucesso | 200, com o webhook atualizado, sem secret |
| Erros | 400 `VALIDATION_ERROR`, 401 `UNAUTHORIZED`, 404 `WEBHOOK_NOT_FOUND` |
| Efeito | Os eventos já gravados na outbox não mudam. Eles são snapshots ([09:52] Larissa). O efeito de `active: false` sobre eventos pendentes é PEND-08 |

Request:

```http
PATCH /api/v1/webhooks/b1e4c7d2-0a9f-4e6b-8c3d-5f2a1b7e9c40 HTTP/1.1
Authorization: Bearer <JWT>
Content-Type: application/json

{ "events": ["PAID", "SHIPPED", "DELIVERED", "CANCELLED"] }
```

Response 200:

```json
{
  "id": "b1e4c7d2-0a9f-4e6b-8c3d-5f2a1b7e9c40",
  "customerId": "3f2b8c1e-6d4a-4f7b-9a10-2c5e8d7f1a23",
  "url": "https://integracao.atlas.example/webhooks/pedidos",
  "events": ["PAID", "SHIPPED", "DELIVERED", "CANCELLED"],
  "active": true,
  "createdAt": "2026-11-05T12:00:00.000Z",
  "updatedAt": "2026-11-06T09:30:00.000Z"
}
```

### 5.6 CT-04: Remover webhook (RF-03)

| Item | Especificação |
|---|---|
| Método e rota | `DELETE /api/v1/webhooks/:id` |
| Auth | `authenticate`, qualquer role |
| Sucesso | 204, sem corpo. Mesmo padrão de `OrderController.delete` [EXISTENTE] |
| Erros | 400 `VALIDATION_ERROR`, 401 `UNAUTHORIZED`, 404 `WEBHOOK_NOT_FOUND` |
| Semântica | **[PENDÊNCIA PEND-07]:** a reunião só disse "DELETE pra remover" ([09:33] Bruno). Não ficou definido o que acontece com os eventos `PENDING`, o histórico de entregas e as linhas da DLQ ligadas ao webhook. A escolha determina o `onDelete` das relações (§6) |

Request:

```http
DELETE /api/v1/webhooks/b1e4c7d2-0a9f-4e6b-8c3d-5f2a1b7e9c40 HTTP/1.1
Authorization: Bearer <JWT>
```

Response 204 (sem corpo):

```http
HTTP/1.1 204 No Content
```

### 5.7 CT-05: Rotacionar secret (RF-07, DEC-09)

| Item | Especificação |
|---|---|
| Método e rota | `POST /api/v1/webhooks/:id/rotate-secret` (**PROP-08**). A reunião pediu um "Endpoint pro cliente conseguir pedir nova secret pela API" ([09:21] Sofia), sem dar nome à rota |
| Auth | `authenticate`, qualquer role (CRUD, DEC-15) |
| Regras | Gera uma nova `secret`. A secret anterior vai para `previousSecret`, com `previousSecretExpiresAt = now + 24h` ([09:21] Sofia). Depois disso, "a antiga morre". **[PENDÊNCIA PEND-03]:** a reunião não definiu como o worker assina durante as 24h (com a nova, com a antiga ou com as duas) nem o que acontece se houver outra rotação dentro da janela |
| Sucesso | 200 |
| Erros | 400 `VALIDATION_ERROR`, 401 `UNAUTHORIZED`, 404 `WEBHOOK_NOT_FOUND` |
| Idempotência | Não idempotente: cada chamada gera outra secret |

Request (sem corpo):

```http
POST /api/v1/webhooks/b1e4c7d2-0a9f-4e6b-8c3d-5f2a1b7e9c40/rotate-secret HTTP/1.1
Authorization: Bearer <JWT>
```

Response 200:

```json
{
  "id": "b1e4c7d2-0a9f-4e6b-8c3d-5f2a1b7e9c40",
  "secret": "2c26b46b68ffc68ff99b453c1d30413413422d706483bfa0f98a5e886266e7ae",
  "previousSecretExpiresAt": "2026-11-07T10:00:00.000Z"
}
```

### 5.8 CT-06: Histórico de entregas (RF-05)

| Item | Especificação |
|---|---|
| Método e rota | `GET /api/v1/webhooks/:id/deliveries` ([09:34] Marcos) |
| Auth | `authenticate`, qualquer role (PREM-03) |
| Regras | Devolve os **últimos 100** registros de `webhook_deliveries` do webhook, ordenados por `createdAt` desc ([09:34] Marcos). Cada item traz sucesso/falha, payload, response e tempo de resposta ([09:34] Marcos). O payload vem do snapshot da outbox |
| Sucesso | 200, com `{ data: Delivery[] }` (até 100) |
| Erros | 400 `VALIDATION_ERROR`, 401 `UNAUTHORIZED`, 404 `WEBHOOK_NOT_FOUND` |

Request:

```http
GET /api/v1/webhooks/b1e4c7d2-0a9f-4e6b-8c3d-5f2a1b7e9c40/deliveries HTTP/1.1
Authorization: Bearer <JWT>
```

Response 200:

```json
{
  "data": [
    {
      "id": "e7a1f0c2-3b4d-4c5e-8f6a-7b8c9d0e1f23",
      "eventId": "0c9a7e52-1d3b-4f8e-a6c4-9b2d5e7f1a08",
      "attempt": 2,
      "success": true,
      "statusCode": 200,
      "responseBody": "{\"received\":true}",
      "durationMs": 184,
      "errorCode": null,
      "payload": {
        "event_id": "0c9a7e52-1d3b-4f8e-a6c4-9b2d5e7f1a08",
        "event_type": "order.status_changed",
        "timestamp": "2026-11-06T14:02:11.512Z",
        "order_id": "5a8d2c7e-9f1b-4e3a-b6d0-1c2e3f4a5b6c",
        "order_number": "ORD-000123",
        "from_status": "PROCESSING",
        "to_status": "SHIPPED",
        "customer_id": "3f2b8c1e-6d4a-4f7b-9a10-2c5e8d7f1a23",
        "total_cents": 15000
      },
      "createdAt": "2026-11-06T14:03:13.020Z"
    },
    {
      "id": "a0b1c2d3-e4f5-4a6b-8c7d-9e0f1a2b3c4d",
      "eventId": "0c9a7e52-1d3b-4f8e-a6c4-9b2d5e7f1a08",
      "attempt": 1,
      "success": false,
      "statusCode": null,
      "responseBody": null,
      "durationMs": 10003,
      "errorCode": "WEBHOOK_DELIVERY_TIMEOUT",
      "payload": { "event_id": "0c9a7e52-1d3b-4f8e-a6c4-9b2d5e7f1a08", "...": "..." },
      "createdAt": "2026-11-06T14:02:13.020Z"
    }
  ]
}
```

### 5.9 CT-07: Replay da DLQ (RF-06, RF-08, DEC-14)

| Item | Especificação |
|---|---|
| Método e rota | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` ([09:18] Diego, DIV-04) |
| Auth | `authenticate` + `requireRole('ADMIN')` [EXISTENTE], "a gente reaproveita o requireRole que já existe" ([09:36] Larissa) |
| Parâmetros | `id`: uuid da linha de `webhook_dead_letter` |
| Body | Nenhum |
| Regras | FL-07. A auditoria registra quem executou ([09:36] Sofia) |
| Sucesso | 200 |
| Erros | 400 `VALIDATION_ERROR`, 401 `UNAUTHORIZED`, 403 `FORBIDDEN` (role diferente de ADMIN, gerado por `requireRole`), 404 `WEBHOOK_DEAD_LETTER_NOT_FOUND`, 409 `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` |
| Idempotência | Uma segunda chamada para a mesma DLQ retorna 409 e não recoloca o evento de novo |
| Observação | Não há endpoint de listagem da DLQ discutido na reunião. A forma como o ADMIN descobre o `id` é **[PENDÊNCIA PEND-13]** |

Request (sem corpo; o JWT precisa ser de um usuário com role ADMIN):

```http
POST /api/v1/admin/webhooks/dead-letter/d4c3b2a1-0f9e-4d8c-b7a6-5e4d3c2b1a09/replay HTTP/1.1
Authorization: Bearer <JWT>
```

Response 200:

```json
{
  "deadLetterId": "d4c3b2a1-0f9e-4d8c-b7a6-5e4d3c2b1a09",
  "eventId": "0c9a7e52-1d3b-4f8e-a6c4-9b2d5e7f1a08",
  "status": "PENDING",
  "replayedAt": "2026-11-07T08:15:00.000Z",
  "replayedById": "8e7d6c5b-4a39-4281-9f0e-1d2c3b4a5f60"
}
```

Response 403 [EXISTENTE]:

```json
{ "error": { "code": "FORBIDDEN", "message": "Insufficient permissions" } }
```

### 5.10 CT-08: Contrato do webhook enviado ao cliente (DEC-20, DEC-21, DEC-22; [ADR-006](adrs/ADR-006-contrato-do-evento-payload-e-headers.md))

**Request da plataforma para o cliente:** `POST <url cadastrada>`.

| Header | Valor | Origem |
|---|---|---|
| `Content-Type` | `application/json` | [09:44] Diego |
| `X-Event-Id` | UUID do evento, igual a `event_id` | [09:25] Diego, [09:44] Diego |
| `X-Signature` | HMAC-SHA256 do corpo exato, com a secret do webhook. **[PROPOSTA PROP-13]**: codificado em hex minúsculo, sem prefixo | [09:20] Sofia, [09:22] Sofia |
| `X-Timestamp` | Timestamp do **envio**. **[PROPOSTA PROP-14]**: em ISO 8601, o mesmo formato do campo `timestamp` | [09:44] Diego |
| `X-Webhook-Id` | Id do webhook cadastrado | [09:44] Sofia, [09:45] Diego |

**Corpo:** o snapshot gerado na inserção ([09:52] Larissa). Não leva items ([09:43] Diego).

```json
{
  "event_id": "0c9a7e52-1d3b-4f8e-a6c4-9b2d5e7f1a08",
  "event_type": "order.status_changed",
  "timestamp": "2026-11-06T14:02:11.512Z",
  "order_id": "5a8d2c7e-9f1b-4e3a-b6d0-1c2e3f4a5b6c",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "3f2b8c1e-6d4a-4f7b-9a10-2c5e8d7f1a23",
  "total_cents": 15000
}
```

| Campo | Fonte no código [EXISTENTE] | Observação |
|---|---|---|
| `event_id` | id da linha da outbox (PROP-02) | — |
| `event_type` | constante `'order.status_changed'` | [09:43] Diego |
| `timestamp` | **[PROPOSTA PROP-26]**: momento da inserção na outbox | ISO 8601 ([09:43] Diego) |
| `order_id`, `order_number`, `customer_id`, `total_cents` | `Order.id`, `Order.orderNumber`, `Order.customerId`, `Order.totalCents` (`prisma/schema.prisma`) | "campos básicos da order tipo total_cents" ([09:43] Diego). Os demais campos básicos não foram listados: **[PENDÊNCIA PEND-11]** |
| `from_status`, `to_status` | `from` e `to` de `changeStatus` (`enum OrderStatus`) | — |

**Resposta esperada do cliente:** 2xx em até 10s (PROP-15, DEC-19). O corpo da resposta é gravado em `webhook_deliveries.responseBody` (RF-05). O limite de tamanho armazenado é PEND-12.

**Verificação no cliente** (para o portal de desenvolvedor, [09:26] Marcos): o cliente recalcula `HMAC-SHA256(secret, rawBody)` e compara com `X-Signature`, deduplica por `X-Event-Id` e pode usar `X-Timestamp` para "detectar replay attack se quiser" ([09:44] Diego).

---

## 6. Modelo de dados e persistência

### 6.1 Modelos existentes envolvidos [EXISTENTE]

| Modelo | Uso pela feature |
|---|---|
| `Order` (`orders`) | Fonte do snapshot: `id`, `orderNumber`, `customerId`, `totalCents` e `status` |
| `OrderStatusHistory` (`order_status_history`) | Não muda. É gravado na mesma transação que a outbox |
| `Customer` (`customers`) | Destino da FK `Webhook.customerId`. Ganha só a back-relation `webhooks Webhook[]`, exigida pelo Prisma (sem coluna nova) |
| `User` (`users`) | `replayedById` registra o ADMIN que fez o replay. **[PROPOSTA]**: guardado sem FK, como um valor de auditoria |
| `enum OrderStatus` | Valores aceitos em `Webhook.events` e no payload |

### 6.2 Modelos propostos (`prisma/schema.prisma`) [PROPOSTA PROP-03, PROP-04, PROP-05, PROP-06, PROP-17]

Este desenho segue as convenções do schema [EXISTENTE]:
- ids `String @id @default(uuid()) @db.Char(36)` ([09:51] Larissa, DEC-23);
- modelos em PascalCase com `@@map` em snake_case;
- colunas em camelCase;
- `createdAt @default(now())` e `updatedAt @updatedAt`;
- índices com `@@index`.

```prisma
enum WebhookOutboxStatus {
  PENDING     // "pendente"   — TEC-03 ([09:08] Diego)
  PROCESSING  // "processando"
  DELIVERED   // "entregue"
  FAILED      // "falhou"     — ver DIV-05 / PEND-10
}

model Webhook {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)          // TEC-06
  url                     String    @db.VarChar(2048)     // TEC-06; https (RES-07)
  secret                  String    @db.VarChar(128)      // TEC-06; DEC-09 (por endpoint)
  previousSecret          String?   @db.VarChar(128)      // RF-07 (grace period) — PROP-06
  previousSecretExpiresAt DateTime?                       // RF-07: +24h — PROP-06
  events                  Json                            // RF-04: OrderStatus[] — PROP-04
  active                  Boolean   @default(true)        // TEC-06 "estado ativo"
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer     Customer            @relation(fields: [customerId], references: [id]) // onDelete: PEND-07
  outboxEvents WebhookOutbox[]
  deliveries   WebhookDelivery[]
  deadLetters  WebhookDeadLetter[]

  @@index([customerId])
  @@map("webhooks")
}

model WebhookOutbox {
  id            String              @id @db.Char(36)      // = event_id, gerado na inserção (PROP-02; DEC-23)
  webhookId     String              @db.Char(36)          // PROP-01
  orderId       String              @db.Char(36)          // sem FK para orders (ver 6.3)
  eventType     String              @db.VarChar(64)       // "order.status_changed"
  payload       Json                                      // snapshot (DEC-22)
  status        WebhookOutboxStatus @default(PENDING)     // TEC-03
  attempts      Int                 @default(0)           // PROP-05
  nextAttemptAt DateTime            @default(now())       // PROP-05
  lastError     String?             @db.VarChar(500)      // PROP-05
  deliveredAt   DateTime?
  createdAt     DateTime            @default(now())       // TEC-03
  updatedAt     DateTime            @updatedAt

  webhook     Webhook             @relation(fields: [webhookId], references: [id]) // onDelete: PEND-07
  deliveries  WebhookDelivery[]
  deadLetters WebhookDeadLetter[]

  @@index([status])     // TEC-03 ([09:08] Diego)
  @@index([createdAt])  // TEC-03 ([09:08] Diego)
  @@index([webhookId])
  @@map("webhook_outbox")
}

model WebhookDelivery {
  id           String   @id @default(uuid()) @db.Char(36)
  outboxId     String   @db.Char(36)
  webhookId    String   @db.Char(36)
  attempt      Int                          // nº do envio (1..n)
  success      Boolean                      // RF-05 "sucesso/falha"
  statusCode   Int?                         // RF-05 "response" (null em timeout/erro de rede)
  responseBody String?  @db.Text            // RF-05 "response" — limite em PEND-12
  durationMs   Int                          // RF-05 "tempo de resposta"
  errorCode    String?  @db.VarChar(64)     // WEBHOOK_DELIVERY_* (§7)
  createdAt    DateTime @default(now())

  outbox  WebhookOutbox @relation(fields: [outboxId], references: [id])
  webhook Webhook       @relation(fields: [webhookId], references: [id])

  @@index([webhookId, createdAt])           // atende "últimos 100" por webhook (RF-05)
  @@map("webhook_deliveries")
}

model WebhookDeadLetter {
  id            String    @id @default(uuid()) @db.Char(36)
  outboxId      String    @db.Char(36)      // para "recolocar na outbox" (RF-06)
  webhookId     String    @db.Char(36)
  payload       Json                        // DEC-08 "payload"
  failureReason String    @db.Text          // DEC-08 "motivo da falha"
  failedAt      DateTime  @default(now())   // DEC-08 "timestamp"
  replayedAt    DateTime?                   // PROP-18
  replayedById  String?   @db.Char(36)      // PROP-18 / RF-08

  outbox  WebhookOutbox @relation(fields: [outboxId], references: [id])
  webhook Webhook       @relation(fields: [webhookId], references: [id])

  @@index([outboxId])
  @@map("webhook_dead_letter")
}
```

No modelo `Customer` [EXISTENTE], a única adição é a back-relation `webhooks Webhook[]`.

### 6.3 Regras de persistência e consistência

| Regra | Origem e classificação |
|---|---|
| A linha da outbox é gravada **só** dentro da transação de `changeStatus` | DEC-02 [DECISÃO] |
| Uma linha por par evento/webhook interessado | **PROP-01**. Base: o filtro é por webhook (DEC-17); os headers `X-Webhook-Id` e `X-Signature` dependem do webhook (DEC-21, DEC-09); o histórico é por webhook (RF-05) |
| `payload` é imutável depois da inserção | DEC-22 [DECISÃO] |
| `WebhookOutbox.orderId` **não** tem FK para `orders` | **[PROPOSTA]**. `OrderService.delete` [EXISTENTE] remove pedidos `PENDING` e `CANCELLED`. Uma FK com `RESTRICT` quebraria esse comportamento para pedidos que já geraram eventos (por exemplo, `PAID → CANCELLED`). Uma FK com `CASCADE` apagaria eventos ainda não entregues. Sem FK, o comportamento atual se mantém, e o snapshot já tem os dados |
| Cada mudança de estado do worker grava a delivery e a outbox na mesma `$transaction([...])` | **[PROPOSTA]**, no padrão de lote de `OrderRepository.list` [EXISTENTE] |
| Mover para a DLQ grava a linha da DLQ e muda a outbox para `FAILED` na mesma transação | **[PROPOSTA]**, consequência de DEC-08 |

### 6.4 Migrations

- `npm run db:migrate` [EXISTENTE], que roda `prisma migrate dev`, gera uma nova migração em `prisma/migrations/` com:
  - o enum `WebhookOutboxStatus`;
  - as tabelas `webhooks`, `webhook_outbox`, `webhook_deliveries` e `webhook_dead_letter`;
  - os índices e as FKs.
- Nome sugerido: `add_webhooks` (**[PROPOSTA]**).
- A migração é aditiva: nenhuma tabela ou coluna existente é alterada.

### 6.5 Política de retenção

- **Outbox:** o arquivamento das linhas entregues está fora do escopo (EXC-01, [09:08] Diego). Nenhuma retenção é implementada.
- **`webhook_deliveries` e `webhook_dead_letter`:** a reunião não definiu retenção para essas tabelas. Isso é registrado em PEND-12, sem solução.

---

## 7. Matriz de erros previstos

Nenhum código `WEBHOOK_*` existe hoje no código (`CODE_DRAFT.md`, Seção 2, conferido em `src/shared/errors/http-errors.ts`). Os três códigos ditos na reunião foram `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL` e `WEBHOOK_SECRET_REQUIRED` ([09:28] Bruno), com a regra "Prefixo WEBHOOK_ pra tudo do módulo" ([09:29] Larissa). Todos os outros são **[PROPOSTA PROP-10]**.

| Código | Cenário | HTTP Status | Retryable | Tratamento | Resultado esperado |
|---|---|---|---|---|---|
| `WEBHOOK_NOT_FOUND` ([09:28] Bruno) | Um `:id` de webhook inexistente em CT-03, CT-04, CT-05 ou CT-06 | 404 | Não | `WebhookNotFoundError` (nova, estende `AppError` com 404). `NotFoundError` [EXISTENTE] não serve, porque o código dela é fixo em `NOT_FOUND` | `{ error: { code: "WEBHOOK_NOT_FOUND", message: "Webhook not found" } }` |
| `WEBHOOK_INVALID_URL` ([09:28] Bruno) | URL sem https ou malformada | 400 | Não | **PEND-09.** A reunião decidiu fazer essa validação "no schema Zod" ([09:23] Sofia). Pelo `validate` [EXISTENTE], o resultado é `VALIDATION_ERROR`, e não `WEBHOOK_INVALID_URL`. Como conciliar os dois está pendente | 400, com o campo `url` indicado em `details` |
| `WEBHOOK_SECRET_REQUIRED` ([09:28] Bruno) | Cenário não descrito na reunião. **[PROPOSTA]**: o processador encontra um webhook sem `secret` no momento de assinar. Isso não deve acontecer, porque a secret é gerada na criação | n/a (worker) | Sim (PROP-15: toda falha segue o retry) | O processador grava uma delivery com falha e segue o FL-05 ou o FL-06 | O evento não é enviado sem assinatura |
| `WEBHOOK_CUSTOMER_NOT_FOUND` | O `customerId` de CT-01 ou CT-02 não existe | 404 | Não | `NotFoundError`-like com código próprio (nova classe) | 404 |
| `WEBHOOK_PAYLOAD_TOO_LARGE` | O payload serializado passa de 64KB ([09:24] Larissa) | Depende de PEND-04 | Não | "erro caso ultrapasse" e "não envia" ([09:23] Sofia, [09:24] Larissa). Truncar foi descartado (EXC-17) | O evento não é enviado |
| `WEBHOOK_DELIVERY_TIMEOUT` | Sem resposta em 10s ([09:42] Diego) | n/a (worker) | Sim | `AbortSignal.timeout(10_000)`. Grava a delivery com falha e segue o FL-05 | Retry agendado ou DLQ |
| `WEBHOOK_DELIVERY_HTTP_ERROR` | Resposta fora de 2xx (PROP-15) | n/a (worker) | Sim | Grava `statusCode` e `responseBody` e segue o FL-05 | Retry agendado ou DLQ |
| `WEBHOOK_DELIVERY_NETWORK_ERROR` | Falha de DNS, conexão recusada ou erro de TLS | n/a (worker) | Sim | Grava a delivery com `statusCode = null` e segue o FL-05 | Retry agendado ou DLQ |
| `WEBHOOK_MAX_ATTEMPTS_EXCEEDED` | Falha sem intervalo restante no cronograma (FL-06) | n/a (worker) | Não | Cria a linha da DLQ com `failureReason = "WEBHOOK_MAX_ATTEMPTS_EXCEEDED: <último erro>"` e muda a outbox para `FAILED` | O evento fica na DLQ até um replay |
| `WEBHOOK_DEAD_LETTER_NOT_FOUND` | `:id` inexistente em CT-07 | 404 | Não | Nova classe que estende `AppError` | 404 |
| `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | CT-07 em uma DLQ que já tem `replayedAt` | 409 | Não | Estende `ConflictError` [EXISTENTE], que aceita código próprio | 409, e nada é recolocado na outbox |
| `VALIDATION_ERROR` [EXISTENTE] | Body, params ou query inválidos | 400 | Não | `validate` → `ValidationError` | Formato [EXISTENTE] |
| `UNAUTHORIZED` / `FORBIDDEN` [EXISTENTE] | Sem token, ou uma role que não é ADMIN em CT-07 | 401 / 403 | Não | `authenticate` / `requireRole('ADMIN')` | Formato [EXISTENTE] |
| (sem código `WEBHOOK_`) | Falha do Prisma ao gravar na outbox dentro de `changeStatus` | 500 `INTERNAL_SERVER_ERROR` [EXISTENTE] | Não, na mesma requisição | O erro propaga, a transação é desfeita ([09:40] Bruno) e o `errorMiddleware` registra e responde | O status do pedido não muda |

**Reuso e extensão das classes [PROPOSTA PROP-11]:** as classes novas ficam em `src/shared/errors/http-errors.ts` e são reexportadas em `src/shared/errors/index.ts`, no mesmo padrão de `InvalidStatusTransitionError` e `InsufficientStockError` [EXISTENTE].

```ts
export class WebhookNotFoundError extends AppError {
  constructor() { super('Webhook not found', 404, 'WEBHOOK_NOT_FOUND'); }
}
export class WebhookCustomerNotFoundError extends AppError {
  constructor() { super('Customer not found', 404, 'WEBHOOK_CUSTOMER_NOT_FOUND'); }
}
export class WebhookDeadLetterNotFoundError extends AppError {
  constructor() { super('Dead letter not found', 404, 'WEBHOOK_DEAD_LETTER_NOT_FOUND'); }
}
export class WebhookDeadLetterAlreadyReplayedError extends ConflictError {
  constructor(id: string) {
    super('Dead letter already replayed', 'WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED', { id });
  }
}
```

Os códigos usados só pelo worker (`WEBHOOK_DELIVERY_*`, `WEBHOOK_MAX_ATTEMPTS_EXCEEDED` e `WEBHOOK_SECRET_REQUIRED`) não geram resposta HTTP. Eles ficam como constantes em `webhook.retry.ts` e são gravados em `webhook_deliveries.errorCode` e `webhook_dead_letter.failureReason`. O `errorMiddleware` [EXISTENTE] não muda ([09:29] Bruno).

---

## 8. Estratégias de resiliência

| Estratégia | Definição | Classificação e origem |
|---|---|---|
| **Timeout** | 10s por chamada HTTP. Sem resposta, conta como falha | [DECISÃO] [09:42] Diego (DEC-19). Implementação: `AbortSignal.timeout(10_000)` (PROP-12) |
| **Retries** | Backoff exponencial com teto de tentativas | [DECISÃO] [09:15] Diego, [09:17] Larissa |
| **Backoff** | 1m, 5m, 30m, 2h, 12h, contados a partir de cada falha | [DECISÃO] [09:17] Larissa. A contagem de envios está em PEND-02 |
| **Jitter** | Não definido na reunião. Nenhuma estratégia de jitter foi estabelecida, e ele não é aplicado | EXC-24 |
| **Limite de tentativas** | "5 tentativas" ([09:17] Larissa). Retry indefinido e 3 tentativas foram descartados | [DECISÃO]; EXC-13, EXC-14; PEND-02 |
| **Classificação de erros** | A reunião só definiu o timeout como falha com retry. **[PROPOSTA PROP-15]**: 2xx é sucesso, e toda outra resposta, erro de rede ou timeout é falha com retry. Não há classe de erro "não recuperável" que vá direto para a DLQ, porque isso não foi discutido | Proposta |
| **Fallback** | Nenhum. O email como fallback foi adiado | EXC-04 ([09:37] Larissa) |
| **Dead Letter Queue** | Tabela `webhook_dead_letter`, com reprocessamento manual por ADMIN | [DECISÃO] [09:18] Diego, [09:36] Larissa |
| **Idempotência** | `X-Event-Id` estável entre retentativas e replay (FL-08) | [DECISÃO] [09:26] Larissa; PROP-02 |
| **Recuperação após falhas** | Outbox durável no MySQL. Os eventos `PENDING` sobrevivem a restarts. Os eventos em `PROCESSING` depois de um crash estão em PEND-05 | DEC-01; FL-09 |
| **Prevenção de duplicidade** | Um único worker ([09:12] Diego) e o estado `PROCESSING` durante o ciclo. Duplicidades que sobrarem são aceitas pelo modelo at-least-once ([09:24] Diego) | [DECISÃO] + PROP-16 |
| **Isolamento de falhas** | O worker roda em processo separado ([09:11] Diego). O HTTP fica fora da transação de pedidos ([09:04] Bruno). O timeout limita o impacto de um cliente lento ([09:42] Diego). A falha de um evento não interrompe o batch: o processador trata a exceção por evento e segue para o próximo (**PROP-16**) | [DECISÃO] + proposta |
| **Rate limiting** | Não implementado. Fica em observação | EXC-05 ([09:39] Larissa) |

---

## 9. Observabilidade

### 9.1 Situação atual [EXISTENTE]

- O logger é Pino (`src/shared/logger/index.ts`), com `redact`, base `{ service, env }` e timestamp ISO.
- `requestLogger` (`src/middlewares/request-logger.middleware.ts`) gera ou propaga o `X-Request-Id` e registra `http_request` com `requestId`, `method`, `path`, `statusCode`, `durationMs` e `userId`.
- Não há biblioteca de métricas nem de tracing no `package.json`.
- A reunião decidiu "reuso máximo do que já existe", incluindo o Pino ([09:30] Larissa).

### 9.2 Logs estruturados [PROPOSTA PROP-20]

O formato segue o padrão [EXISTENTE] de mensagens em snake_case (`server_started`, `http_request`). O worker usa `logger.child({ component: 'webhook-worker' })`.

| Evento (mensagem) | Nível | Etapa | Campos | Finalidade |
|---|---|---|---|---|
| `webhook_worker_started` / `webhook_worker_stopped` | info | `src/worker.ts` | `pollIntervalMs`, `batchSize`, `signal` | Saber se o processo está no ar |
| `webhook_worker_cycle_failed` | error | FL-02 | `err` | Falha de banco ou erro inesperado no ciclo |
| `webhook_delivery_succeeded` | info | FL-04 | `eventId`, `webhookId`, `orderId`, `attempt`, `statusCode`, `durationMs` | Diagnóstico de entrega |
| `webhook_delivery_failed` | warn | FL-05 | `eventId`, `webhookId`, `attempt`, `errorCode`, `statusCode?`, `durationMs`, `nextAttemptAt` | Acompanhar o retry |
| `webhook_dead_lettered` | warn | FL-06 | `eventId`, `webhookId`, `deadLetterId`, `attempts`, `failureReason` | Saber o que foi para a DLQ |
| `webhook_dead_letter_replayed` | info | FL-07 | `deadLetterId`, `eventId`, `userId`, `requestId` | **Auditoria** de quem fez o replay ([09:36] Sofia, RF-08) |
| `webhook_secret_rotated` | info | CT-05 | `webhookId`, `userId`, `previousSecretExpiresAt` (sem as secrets) | Rastrear rotações |

### 9.3 Correlação

- **Na API:** o `requestId` [EXISTENTE] já sai em `http_request`. O log de auditoria do replay inclui esse `requestId`.
- **No worker:** `eventId` (= `X-Event-Id`) e `webhookId` (= `X-Webhook-Id`) são os identificadores de correlação. São os mesmos valores que o cliente recebe, o que permite cruzar os logs da plataforma com o lado do cliente.
- Entre a requisição que mudou o status e a entrega, a correlação é feita por `orderId`, que está no payload e na linha da outbox.

### 9.4 Métricas

- **Mecanismo de métricas:** não definido na reunião. Não há infraestrutura de métricas em `src/` nem no `package.json`, e nenhuma é introduzida (RES-04, DEC-11).
- **[PROPOSTA PROP-24]:** os indicadores abaixo saem de consultas às tabelas que a feature já cria. Não há endpoint novo, coletor nem dependência nova.

| Indicador | Consulta | Etapa |
|---|---|---|
| Eventos pendentes | `count(webhook_outbox where status = PENDING)` | FL-02 |
| Idade do pendente mais antigo (latência de fila, contra RES-01) | `now - min(createdAt) where status = PENDING and nextAttemptAt <= now` | FL-02 |
| Sucesso e falha de entregas | `count(webhook_deliveries) group by success` | FL-04 e FL-05 |
| Retries | `count(webhook_deliveries where attempt > 1)` | FL-05 |
| Latência de entrega | `avg/max(durationMs)` em `webhook_deliveries` | FL-03 |
| Eventos na DLQ | `count(webhook_dead_letter where replayedAt is null)` | FL-06 |

### 9.5 Tracing e alertas

- **Tracing:** não definido na reunião. Nenhuma estratégia de distributed tracing foi estabelecida para esta feature, e não há instrumentação de tracing em `src/` (EXC-24).
- **Alertas operacionais:** não definidos na reunião. Nenhum alerta foi estabelecido (EXC-24).

### 9.6 Proteção de informações sensíveis nos logs

- **[PROPOSTA PROP-20]:** acrescentar `'*.secret'` e `'*.previousSecret'` à lista `redactPaths` de `src/shared/logger/index.ts`. Hoje a lista cobre `authorization`, `cookie`, `*.password`, `*.passwordHash`, `*.token` e `*.accessToken`. A base é DEC-09 (a secret por endpoint é sensível: "se vaza uma, vaza tudo", [09:21] Sofia) e o precedente de vazamento de secret em log ([09:22] Diego).
- Os logs da feature não incluem o payload completo nem o `X-Signature`. O payload fica disponível no histórico de entregas (CT-06).

---

## 10. Segurança

| Aspecto | Definição | Classificação e origem |
|---|---|---|
| **Autenticação** | `authenticate` [EXISTENTE] em todas as rotas do módulo | [DECISÃO] [09:32] Larissa ("endpoint autenticado normal") |
| **Autorização** | CRUD, rotação e deliveries: qualquer role autenticada, "Por enquanto". Replay: `requireRole('ADMIN')` | [DECISÃO] [09:37] Sofia, [09:36] Larissa. O endurecimento foi adiado (EXC-08) |
| **Vínculo usuário↔cliente** | Não existe no schema (`model User` não tem relação com `Customer`). O `customer_id` vem da requisição ([09:32] Larissa). Nenhuma verificação de propriedade é introduzida | [EXISTENTE] + PEND-14; risco na §16 |
| **Validação da URL de destino** | Só https, validado no schema Zod | [REQUISITO] [09:23] Sofia (RES-07) |
| **Prevenção de SSRF** | Não definida na reunião. Nenhum mecanismo foi estabelecido, e nenhum é aplicado | EXC-24 |
| **Assinatura** | HMAC-SHA256 sobre o corpo exato enviado, no header `X-Signature`. **[PROPOSTA PROP-13]**: `createHmac('sha256', secret).update(body).digest('hex')`, de `node:crypto` | [DECISÃO] [09:20] Sofia, [09:22] Sofia |
| **Geração da secret** | Gerada pela plataforma ([09:31] Marcos), única por endpoint ([09:21] Sofia). **[PROPOSTA PROP-13]**: `randomBytes(32).toString('hex')`, de `node:crypto` | [DECISÃO] + proposta. Sofia vai revisar "HMAC e geração de secret" ([09:46] Sofia) |
| **Exposição da secret** | Devolvida só na criação e na rotação. Não aparece nas listagens nem nas respostas de edição | RF-02 ("devolvida na criação", [09:31] Marcos) + **PROP-19** |
| **Rotação** | Nova secret, com a anterior válida por 24h e depois descartada ([09:21] Sofia). A assinatura durante a janela é PEND-03 | [DECISÃO] DEC-09 |
| **Armazenamento da secret** | Na tabela de configuração, junto com url, customer_id e estado ([09:21] Bruno, [09:21] Sofia). Criptografia em repouso não foi discutida e não é introduzida | [DECISÃO] TEC-06 |
| **Dados sensíveis** | Payload enxuto, sem items ([09:43] Diego). Secrets protegidas no log (§9.6) | [DECISÃO] + PROP-20 |
| **Validação do payload** | Limite de 64KB, com erro se passar ([09:24] Larissa). Validação Zod nas entradas da API [EXISTENTE] | [REQUISITO] RES-08; PEND-04 |
| **Prevenção de replay** | `X-Timestamp` com o momento do envio, para o cliente detectar replay "se quiser" ([09:44] Diego). A plataforma não aplica janela de tempo, porque a verificação é do lado do cliente | [DECISÃO] DEC-21 |
| **Comunicação segura** | TLS obrigatório, porque só URLs https são aceitas ([09:23] Sofia) | [REQUISITO] RES-07 |
| **Revisão de segurança** | Pelo menos dois dias úteis antes do deploy ([09:46] Sofia, RES-09) | [REQUISITO] |

---

## 11. Dependências e compatibilidade

| Tipo | Item | Situação |
|---|---|---|
| **Interna** | `OrderService.changeStatus`, `authenticate`, `requireRole`, `validate`, `errorMiddleware`, `AppError` e subclasses, `logger`, `createPrismaClient`/`prisma`, `env` e `paginated`/padrão de resposta | [EXISTENTE] (§12) |
| **Externa (runtime)** | MySQL existente (`docker-compose.yml`, `mysql:8.0`) | [EXISTENTE]. Nenhuma infraestrutura nova ([09:07] Diego) |
| **Bibliotecas** | Nenhuma dependência nova. **[PROPOSTA PROP-12, PROP-13]**: o cliente HTTP é o `fetch` global do Node >= 20 (`"engines": { "node": ">=20" }`), com tipos de `@types/node` [EXISTENTE]. HMAC e geração de secret usam `node:crypto` (embutido no Node). UUID usa o pacote `uuid` [EXISTENTE] (COD-27). Base: "Não vamos botar nada novo" ([09:29] Bruno) | Proposta |
| **Processos** | Um processo novo, o worker, com `src/worker.ts` e `npm run worker` ([09:11] Larissa) | [DECISÃO] |
| **Variáveis de ambiente** | Nenhuma nova. O worker usa a mesma `DATABASE_URL` ([09:30] Bruno). Como `src/config/env.ts` [EXISTENTE] valida todas as variáveis ao ser importado (inclusive `JWT_SECRET`), o worker precisa do mesmo `.env` da API (`--env-file=.env`) | [EXISTENTE] + consequência |
| **Constantes** | Intervalo de polling (2s), timeout (10s), cronograma de backoff, limite de 64KB, batch (10) e grace period (24h) ficam como constantes no módulo (**PROP-16**), sem variáveis de ambiente novas | Proposta |
| **Scripts** | **[PROPOSTA PROP-21]**: `"worker": "node --env-file=.env dist/worker.js"` (análogo a `start`) e `"worker:dev": "tsx watch --env-file=.env src/worker.ts"` (análogo a `dev`). `tsconfig.build.json` [EXISTENTE] inclui `src/**/*.ts`, então `src/worker.ts` é compilado para `dist/worker.js` sem mudança | Proposta |
| **Migrations** | Uma migração aditiva (§6.4) | Proposta |
| **Compatibilidade retroativa** | O contrato de `PATCH /api/v1/orders/:id/status` não muda: mesmo request, mesma resposta 200 e mesmos erros. A transação ganha mais leituras e escritas. Uma falha nelas passa a desfazer a mudança de status ([09:40] Bruno), e esse é o efeito intencional | [DECISÃO] DEC-02 |
| **Impacto em funcionalidades atuais** | `OrderService.delete` não muda, porque a outbox não tem FK para `orders` (§6.3). `tests/setup.ts` precisa limpar as tabelas novas antes de `customer.deleteMany()`, por causa da FK `webhooks.customerId` (§12) | Proposta |

---

## 12. Integração com o sistema existente

Todos os caminhos abaixo foram abertos e conferidos. Os símbolos marcados como existentes estão no código atual.

| Caminho real do arquivo | Componente ou método | Responsabilidade atual | Integração proposta | Alteração necessária |
|---|---|---|---|---|
| `src/modules/orders/order.service.ts` | `OrderService.changeStatus`, `type TxClient = Prisma.TransactionClient` | Muda o status em `this.prisma.$transaction(async (tx) => …)`: valida, mexe no estoque, faz `order.update` e `orderStatusHistory.create` | Chamar `publishWebhookEvent(tx, order, from, to)` dentro da mesma transação, depois do histórico (FL-01, DEC-02, DEC-18) | Uma linha de chamada e um import. Construtor e assinatura de método não mudam (PROP-22) |
| `src/app.ts` | `buildControllers(prisma)`, `buildApp` | Injeção manual de dependências e montagem do app | Instanciar `WebhookRepository`, `WebhookService` e `WebhookController` com o `prisma` recebido e incluir `webhooks` no objeto `Controllers` | Acrescentar 3 instanciações e a chave `webhooks` |
| `src/routes/index.ts` | `buildApiRouter`, `type Controllers` | Monta `auth`, `users`, `customers`, `products` e `orders` sob `/api/v1` | `router.use('/webhooks', buildWebhookRouter(...))` e `router.use('/admin/webhooks', buildWebhookAdminRouter(...))`. Na variante B de PEND-01, montar também a rota aninhada antes de `/customers` | Acrescentar `webhooks: WebhookController` em `Controllers` e as montagens |
| `src/shared/errors/http-errors.ts` | `AppError` (via `app-error.ts`), `ConflictError`, `NotFoundError`, `InvalidStatusTransitionError` | Erros HTTP genéricos e de domínio com código próprio | Novas classes `Webhook*Error` (§7, PROP-11) | Acrescentar classes. As existentes não mudam |
| `src/shared/errors/index.ts` | Reexportações | Ponto único de importação dos erros | Reexportar as classes novas | Acrescentar exports |
| `src/middlewares/auth.middleware.ts` | `authenticate`, `requireRole(...roles)`, `type AuthUser` | JWT → `req.user = { id, email, role }`. A role é checada com 403 | `authenticate` em todas as rotas do módulo. `requireRole('ADMIN')` no replay ([09:36] Larissa). `req.user.id` vai para a auditoria | **Nenhuma** |
| `src/middlewares/validate.middleware.ts` | `validate({ body, query, params })` | Faz o parse com Zod e gera `ValidationError` 400 | Aplicar os schemas de `webhook.schemas.ts` em cada rota | **Nenhuma** |
| `src/middlewares/error.middleware.ts` | `errorMiddleware` | Converte `AppError`, `ZodError` e Prisma em `{ error: {...} }` | Os erros `Webhook*Error` são tratados como `AppError` sem mudança ([09:29] Bruno) | **Nenhuma** |
| `src/modules/orders/order.schemas.ts` e `order.routes.ts` | `orderIdParamSchema`, `updateOrderStatusSchema` (`z.nativeEnum(OrderStatus)`), `buildOrderRouter` (`router.use(authenticate)`) | Padrão de schemas e de routers | Servem de modelo para `webhook.schemas.ts` (`z.nativeEnum(OrderStatus)` em `events`) e `webhook.routes.ts` | **Nenhuma** (são referência) |
| `src/modules/orders/order.repository.ts` | `OrderRepository.list` (`$transaction([findMany, count])`) | Acesso a dados com transação em lote | Modelo para `WebhookRepository` e para as gravações atômicas do worker (§6.3) | **Nenhuma** |
| `src/shared/logger/index.ts` | `redactPaths`, `createLogger`, `logger` | Logger Pino com redact | Logs da feature (§9.2) e `logger.child` no worker | Acrescentar `'*.secret'` e `'*.previousSecret'` em `redactPaths` (PROP-20) |
| `src/config/database.ts` | `createPrismaClient()`, `export const prisma` | Cria o `PrismaClient` do processo | `src/worker.ts` importa `prisma`, que é **outra instância**, porque é outro processo ([09:30] Bruno, DEC-05) | **Nenhuma** |
| `src/config/env.ts` | `env`, `loadEnv()` | Valida as variáveis de ambiente | Reutilizado pelo worker (`DATABASE_URL`, `LOG_LEVEL`, `NODE_ENV`) | **Nenhuma** |
| `src/server.ts` | `bootstrap()`, `shutdown(signal)` | Entry-point da API, com tratamento de `SIGINT`/`SIGTERM` | Modelo para `src/worker.ts`: bootstrap, loop e shutdown com `prisma.$disconnect()` (PROP-23). A API **não** inicia o worker ([09:11] Diego) | **Nenhuma** |
| `src/shared/http/response.ts` | `PaginatedResponse`, `paginated` | Formato `{ data, pagination }` | As listas da feature usam `{ data }` (PROP-09) | **Nenhuma** |
| `prisma/schema.prisma` | `model Customer`, `model Order`, `enum OrderStatus`, `datasource db` | Schema MySQL | Novos modelos e enum (§6.2). Back-relation em `Customer` | Acréscimos e uma nova migração |
| `package.json` | `scripts` | `dev`, `start`, `db:migrate`, `test`... | Scripts `worker` e `worker:dev` (PROP-21) | Acrescentar 2 scripts. Nenhuma dependência |
| `tests/setup.ts` | `beforeEach` com `deleteMany` | Limpa as tabelas entre testes | Limpar `webhookDelivery`, `webhookDeadLetter`, `webhookOutbox` e `webhook`, nessa ordem, antes de `customer.deleteMany()` (PROP-25) | Acrescentar 4 linhas |
| `tests/helpers/factories.ts` | `getTestApp`, `bootstrapAuthenticatedUser`, `createTestCustomer` | Fábricas de teste | Reutilizadas nos testes da feature. **[PROPOSTA]**: acrescentar `createTestWebhook` | Acrescentar uma fábrica |

### 12.1 Como `changeStatus` é estendido

O trecho atual, conferido em `src/modules/orders/order.service.ts`, vem antes da releitura `refreshed`:

```ts
await tx.order.update({ where: { id }, data: { status: to } });
await tx.orderStatusHistory.create({ data: { orderId: id, fromStatus: from, toStatus: to, changedById: userId, reason: input.reason ?? null } });
```

A extensão proposta:

```ts
import { publishWebhookEvent } from '../webhooks/webhook.publisher.js'; // novo import

// ...dentro do callback de this.prisma.$transaction(async (tx) => { ... })
await tx.order.update({ where: { id }, data: { status: to } });
await tx.orderStatusHistory.create({ /* inalterado */ });
await publishWebhookEvent(tx, order, from, to); // NOVO — mesma transação (DEC-02)
const refreshed = await tx.order.findUnique({ /* inalterado */ });
```

O que é **preservado**:
- a validação de transição (`ConflictError` e `InvalidStatusTransitionError`);
- a regra de estoque (`debitStock` e `replenishStock`);
- a resposta (`OrderWithRelations`).

O objeto `order` passado é o carregado no início da transação. Ele tem `id`, `orderNumber`, `customerId` e `totalCents`, que não são alterados por `changeStatus`. Os status vêm de `from` e `to`.

`OrderService.create` **não** é alterado. A reunião ligou o evento à mudança de status em `changeStatus` ([09:40] Bruno). Ver PREM-01.

### 12.2 Padrões preservados

- **Módulo** em `src/modules/webhooks/`, com os arquivos `webhook.<camada>.ts` (COD-21; [09:27] Bruno).
- **Controllers** com handlers `RequestHandler` em arrow function, `try/catch` e `next(err)`, como em `OrderController`.
- **Service** com as regras e as transações (`prisma.$transaction`). O repository faz o acesso simples, como em `OrderService` e `OrderRepository`.
- **Erros** só por subclasses de `AppError`, tratados pelo `errorMiddleware` sem mudança.
- **Imports ESM** com sufixo `.js` e **ids UUID**.

---

## 13. Estratégia de implementação

Todos os arquivos novos abaixo são **propostos**. Os existentes aparecem com o caminho conferido.

| Etapa | Objetivo | Arquivos existentes modificados | Arquivos novos (propostos) | Depende de | Resultado |
|---|---|---|---|---|---|
| **E1. Modelo de dados** | Criar as tabelas e o enum | `prisma/schema.prisma`; `tests/setup.ts` | `prisma/migrations/<timestamp>_add_webhooks/migration.sql` (gerado por `npm run db:migrate`) | — | Tabelas criadas e testes existentes passando |
| **E2. Erros e utilitários** | Classes `WEBHOOK_*`, assinatura, secret e regras de retry | `src/shared/errors/http-errors.ts`, `src/shared/errors/index.ts`, `src/shared/logger/index.ts` (redact) | `src/modules/webhooks/webhook.signature.ts`, `src/modules/webhooks/webhook.retry.ts` | E1 | Funções puras testadas (CA-05, CA-07) |
| **E3. Publicação na outbox** | `publishWebhookEvent` e integração em `changeStatus` | `src/modules/orders/order.service.ts` | `src/modules/webhooks/webhook.publisher.ts` | E1 e E2 | CA-01 a CA-03 e CA-18 |
| **E4. CRUD, rotação e deliveries** | Endpoints CT-01 a CT-06 | `src/app.ts`, `src/routes/index.ts` | `webhook.schemas.ts`, `webhook.repository.ts`, `webhook.service.ts`, `webhook.controller.ts`, `webhook.routes.ts` (em `src/modules/webhooks/`) | E1 e E2; PEND-01 decidida para CT-01 e CT-02 | CA-12 a CA-15 |
| **E5. Worker** | Polling, entrega, retry e DLQ | `package.json` (scripts) | `src/worker.ts`; `src/modules/webhooks/webhook.worker.ts` **ou** `webhook.processor.ts` (PEND-16) | E2 e E3 | CA-04 a CA-08, CA-16, CA-17, CA-19 e CA-21 |
| **E6. Replay da DLQ** | CT-07 com auditoria | `src/routes/index.ts` (montagem admin) | (métodos em `webhook.service.ts`, `webhook.controller.ts` e `webhook.routes.ts`) | E4 e E5 | CA-09 a CA-11 |
| **E7. Testes ponta a ponta e regressão** | Fluxo completo e suíte existente | `tests/helpers/factories.ts` | `tests/webhooks.test.ts`, `tests/webhooks.worker.test.ts` | E1 a E6 | CA-20 |
| **E8. Revisão de segurança** | Revisão de HMAC e da geração de secret por Sofia | — | — | E2, E4 e E5 | Pelo menos 2 dias úteis antes do deploy ([09:46] Sofia) |

**Esqueleto do worker [PROPOSTA]:**

```ts
// src/worker.ts — proposto (molde de src/server.ts)
import { prisma } from './config/database.js';
import { logger } from './shared/logger/index.js';
import { WebhookRepository } from './modules/webhooks/webhook.repository.js';
import { WebhookProcessor } from './modules/webhooks/webhook.processor.js'; // nome: PEND-16

const POLL_INTERVAL_MS = 2_000; // [09:09] Diego / [09:10] Larissa
const log = logger.child({ component: 'webhook-worker' });

async function bootstrap(): Promise<void> {
  const processor = new WebhookProcessor(new WebhookRepository(prisma), { log });
  let stopping = false;
  const stop = (signal: string) => { log.info({ signal }, 'webhook_worker_stopping'); stopping = true; };
  process.on('SIGINT', () => stop('SIGINT'));
  process.on('SIGTERM', () => stop('SIGTERM'));

  log.info({ pollIntervalMs: POLL_INTERVAL_MS }, 'webhook_worker_started');
  while (!stopping) {
    try { await processor.runCycle(); }
    catch (err) { log.error({ err }, 'webhook_worker_cycle_failed'); }
    if (!stopping) await new Promise((r) => setTimeout(r, POLL_INTERVAL_MS));
  }
  await prisma.$disconnect();
  log.info('webhook_worker_stopped');
}

bootstrap().catch((err) => { logger.fatal({ err }, 'webhook_worker_bootstrap_failed'); process.exit(1); });
```

```ts
// WebhookProcessor.process(event) — proposto
const webhook = await repo.findWebhookById(event.webhookId);
const body = JSON.stringify(event.payload);
const started = Date.now();
let outcome: { success: boolean; statusCode: number | null; responseBody: string | null; errorCode: string | null };
try {
  if (!webhook?.secret) throw new DeliveryError('WEBHOOK_SECRET_REQUIRED');
  const res = await fetch(webhook.url, {
    method: 'POST',
    body,
    headers: {
      'Content-Type': 'application/json',
      'X-Event-Id': event.id,
      'X-Signature': signPayload(webhook.secret, body), // assinatura na janela de rotação: PEND-03
      'X-Timestamp': new Date().toISOString(),
      'X-Webhook-Id': webhook.id,
    },
    signal: AbortSignal.timeout(10_000), // DEC-19
  });
  const text = await res.text();
  outcome = res.ok
    ? { success: true, statusCode: res.status, responseBody: text, errorCode: null }
    : { success: false, statusCode: res.status, responseBody: text, errorCode: 'WEBHOOK_DELIVERY_HTTP_ERROR' };
} catch (err) {
  outcome = { success: false, statusCode: null, responseBody: null, errorCode: classify(err) }; // TIMEOUT | NETWORK_ERROR | SECRET_REQUIRED
}
const durationMs = Date.now() - started;
const attemptsMade = event.attempts + 1;
if (outcome.success) return repo.markDelivered(event, attemptsMade, outcome, durationMs);   // FL-04
const next = nextAttemptAt(attemptsMade, new Date());
if (next) return repo.scheduleRetry(event, attemptsMade, next, outcome, durationMs);           // FL-05
return repo.moveToDeadLetter(event, attemptsMade, outcome, durationMs);                         // FL-06
```

O cliente HTTP (`fetch`) e o relógio (`() => new Date()`) são injetáveis no construtor do `WebhookProcessor` (**[PROPOSTA]**). Isso permite testar o timeout e o backoff sem esperar o tempo real e sem um servidor HTTPS real.

---

## 14. Estratégia de testes

A estrutura [EXISTENTE] usa:
- `vitest` (`vitest.config.ts`: `tests/**/*.test.ts`, `singleFork`, `setupFiles: tests/setup.ts`);
- `supertest`;
- MySQL real limpo a cada teste (`tests/setup.ts`).

Os testes atuais estão em `tests/auth.test.ts` e `tests/orders.test.ts`.

| Tipo | Cenários | Fluxo | CA |
|---|---|---|---|
| **Unitário** | `nextAttemptAt` (1m, 5m, 30m, 2h, 12h e depois `null`); `signPayload` contra um HMAC calculado de forma independente com `node:crypto`; `buildOrderStatusChangedPayload` (campos exatos, sem items); filtro de `events` | FL-05, FL-03, FL-01 | CA-05, CA-07, CA-18 |
| **Integração (banco)** | `publishWebhookEvent` cria N linhas para N webhooks interessados e zero se nenhum escuta; ignora webhooks inativos | FL-01 | CA-01, CA-02 |
| **Consistência transacional** | Forçar um erro em `publishWebhookEvent` (`vi.mock` do módulo publisher lançando) e verificar que status, histórico e estoque não mudaram | FL-01 | CA-03 |
| **Contratos HTTP (supertest)** | CT-01 a CT-07: status codes, formatos, `VALIDATION_ERROR` para http, 404 `WEBHOOK_*`, secret só na criação e na rotação, 403 para OPERATOR no replay, 409 em replay repetido | §5 | CA-09 a CA-15 |
| **Worker: entrega** | `runCycle` com `fetch` falso respondendo 200: outbox `DELIVERED`, delivery com sucesso, headers presentes e coerentes | FL-02 a FL-04 | CA-04, CA-19 |
| **Retries e backoff** | `fetch` falso respondendo 500 e relógio injetado: `attempts` e `nextAttemptAt` a cada falha | FL-05 | CA-06, CA-07 |
| **Timeout** | `fetch` falso que rejeita com `TimeoutError` (mesmo efeito de `AbortSignal.timeout`): `errorCode = WEBHOOK_DELIVERY_TIMEOUT` e retry agendado | FL-03, FL-05 | CA-06 |
| **DLQ** | Falhar até esgotar o cronograma: linha em `webhook_dead_letter` (payload, motivo, `failedAt`) e outbox `FAILED` | FL-06 | CA-08 |
| **Idempotência** | O mesmo `X-Event-Id` em todas as tentativas e depois do replay | FL-08 | CA-19 |
| **Ordem (um único worker)** | Dois eventos do mesmo pedido, sem falhas, entregues na ordem de `createdAt` | FL-10 | CA-16 |
| **Concorrência** | Só o cenário de um único worker. Não há testes de vários workers (EXC-02) | FL-02 | — |
| **Recuperação** | Eventos `PENDING` que existiam antes de iniciar o processador são entregues no primeiro ciclo. O cenário `PROCESSING` depois de crash depende de PEND-05 | FL-09 | CA-17 |
| **End-to-end** | `PATCH /orders/:id/status` (supertest) → `runCycle()` → `fetch` falso recebe o payload correto com assinatura válida | FL-01 a FL-04 | CA-04, CA-21 |
| **Regressão** | `tests/orders.test.ts` e `tests/auth.test.ts` passam sem mudança, com e sem webhooks cadastrados | §11 | CA-20 |

---

## 15. Critérios de aceite técnicos

| ID | Given (condição inicial) | When (ação) | Then (resultado esperado) | Validação |
|---|---|---|---|---|
| CA-01 | Customer com um webhook ativo e `events = ["PAID"]`, e um pedido `PENDING` com estoque | `PATCH /api/v1/orders/:id/status` com `toStatus: "PAID"` | 200. Existe **1** linha em `webhook_outbox` com `status = PENDING`, `attempts = 0` e payload com `from_status = "PENDING"` e `to_status = "PAID"` | Integração (supertest e Prisma) |
| CA-02 | Webhook com `events = ["SHIPPED"]` | Mudar o status para `PAID` | **0** linhas em `webhook_outbox` (DEC-17) | Integração |
| CA-03 | Webhook interessado e `publishWebhookEvent` forçado a lançar | `PATCH .../status` | 500. `order.status` continua igual, sem histórico novo e sem mudança de estoque (DEC-02) | Integração com `vi.mock` |
| CA-04 | Uma linha `PENDING` com `nextAttemptAt <= now` e cliente falso respondendo 200 | `runCycle()` | Um POST para a URL com o corpo igual ao `payload`. Outbox `DELIVERED` com `deliveredAt`. Delivery com `success = true`, `attempt = 1` e `durationMs` | Integração do worker |
| CA-05 | Secret conhecida e corpo enviado | Calcular `HMAC-SHA256(secret, rawBody)` em hex | O valor é igual a `X-Signature` | Unitário e worker |
| CA-06 | Cliente falso que não responde (timeout) | `runCycle()` com relógio em T | Delivery com `errorCode = WEBHOOK_DELIVERY_TIMEOUT`. Outbox `PENDING` com `attempts = 1` e `nextAttemptAt = T + 1m` | Worker com relógio injetado |
| CA-07 | Falhas sucessivas | Executar a cada `nextAttemptAt` | Intervalos de 1m, 5m, 30m, 2h e 12h, nessa ordem ([09:17] Larissa). A contagem total depende de PEND-02 | Unitário (`nextAttemptAt`) e worker |
| CA-08 | Evento na última posição do cronograma | Mais uma falha | 1 linha em `webhook_dead_letter` com `payload`, `failureReason` começando por `WEBHOOK_MAX_ATTEMPTS_EXCEEDED` e `failedAt`. Outbox `FAILED`. O evento não é mais selecionado | Worker |
| CA-09 | DLQ sem `replayedAt` e usuário ADMIN | `POST /api/v1/admin/webhooks/dead-letter/:id/replay` | 200. Outbox `PENDING` com `attempts = 0` e o mesmo id. DLQ com `replayedAt` e `replayedById`. Log `webhook_dead_letter_replayed` com `userId` | Contrato e captura de log |
| CA-10 | Usuário OPERATOR | A mesma chamada | 403 `FORBIDDEN`, sem mudança no banco | Contrato |
| CA-11 | DLQ já recolocada | Repetir o replay | 409 `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED`, sem mudança na outbox | Contrato |
| CA-12 | — | Cadastro com `url: "http://..."` | 400 `VALIDATION_ERROR` com `details` em `url`, e nada é gravado | Contrato |
| CA-13 | — | Cadastro válido e depois listagem | O 201 contém `secret` com 64 caracteres hex. A listagem **não** contém `secret` nem `previousSecret` | Contrato |
| CA-14 | Webhook com a secret S1 | `POST /api/v1/webhooks/:id/rotate-secret` em T | 200 com a nova secret S2 ≠ S1. No banco, `previousSecret = S1` e `previousSecretExpiresAt = T + 24h` | Contrato e Prisma |
| CA-15 | Webhook com 120 deliveries | `GET /api/v1/webhooks/:id/deliveries` | 200 com exatamente 100 itens, em ordem decrescente de `createdAt`, cada um com `success`, `payload`, `statusCode`/`responseBody` e `durationMs` | Contrato |
| CA-16 | Dois eventos do mesmo pedido (`PAID` e depois `PROCESSING`) e cliente respondendo 200 | `runCycle()` | Recebidos na ordem `PAID`, `PROCESSING` | Worker |
| CA-17 | API em execução | Subir só a API (`npm run dev`/`start`) | Nenhum evento é processado. Com `npm run worker`, os eventos `PENDING` são entregues | Manual / E2E |
| CA-18 | Mudança de status que gera um evento | Inspecionar o payload | Tem exatamente `event_id`, `event_type = "order.status_changed"`, `timestamp` (ISO 8601), `order_id`, `order_number`, `from_status`, `to_status`, `customer_id` e `total_cents`. Sem items | Unitário e integração |
| CA-19 | Evento com uma falha e depois sucesso | Inspecionar os headers dos dois envios | `X-Event-Id` igual nos dois e igual a `payload.event_id`. `X-Webhook-Id` igual ao id do webhook. `X-Timestamp` diferente (momento de cada envio) | Worker |
| CA-20 | Suíte existente | `npm test` | `tests/orders.test.ts` e `tests/auth.test.ts` passam sem alteração | CI |
| CA-21 | Worker em execução e cliente respondendo 200 em menos de 1s, sem backlog | Mudar o status de um pedido | O cliente recebe o evento em menos de 10s depois da resposta 200 do PATCH (RES-01) | E2E com medição de tempo |
| CA-22 | Webhook criado e secret rotacionada | Inspecionar os logs emitidos | Nenhum log contém o valor de `secret` nem de `previousSecret` | Captura de log |

---

## 16. Riscos e mitigação

Probabilidade e impacto são uma avaliação do autor deste FDD. Eles **não** foram discutidos na reunião.

| Risco | Probabilidade | Impacto | Estratégia de mitigação |
|---|---|---|---|
| A outbox cresce sem arquivamento ([09:07] Bruno, [09:08] Diego) e deixa a seleção mais lenta | Média | Médio | Índices em `status` e `createdAt` (TEC-03). Acompanhar pelo indicador de pendentes (§9.4). O arquivamento está fora do escopo (EXC-01) |
| CRUD aberto a qualquer role ([09:37] Sofia), somado à falta de vínculo `User`↔`Customer` no schema: qualquer usuário autenticado pode configurar webhooks para qualquer `customerId` | Média | Alto | Fica registrado em PEND-14. O endurecimento foi adiado (EXC-08). Revisão de segurança antes do deploy ([09:46] Sofia) |
| Duas instâncias do worker rodando por engano: duplicatas e perda de ordem | Baixa | Médio | Premissa operacional PREM-02 (uma única réplica do worker). As duplicatas são absorvidas pelo at-least-once ([09:24] Diego) |
| Eventos presos em `PROCESSING` depois de um crash do worker | Baixa | Alto | Decidir PEND-05 antes do deploy |
| Evento posterior do mesmo pedido entregue antes de um evento em backoff | Média | Médio | Fica registrado em PEND-06. Documentar no portal ([09:26] Marcos) que a ordem é garantida só sem falhas |
| Transação de `changeStatus` mais pesada (leituras e escritas a mais) ([09:04] Bruno) | Baixa | Médio | Filtro na inserção (DEC-17) e uma consulta por customer. Teste de regressão (CA-20) |
| Falha na gravação da outbox bloqueia a mudança de status | Baixa | Alto | É o comportamento decidido ([09:40] Bruno). Os erros aparecem no `errorMiddleware` (500, registrados em log) |
| Cliente fora do ar por até cerca de 15h sem receber eventos ([09:17] Diego), sem aviso proativo (EXC-04) | Média | Médio | O histórico (CT-06) e a DLQ dão visibilidade. O replay manual existe (CT-07) |
| Rajadas de chamadas para um cliente com muitos pedidos ([09:38] Diego) | Média | Médio | Fica em observação (EXC-05). Indicadores de entrega (§9.4) |
| Assinatura durante a rotação indefinida (PEND-03): o cliente pode rejeitar envios durante a janela | Média | Alto | Decidir PEND-03 com Sofia na revisão de segurança ([09:46] Sofia) |
| Secret exposta em log | Baixa | Alto | `redactPaths` (PROP-20). A secret nunca entra nos logs da feature (CA-22) |
| Divergência na contagem de tentativas (PEND-02) | Média | Baixo | Constante isolada em `webhook.retry.ts`. Confirmar com o time |
| O cliente não deduplica e processa eventos duplicados ([09:25] Sofia) | Média | Médio | Documentação destacada no portal ([09:26] Marcos) |
| Prazo apertado e revisão de segurança obrigatória (RES-09) | Média | Médio | Etapa E8 reservada no plano (§13) |

---

## 17. Decisões, premissas e pendências técnicas

### 17.1 Decisões técnicas consolidadas

As decisões abaixo vêm da reunião e estão formalizadas nos ADRs: DEC-01 a DEC-23 (ver §1.4). Entre elas:
- DEC-01, DEC-02, DEC-17 e DEC-18: [ADR-001](adrs/ADR-001-outbox-no-mysql.md).
- DEC-03 a DEC-06: [ADR-002](adrs/ADR-002-worker-processo-separado-polling.md).
- DEC-07, DEC-08 e DEC-19: [ADR-003](adrs/ADR-003-retry-backoff-e-dlq.md).
- DEC-09: [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md).
- DEC-10: [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md).
- DEC-20 a DEC-22: [ADR-006](adrs/ADR-006-contrato-do-evento-payload-e-headers.md).
- DEC-11 a DEC-13 e DEC-23: [ADR-007](adrs/ADR-007-reuso-dos-padroes-existentes.md).
- DEC-14 a DEC-16: [ADR-008](adrs/ADR-008-autorizacao-endpoints-e-customer-id.md).

DEC-22 (snapshot) e DEC-23 (UUID) foram decididas depois do encerramento formal, só entre Larissa, Diego e Bruno ([09:51] Larissa, [09:52] Bruno). DEC-24 (prazo) é uma decisão de produto e não afeta o desenho técnico.

### 17.2 Propostas de implementação feitas neste FDD

| ID | Proposta | Decisão ou requisito de origem | Padrão de código usado |
|---|---|---|---|
| PROP-01 | Uma linha de outbox por par evento/webhook | DEC-17 ([09:34] Bruno), DEC-21 ([09:44] Sofia), DEC-09 ([09:21] Sofia), RF-05 ([09:34] Marcos) | — |
| PROP-02 | id da outbox = `event_id` (UUID gerado na inserção) | DEC-10 ([09:25] Diego), DEC-23 ([09:51] Larissa) | `uuid` v4 (`request-logger.middleware.ts`) e `@db.Char(36)` |
| PROP-03 | Nomes dos modelos `Webhook`, `WebhookOutbox`, `WebhookDelivery` e `WebhookDeadLetter`, das tabelas `webhooks` e `webhook_deliveries` e do enum `WebhookOutboxStatus` | DEC-01, DEC-08, TEC-03, TEC-06, RF-05 | Convenções de `prisma/schema.prisma` |
| PROP-04 | `events` em coluna `Json`, validada com `z.array(z.nativeEnum(OrderStatus)).min(1)` | RF-04 ([09:33] Marcos) | `Customer.address Json`; `z.nativeEnum(OrderStatus)` em `order.schemas.ts` |
| PROP-05 | Campos `attempts`, `nextAttemptAt` e `lastError` | DEC-07 ([09:17] Larissa) | — |
| PROP-06 | Campos `previousSecret` e `previousSecretExpiresAt` | RF-07 ([09:21] Sofia) | — |
| PROP-07 | Nomes dos arquivos e classes do módulo | DEC-13 ([09:27] Bruno) | `src/modules/orders/` |
| PROP-08 | Rotas `/api/v1/webhooks/:id`, `/api/v1/webhooks/:id/rotate-secret` e o prefixo `/api/v1` no replay | RF-03, RF-06, RF-07 | `src/routes/index.ts` |
| PROP-09 | Status codes (201/200/204), listas em `{ data }` e campos editáveis no PATCH | RF-02, RF-03, RF-05 | `OrderController` e `response.ts` |
| PROP-10 | Códigos `WEBHOOK_*` além dos três citados | DEC-12 ([09:29] Larissa) | `INVALID_STATUS_TRANSITION` e `INSUFFICIENT_STOCK` |
| PROP-11 | Classes `Webhook*Error` em `http-errors.ts` | DEC-11, DEC-12 | `InvalidStatusTransitionError` |
| PROP-12 | `fetch` nativo com `AbortSignal.timeout(10_000)` | DEC-19 ([09:42] Diego); "Não vamos botar nada novo" ([09:29] Bruno) | Node >= 20 (`package.json` engines) |
| PROP-13 | `node:crypto`: `randomBytes(32)` em hex para a secret, `createHmac('sha256')` em hex para `X-Signature` | DEC-09 ([09:22] Sofia), RF-02 ([09:31] Marcos) | — |
| PROP-14 | `X-Timestamp` em ISO 8601 | DEC-21 ([09:44] Diego) | Formato do campo `timestamp` ([09:43] Diego) |
| PROP-15 | 2xx = sucesso. Qualquer outro resultado = falha com retry | DEC-07, DEC-19 ([09:42] Diego) | — |
| PROP-16 | Batch de 10, processamento sequencial, espera de 2s entre ciclos e exceções isoladas por evento | DEC-03 ([09:09] Diego), TEC-04 ("batch pequeno", [09:08] Diego), DEC-06 | `src/server.ts` (estrutura de processo) |
| PROP-17 | Uma linha de `webhook_deliveries` por tentativa | RF-05 ([09:34] Marcos) | — |
| PROP-18 | O replay reaproveita a linha da outbox (mesmo id), zera `attempts` e marca `replayedAt`/`replayedById`. Uma segunda chamada retorna 409 | RF-06 ([09:18] Diego), RF-08 ([09:36] Sofia), DEC-10 | `ConflictError` |
| PROP-19 | A secret só aparece nas respostas de criação e de rotação | RF-02 ("devolvida na criação", [09:31] Marcos), RF-07 | — |
| PROP-20 | Eventos de log da feature e `redact` de `*.secret`/`*.previousSecret` | DEC-11 ([09:30] Larissa), RF-08, DEC-09 | `redactPaths` em `src/shared/logger/index.ts` |
| PROP-21 | Scripts `worker` e `worker:dev` | TEC-05 ([09:11] Larissa) | Scripts `start` e `dev` |
| PROP-22 | `publishWebhookEvent` importada direto em `order.service.ts`, sem mudar o construtor | DEC-18 ([09:41] Bruno, [09:41] Diego) | — |
| PROP-23 | Shutdown gracioso do worker | DEC-04 ([09:11] Diego) | `shutdown` em `src/server.ts` |
| PROP-24 | Indicadores operacionais calculados por consulta às tabelas da feature | RF-05, DEC-08, TEC-03 | — |
| PROP-25 | Limpeza das tabelas novas em `tests/setup.ts` | DEC-11 (padrão de testes) | `tests/setup.ts` |
| PROP-26 | `timestamp` do payload = momento da inserção na outbox | DEC-20 ([09:43] Diego), DEC-22 ([09:52] Larissa) | — |

### 17.3 Premissas

| ID | Premissa | Base |
|---|---|---|
| PREM-01 | Só `OrderService.changeStatus` gera eventos. A criação de pedido (`OrderService.create`, `fromStatus = null`) não gera. Na prática, um webhook que escute `PENDING` não recebe nada, porque nenhuma transição de `order.status.ts` leva a `PENDING` | [09:40] Bruno (integração em `changeStatus`); `transitions` em `src/modules/orders/order.status.ts` |
| PREM-02 | Só uma instância do worker roda por ambiente | DEC-06 ([09:12] Diego) |
| PREM-03 | O endpoint de deliveries (CT-06) segue a autorização do CRUD de configuração (qualquer usuário autenticado) | [09:48] Larissa ("Endpoints CRUD de configuração autenticados normal"). A reunião não tratou deliveries à parte |
| PREM-04 | O tamanho do payload real fica muito abaixo de 64KB | "Nenhum evento nosso vai chegar perto disso" ([09:24] Diego) |

### 17.4 Pendências técnicas

| ID | Pendência | Evidência |
|---|---|---|
| PEND-01 | `customer_id` no body ou no path (CT-01 e CT-02) | "no body ou no path" ([09:32] Larissa), sem escolha. O ADR-008 registra o mesmo: a reunião não escolheu entre body e path (DIV-06) |
| PEND-02 | "5 tentativas" quer dizer 5 envios ou 5 retentativas (o que dá 6 envios usando os 5 intervalos)? | [09:17] Larissa; "Total de quase 15 horas entre primeira falha e última tentativa" ([09:17] Diego) |
| PEND-03 | Qual secret assina durante as 24h de grace period e o que acontece com uma nova rotação dentro da janela | [09:21] Sofia ("a antiga fica válida por 24 horas em paralelo") |
| PEND-04 | Onde e com que efeito o limite de 64KB é aplicado: na inserção (o que desfaria a mudança de status) ou no envio (marcando o evento como falha) | [09:23] Sofia, [09:24] Larissa |
| PEND-05 | Recuperação de eventos em `PROCESSING` depois de um crash do worker | Não discutido. Restrições: DEC-06 e DEC-10 |
| PEND-06 | Interação entre retry e ordem por pedido | [09:12] Diego e [09:13] Larissa só trataram o caso sem falhas |
| PEND-07 | Semântica do DELETE: remoção física ou desativação, e o destino dos eventos pendentes, do histórico e da DLQ (`onDelete`) | "DELETE pra remover" ([09:33] Bruno) |
| PEND-08 | O que fazer com eventos já gravados de um webhook desativado depois da inserção | TEC-06 ("estado ativo") sem regra de efeito |
| PEND-09 | Como conciliar `WEBHOOK_INVALID_URL` ([09:28] Bruno) com a validação no schema Zod, que pelo `validate` atual gera `VALIDATION_ERROR` ([09:23] Sofia) | DIV-07 |
| PEND-10 | Papel do estado "falhou" (TEC-03) diante da DLQ em tabela separada (DESC-06) | DIV-05 |
| PEND-11 | Quais são os "campos básicos da order" além de `total_cents` | "tipo total_cents" ([09:43] Diego) |
| PEND-12 | Retenção de `webhook_deliveries` e `webhook_dead_letter`, e o tamanho máximo do `responseBody` armazenado | Não discutido. O arquivamento discutido foi só o da outbox (EXC-01) |
| PEND-13 | Como o ADMIN descobre o `id` de uma linha da DLQ (nenhum endpoint de listagem foi discutido) | Só o replay foi definido ([09:18] Diego) |
| PEND-14 | Autorização por customer: não há vínculo `User`↔`Customer`, e o CRUD fica aberto a qualquer role | [09:32] Bruno, [09:32] Marcos, [09:37] Sofia; `prisma/schema.prisma` |
| PEND-15 | Métricas, alertas e tracing: não definidos | Ausência de fala (§9) |
| PEND-16 | Nome do arquivo do processador: `webhook.worker.ts` ou `webhook.processor.ts` | [09:28] Bruno (TEC-11) |

### 17.5 Divergências entre documentação e código

| ID | Divergência | Fontes | Tratamento |
|---|---|---|---|
| DIV-01 | A reunião cita `stock_quantity`, e o código usa `stockQuantity` | [09:04] Bruno × `prisma/schema.prisma` | Vale o código para nomes. Não há impacto na feature |
| DIV-02 | O payload dito na reunião é snake_case (`order_id`), e o schema e a API usam camelCase (`orderId`) | [09:43] Diego × `prisma/schema.prisma` | O contrato externo (CT-08) segue a reunião. A API REST e o banco seguem o código. O mapeamento é feito em `buildOrderStatusChangedPayload` |
| DIV-03 | O `CODE_DRAFT.md` (Seção 5) registra que não há arquivos de teste, mas `tests/` existe com `auth.test.ts`, `orders.test.ts`, `setup.ts` e `helpers/factories.ts`, configurado em `vitest.config.ts` | `CODE_DRAFT.md` × repositório | O rascunho limitou a leitura a `src/` e `prisma/`. Este FDD usa a estrutura real de `tests/` |
| DIV-04 | A rota de replay foi dita como `/admin/webhooks/...`, mas todas as rotas do projeto ficam sob `/api/v1`, e não há prefixo `/admin` | [09:18] Diego ("Tipo um") × `src/routes/index.ts` e `src/app.ts` | PROP-08: `/api/v1/admin/webhooks/...` |
| DIV-05 | TEC-03 lista o estado "falhou" na outbox, e DESC-06 descartou "marcar failed na própria outbox" no lugar da tabela separada | [09:08] Diego × [09:17] Larissa, [09:18] Diego | A DLQ fica em tabela separada (decisão). `FAILED` só marca o evento movido para a DLQ. A confirmação está em PEND-10 |
| DIV-06 | Sem divergência: o ADR-008 e a transcrição registram que a reunião não escolheu entre body e path para o `customer_id`. O item fica mantido para rastreabilidade | [ADR-008](adrs/ADR-008-autorizacao-endpoints-e-customer-id.md) e [09:32] Larissa | Nenhum. O FDD não escolhe (PEND-01) |
| DIV-07 | O código `WEBHOOK_INVALID_URL` foi citado, mas a validação decidida (Zod via `validate`) gera `VALIDATION_ERROR` | [09:28] Bruno × [09:23] Sofia × `src/middlewares/validate.middleware.ts` | PEND-09 |

### 17.6 Informações não verificáveis

- O comportamento real dos clientes (Atlas Comercial, MaxDistribuição e Nova Cargo) diante de duplicatas e da assinatura. Isso está fora do código e da reunião.
- O volume esperado de eventos, que não foi discutido. A suficiência do batch de 10 a cada 2s depende dele.
- Os ambientes de deploy, como réplicas e supervisor de processo para o worker. Não há configuração de deploy no repositório, além do `docker-compose.yml` do MySQL.
