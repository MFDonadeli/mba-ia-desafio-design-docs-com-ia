# Tracker de rastreabilidade

Este tracker liga cada item com ID próprio no PRD, no RFC, no FDD e nos ADRs à sua origem: uma fala da reunião (`TRANSCRICAO.md`) ou um arquivo do código.

**Regras usadas:**
- Cada linha tem uma única fonte. Quando um item tem fala e código, ele aparece em duas linhas com o mesmo ID. Quando tem várias falas, a linha usa a principal.
- Os IDs são os que já existem nos documentos, com o prefixo do documento quando necessário: `PRD-FE-01` para FE-01, `RFC-ALT-01` para A1, `RFC-Q-01` para Q1, `FDD-CA-01` para o CA-01 do FDD.
- Itens sem numeração própria nos documentos recebem o ID do que já os identifica:
  - decisões da Proposta do RFC: `RFC-ADR-00N`, pelo ADR que cada uma linka;
  - alternativas dos ADRs: `ADR-00N-ALT-k`, pela posição na lista "Alternativas Consideradas";
  - linhas da §12 do FDD: `FDD-INT-<arquivo>`.
- **Tipos:** além de Requisito Funcional, Requisito Não Funcional, Decisão, Restrição, Trade-off e Proposta Derivada, o tracker usa Alternativa Descartada, Adiado / Fora de Escopo, Questão em Aberto, Risco, Critério de Aceite, Objetivo, Premissa, Divergência e Integração com Código.
- **Conferência:** toda localização `[hh:mm] Nome` corresponde a uma linha de fala `[hh:mm] Nome:` em `TRANSCRICAO.md`, e todo caminho de código existe no repositório. Ver o resumo no fim.

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
|---|---|---|---|---|---|
| PRD-OBJ-01 | `docs/PRD.md` | Objetivo | Notificar em tempo real: latência abaixo de 10 segundos | TRANSCRICAO | [09:02] Marcos |
| PRD-OBJ-02 | `docs/PRD.md` | Objetivo | Janela de retentativa de quase 15 horas (1m/5m/30m/2h/12h) | TRANSCRICAO | [09:17] Diego |
| PRD-OBJ-03 | `docs/PRD.md` | Objetivo | Histórico com os últimos 100 envios por webhook | TRANSCRICAO | [09:34] Marcos |
| PRD-OBJ-04 | `docs/PRD.md` | Objetivo | Nenhuma mudança de status sem evento registrado (meta a definir) | TRANSCRICAO | [09:40] Bruno |
| PRD-OBJ-05 | `docs/PRD.md` | Objetivo | Substituir o polling dos três clientes solicitantes (meta a definir) | TRANSCRICAO | [09:00] Marcos |
| PRD-OBJ-06 | `docs/PRD.md` | Objetivo | Proporção de entregas bem-sucedidas (meta a definir) | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-01 | `docs/PRD.md` | Requisito Funcional | Notificar o cliente quando o status de um pedido dele muda (RF-01) | TRANSCRICAO | [09:00] Marcos |
| PRD-FR-02 | `docs/PRD.md` | Requisito Funcional | Cadastro por POST com url e status; secret gerada pela plataforma (RF-02) | TRANSCRICAO | [09:31] Marcos |
| PRD-FR-03 | `docs/PRD.md` | Requisito Funcional | Editar webhook por PATCH (RF-03) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-04 | `docs/PRD.md` | Requisito Funcional | Remover webhook por DELETE (RF-03) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-05 | `docs/PRD.md` | Requisito Funcional | Listar os webhooks de um customer por GET (RF-03) | TRANSCRICAO | [09:33] Bruno |
| PRD-FR-06 | `docs/PRD.md` | Requisito Funcional | Filtro de eventos: lista de status por webhook (RF-04) | TRANSCRICAO | [09:33] Marcos |
| PRD-FR-07 | `docs/PRD.md` | Requisito Funcional | Histórico dos últimos 100 envios em GET /webhooks/:id/deliveries (RF-05) | TRANSCRICAO | [09:34] Marcos |
| PRD-FR-08 | `docs/PRD.md` | Requisito Funcional | Rotação de secret pela API, com a antiga válida por 24h (RF-07) | TRANSCRICAO | [09:21] Sofia |
| PRD-FR-09 | `docs/PRD.md` | Requisito Funcional | Replay manual da DLQ por ADMIN, recolocando na outbox (RF-06) | TRANSCRICAO | [09:18] Diego |
| PRD-FR-10 | `docs/PRD.md` | Requisito Funcional | Replay registra em log quem executou, para auditoria (RF-08) | TRANSCRICAO | [09:36] Sofia |
| PRD-FR-11 | `docs/PRD.md` | Requisito Funcional | Payload enxuto com os campos do evento, sem items (DEC-20) | TRANSCRICAO | [09:43] Diego |
| PRD-FR-12 | `docs/PRD.md` | Requisito Funcional | Headers X-Event-Id, X-Signature, X-Timestamp e X-Webhook-Id (DEC-21) | TRANSCRICAO | [09:44] Diego |
| PRD-NFR-01 | `docs/PRD.md` | Requisito Não Funcional | Latência abaixo de 10s (RES-01) | TRANSCRICAO | [09:02] Marcos |
| PRD-NFR-02 | `docs/PRD.md` | Requisito Não Funcional | Evento gravado na mesma transação da mudança de status, com rollback (DEC-02) | TRANSCRICAO | [09:40] Bruno |
| PRD-NFR-02 | `docs/PRD.md` | Requisito Não Funcional | OrderService.changeStatus já executa a mudança em prisma.$transaction | CODIGO | `src/modules/orders/order.service.ts` |
| PRD-NFR-03 | `docs/PRD.md` | Requisito Não Funcional | Entrega at-least-once com deduplicação por X-Event-Id (DEC-10) | TRANSCRICAO | [09:26] Larissa |
| PRD-NFR-04 | `docs/PRD.md` | Requisito Não Funcional | 5 tentativas com backoff 1m/5m/30m/2h/12h (DEC-07) | TRANSCRICAO | [09:17] Larissa |
| PRD-NFR-05 | `docs/PRD.md` | Requisito Não Funcional | Assinatura HMAC-SHA256 com secret por endpoint (DEC-09) | TRANSCRICAO | [09:22] Sofia |
| PRD-NFR-06 | `docs/PRD.md` | Requisito Não Funcional | Só URLs https (RES-07) | TRANSCRICAO | [09:23] Sofia |
| PRD-NFR-07 | `docs/PRD.md` | Requisito Não Funcional | Payload limitado a 64KB, com erro se ultrapassar (RES-08) | TRANSCRICAO | [09:24] Larissa |
| PRD-NFR-08 | `docs/PRD.md` | Requisito Não Funcional | Ordem garantida só por pedido e com um único worker (RES-06) | TRANSCRICAO | [09:13] Larissa |
| PRD-NFR-09 | `docs/PRD.md` | Requisito Não Funcional | Sem infraestrutura nova: MySQL existente (RES-04) | TRANSCRICAO | [09:07] Diego |
| PRD-NFR-09 | `docs/PRD.md` | Requisito Não Funcional | datasource db com provider = "mysql" | CODIGO | `prisma/schema.prisma` |
| PRD-NFR-10 | `docs/PRD.md` | Requisito Não Funcional | Entrega em processo separado da API (DEC-04) | TRANSCRICAO | [09:11] Diego |
| PRD-NFR-10 | `docs/PRD.md` | Requisito Não Funcional | bootstrap() é hoje o único entry-point e só sobe a API | CODIGO | `src/server.ts` |
| PRD-NFR-11 | `docs/PRD.md` | Requisito Não Funcional | CRUD para qualquer autenticado por enquanto; replay exige ADMIN (DEC-14, DEC-15) | TRANSCRICAO | [09:37] Sofia |
| PRD-NFR-11 | `docs/PRD.md` | Requisito Não Funcional | requireRole responde 403 para roles fora da lista | CODIGO | `src/middlewares/auth.middleware.ts` |
| PRD-FE-01 | `docs/PRD.md` | Adiado / Fora de Escopo | Email ao cliente após falhas seguidas: adiado (ADI-01) | TRANSCRICAO | [09:37] Larissa |
| PRD-FE-02 | `docs/PRD.md` | Adiado / Fora de Escopo | Dashboard visual: fora de escopo (DESC-11) | TRANSCRICAO | [09:40] Larissa |
| PRD-FE-03 | `docs/PRD.md` | Adiado / Fora de Escopo | Rate limiting: não decidido, em observação (ABE-01) | TRANSCRICAO | [09:39] Diego |
| PRD-FE-04 | `docs/PRD.md` | Adiado / Fora de Escopo | Vários workers em paralelo: adiado (ADI-02) | TRANSCRICAO | [09:13] Diego |
| PRD-FE-05 | `docs/PRD.md` | Adiado / Fora de Escopo | Arquivamento dos eventos entregues: fora desta feature (ADI-03) | TRANSCRICAO | [09:08] Diego |
| PRD-FE-06 | `docs/PRD.md` | Adiado / Fora de Escopo | Permissões mais restritas no CRUD: adiado (ADI-04) | TRANSCRICAO | [09:37] Sofia |
| PRD-FE-07 | `docs/PRD.md` | Adiado / Fora de Escopo | Webhooks inbound: fora de escopo (RES-02) | TRANSCRICAO | [09:02] Marcos |
| PRD-FE-08 | `docs/PRD.md` | Alternativa Descartada | Exactly-once: descartado (DESC-09) | TRANSCRICAO | [09:25] Diego |
| PRD-FE-09 | `docs/PRD.md` | Alternativa Descartada | Items do pedido no payload: descartado (DESC-10) | TRANSCRICAO | [09:43] Diego |
| PRD-RISK-01 | `docs/PRD.md` | Risco | Atlas pode migrar para o concorrente se a entrega atrasar (RES-03) | TRANSCRICAO | [09:00] Marcos |
| PRD-RISK-02 | `docs/PRD.md` | Risco | Revisão de segurança fora do cronograma antes do deploy (RES-09) | TRANSCRICAO | [09:46] Sofia |
| PRD-RISK-03 | `docs/PRD.md` | Risco | Cliente não deduplica eventos repetidos | TRANSCRICAO | [09:25] Sofia |
| PRD-RISK-04 | `docs/PRD.md` | Risco | Cliente fora do ar fica até quase 15h sem notificação | TRANSCRICAO | [09:17] Diego |
| PRD-RISK-05 | `docs/PRD.md` | Risco | Volume alto de chamadas para um cliente (sem rate limiting) | TRANSCRICAO | [09:38] Diego |
| PRD-RISK-06 | `docs/PRD.md` | Risco | Permissões amplas no CRUD por enquanto | TRANSCRICAO | [09:37] Sofia |
| PRD-RISK-06 | `docs/PRD.md` | Risco | model User não tem relação com Customer | CODIGO | `prisma/schema.prisma` |
| PRD-RISK-07 | `docs/PRD.md` | Risco | Base de eventos cresce sem arquivamento | TRANSCRICAO | [09:07] Bruno |
| PRD-RISK-08 | `docs/PRD.md` | Risco | Vazamento da secret de um cliente | TRANSCRICAO | [09:21] Sofia |
| PRD-CA-01 | `docs/PRD.md` | Critério de Aceite | Notificação chega em menos de 10s | TRANSCRICAO | [09:02] Marcos |
| PRD-CA-02 | `docs/PRD.md` | Critério de Aceite | Cliente recebe só os status escolhidos | TRANSCRICAO | [09:33] Marcos |
| PRD-CA-03 | `docs/PRD.md` | Critério de Aceite | Cliente verifica origem e integridade da notificação | TRANSCRICAO | [09:19] Sofia |
| PRD-CA-04 | `docs/PRD.md` | Critério de Aceite | Envios retentados depois de indisponibilidade do cliente | TRANSCRICAO | [09:16] Diego |
| PRD-CA-05 | `docs/PRD.md` | Critério de Aceite | Cliente identifica duplicatas pelo identificador do evento | TRANSCRICAO | [09:25] Diego |
| PRD-CA-06 | `docs/PRD.md` | Critério de Aceite | Cliente cadastra, edita, remove e lista webhooks | TRANSCRICAO | [09:33] Bruno |
| PRD-CA-07 | `docs/PRD.md` | Critério de Aceite | Cadastro com URL http é recusado | TRANSCRICAO | [09:23] Sofia |
| PRD-CA-08 | `docs/PRD.md` | Critério de Aceite | Secret na criação e troca com 24h de convivência | TRANSCRICAO | [09:21] Sofia |
| PRD-CA-09 | `docs/PRD.md` | Critério de Aceite | Cliente vê os últimos 100 envios | TRANSCRICAO | [09:34] Marcos |
| PRD-CA-10 | `docs/PRD.md` | Critério de Aceite | Evento esgotado é reenviado por um administrador | TRANSCRICAO | [09:18] Diego |
| RFC-ADR-001 | `docs/RFC.md` | Decisão | Proposta: outbox no MySQL gravada na transação de status (link ADR-001) | TRANSCRICAO | [09:08] Larissa |
| RFC-ADR-002 | `docs/RFC.md` | Decisão | Proposta: worker separado com polling de 2s (link ADR-002) | TRANSCRICAO | [09:10] Larissa |
| RFC-ADR-003 | `docs/RFC.md` | Decisão | Proposta: retry 1m/5m/30m/2h/12h, timeout 10s e DLQ (link ADR-003) | TRANSCRICAO | [09:17] Larissa |
| RFC-ADR-004 | `docs/RFC.md` | Decisão | Proposta: HMAC-SHA256 com secret por endpoint e rotação 24h (link ADR-004) | TRANSCRICAO | [09:22] Sofia |
| RFC-ADR-005 | `docs/RFC.md` | Decisão | Proposta: at-least-once com X-Event-Id (link ADR-005) | TRANSCRICAO | [09:26] Larissa |
| RFC-ADR-006 | `docs/RFC.md` | Decisão | Proposta: payload enxuto em snapshot e headers (link ADR-006) | TRANSCRICAO | [09:43] Diego |
| RFC-ADR-007 | `docs/RFC.md` | Decisão | Proposta: reuso dos padrões do projeto (link ADR-007) | TRANSCRICAO | [09:30] Larissa |
| RFC-ADR-008 | `docs/RFC.md` | Decisão | Proposta: CRUD autenticado, replay ADMIN, customer_id na requisição (link ADR-008) | TRANSCRICAO | [09:36] Larissa |
| RFC-ALT-01 | `docs/RFC.md` | Alternativa Descartada | A1 Disparo síncrono: cliente lento travaria a mudança de status | TRANSCRICAO | [09:04] Bruno |
| RFC-ALT-02 | `docs/RFC.md` | Alternativa Descartada | A2 Redis Streams/Cluster: overengineering para time pequeno | TRANSCRICAO | [09:07] Diego |
| RFC-ALT-03 | `docs/RFC.md` | Alternativa Descartada | A3 Trigger do banco: MySQL sem listener nativo | TRANSCRICAO | [09:09] Diego |
| RFC-ALT-04 | `docs/RFC.md` | Alternativa Descartada | A4 Worker no processo da API: restart da API derruba o worker | TRANSCRICAO | [09:11] Diego |
| RFC-ALT-05 | `docs/RFC.md` | Alternativa Descartada | A5 Retry indefinido: evento pendurado para sempre | TRANSCRICAO | [09:15] Diego |
| RFC-ALT-06 | `docs/RFC.md` | Alternativa Descartada | A6 3 tentativas: cobre só cerca de 30 minutos | TRANSCRICAO | [09:16] Diego |
| RFC-ALT-07 | `docs/RFC.md` | Alternativa Descartada | A7 DLQ como failed na outbox: outbox menos limpa | TRANSCRICAO | [09:18] Diego |
| RFC-ALT-08 | `docs/RFC.md` | Alternativa Descartada | A8 Secret global: se vaza uma, vaza tudo | TRANSCRICAO | [09:21] Sofia |
| RFC-ALT-09 | `docs/RFC.md` | Alternativa Descartada | A9 Exactly-once: coordenação dos dois lados, mais complexo | TRANSCRICAO | [09:25] Diego |
| RFC-ALT-10 | `docs/RFC.md` | Alternativa Descartada | A10 Renderizar payload no envio: evento não refletiria o momento | TRANSCRICAO | [09:52] Larissa |
| RFC-ALT-11 | `docs/RFC.md` | Alternativa Descartada | A11 customer_id no JWT: JWT é do operador | TRANSCRICAO | [09:32] Bruno |
| RFC-Q-01 | `docs/RFC.md` | Questão em Aberto | Q1 Rate limiting de saída: observar e decidir depois | TRANSCRICAO | [09:39] Diego |
| RFC-Q-02 | `docs/RFC.md` | Questão em Aberto | Q2 Escala para vários workers: problema do futuro | TRANSCRICAO | [09:13] Diego |
| RFC-Q-03 | `docs/RFC.md` | Questão em Aberto | Q3 Arquivamento da outbox: fora desta feature | TRANSCRICAO | [09:08] Diego |
| RFC-Q-04 | `docs/RFC.md` | Questão em Aberto | Q4 Endurecer permissões do CRUD: mais pra frente | TRANSCRICAO | [09:37] Sofia |
| RFC-Q-05 | `docs/RFC.md` | Questão em Aberto | Q5 Aviso por email: próxima fase | TRANSCRICAO | [09:37] Larissa |
| ADR-001 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Outbox no MySQL com inserção atômica na mudança de status | TRANSCRICAO | [09:08] Larissa |
| ADR-001 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Ponto de integração: OrderService.changeStatus em $transaction | CODIGO | `src/modules/orders/order.service.ts` |
| ADR-001-ALT-1 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Opção escolhida: outbox gravada na mesma transação | TRANSCRICAO | [09:06] Diego |
| ADR-001-ALT-2 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa Descartada | Disparo síncrono no service de orders | TRANSCRICAO | [09:04] Bruno |
| ADR-001-ALT-3 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa Descartada | Redis Streams ou similar | TRANSCRICAO | [09:07] Larissa |
| ADR-001-ALT-4 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Alternativa Descartada | Injetar repository de webhook no OrderService | TRANSCRICAO | [09:41] Diego |
| ADR-002 | `docs/adrs/ADR-002-worker-processo-separado-polling.md` | Decisão | Worker em processo separado, polling de 2s, um único worker | TRANSCRICAO | [09:10] Larissa |
| ADR-002 | `docs/adrs/ADR-002-worker-processo-separado-polling.md` | Decisão | Entry-point atual bootstrap() serve de molde para src/worker.ts (proposto) | CODIGO | `src/server.ts` |
| ADR-002-ALT-1 | `docs/adrs/ADR-002-worker-processo-separado-polling.md` | Decisão | Opção escolhida: polling em loop a cada 2s em processo separado | TRANSCRICAO | [09:09] Diego |
| ADR-002-ALT-2 | `docs/adrs/ADR-002-worker-processo-separado-polling.md` | Alternativa Descartada | Trigger do banco para worker reativo | TRANSCRICAO | [09:09] Bruno |
| ADR-002-ALT-3 | `docs/adrs/ADR-002-worker-processo-separado-polling.md` | Alternativa Descartada | Worker no mesmo processo da API | TRANSCRICAO | [09:11] Diego |
| ADR-002-ALT-4 | `docs/adrs/ADR-002-worker-processo-separado-polling.md` | Alternativa Descartada | Worker com o mesmo Prisma client da API (MUD-02) | TRANSCRICAO | [09:30] Bruno |
| ADR-002-ALT-5 | `docs/adrs/ADR-002-worker-processo-separado-polling.md` | Adiado / Fora de Escopo | Vários workers em paralelo (ADI-02) | TRANSCRICAO | [09:13] Diego |
| ADR-003 | `docs/adrs/ADR-003-retry-backoff-e-dlq.md` | Decisão | Retry com backoff exponencial, timeout de 10s e DLQ separada | TRANSCRICAO | [09:17] Larissa |
| ADR-003-ALT-1 | `docs/adrs/ADR-003-retry-backoff-e-dlq.md` | Decisão | Opção escolhida: teto de 5 tentativas e DLQ em tabela separada | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-2 | `docs/adrs/ADR-003-retry-backoff-e-dlq.md` | Alternativa Descartada | Retry indefinido com backoff | TRANSCRICAO | [09:15] Diego |
| ADR-003-ALT-3 | `docs/adrs/ADR-003-retry-backoff-e-dlq.md` | Alternativa Descartada | 3 tentativas | TRANSCRICAO | [09:16] Bruno |
| ADR-003-ALT-4 | `docs/adrs/ADR-003-retry-backoff-e-dlq.md` | Alternativa Descartada | DLQ marcando failed na própria outbox | TRANSCRICAO | [09:17] Larissa |
| ADR-004 | `docs/adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md` | Decisão | HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h | TRANSCRICAO | [09:22] Sofia |
| ADR-004-ALT-1 | `docs/adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md` | Decisão | Opção escolhida: HMAC-SHA256 com secret única por endpoint | TRANSCRICAO | [09:20] Sofia |
| ADR-004-ALT-2 | `docs/adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md` | Alternativa Descartada | Secret global da plataforma | TRANSCRICAO | [09:21] Sofia |
| ADR-005 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | Entrega at-least-once com deduplicação por X-Event-Id | TRANSCRICAO | [09:26] Larissa |
| ADR-005-ALT-1 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Decisão | Opção escolhida: at-least-once com event_id único | TRANSCRICAO | [09:24] Diego |
| ADR-005-ALT-2 | `docs/adrs/ADR-005-entrega-at-least-once-com-x-event-id.md` | Alternativa Descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| ADR-006 | `docs/adrs/ADR-006-contrato-do-evento-payload-e-headers.md` | Decisão | Contrato do evento: payload snapshot enxuto e headers de entrega | TRANSCRICAO | [09:52] Bruno |
| ADR-006 | `docs/adrs/ADR-006-contrato-do-evento-payload-e-headers.md` | Decisão | Campos do snapshot vêm de model Order e OrderStatusHistory | CODIGO | `prisma/schema.prisma` |
| ADR-006-ALT-1 | `docs/adrs/ADR-006-contrato-do-evento-payload-e-headers.md` | Decisão | Opção escolhida: payload enxuto renderizado na inserção | TRANSCRICAO | [09:43] Diego |
| ADR-006-ALT-2 | `docs/adrs/ADR-006-contrato-do-evento-payload-e-headers.md` | Alternativa Descartada | Incluir os items do pedido | TRANSCRICAO | [09:43] Diego |
| ADR-006-ALT-3 | `docs/adrs/ADR-006-contrato-do-evento-payload-e-headers.md` | Alternativa Descartada | Guardar só order_id e renderizar no envio | TRANSCRICAO | [09:51] Bruno |
| ADR-006-ALT-4 | `docs/adrs/ADR-006-contrato-do-evento-payload-e-headers.md` | Alternativa Descartada | Truncar payloads grandes | TRANSCRICAO | [09:23] Sofia |
| ADR-006-ALT-5 | `docs/adrs/ADR-006-contrato-do-evento-payload-e-headers.md` | Trade-off | Headers sem X-Webhook-Id (lista original, alterada em MUD-03) | TRANSCRICAO | [09:44] Sofia |
| ADR-007 | `docs/adrs/ADR-007-reuso-dos-padroes-existentes.md` | Decisão | Reuso dos padrões existentes no módulo webhooks | TRANSCRICAO | [09:30] Larissa |
| ADR-007 | `docs/adrs/ADR-007-reuso-dos-padroes-existentes.md` | Decisão | Padrão de erros AppError e subclasses com código próprio | CODIGO | `src/shared/errors/http-errors.ts` |
| ADR-007 | `docs/adrs/ADR-007-reuso-dos-padroes-existentes.md` | Decisão | errorMiddleware trata AppError, ZodError e Prisma sem mudança | CODIGO | `src/middlewares/error.middleware.ts` |
| ADR-007-ALT-1 | `docs/adrs/ADR-007-reuso-dos-padroes-existentes.md` | Decisão | Opção escolhida: reuso máximo dos padrões | TRANSCRICAO | [09:27] Bruno |
| ADR-007-ALT-2 | `docs/adrs/ADR-007-reuso-dos-padroes-existentes.md` | Alternativa Descartada | Introduzir ferramentas novas, como outro logger | TRANSCRICAO | [09:29] Bruno |
| ADR-007-ALT-3 | `docs/adrs/ADR-007-reuso-dos-padroes-existentes.md` | Alternativa Descartada | Id auto incremental na outbox | TRANSCRICAO | [09:51] Diego |
| ADR-008 | `docs/adrs/ADR-008-autorizacao-endpoints-e-customer-id.md` | Decisão | Autorização: CRUD autenticado, replay ADMIN, customer_id na requisição | TRANSCRICAO | [09:36] Larissa |
| ADR-008 | `docs/adrs/ADR-008-autorizacao-endpoints-e-customer-id.md` | Decisão | authenticate e requireRole existentes reaproveitados | CODIGO | `src/middlewares/auth.middleware.ts` |
| ADR-008-ALT-1 | `docs/adrs/ADR-008-autorizacao-endpoints-e-customer-id.md` | Decisão | Opção escolhida: customer_id no body ou no path, não do JWT | TRANSCRICAO | [09:32] Larissa |
| ADR-008-ALT-2 | `docs/adrs/ADR-008-autorizacao-endpoints-e-customer-id.md` | Alternativa Descartada | customer_id implícito no JWT (MUD-01) | TRANSCRICAO | [09:31] Marcos |
| ADR-008-ALT-3 | `docs/adrs/ADR-008-autorizacao-endpoints-e-customer-id.md` | Alternativa Descartada | Replay acessível a operadores | TRANSCRICAO | [09:36] Sofia |
| ADR-008-ALT-4 | `docs/adrs/ADR-008-autorizacao-endpoints-e-customer-id.md` | Adiado / Fora de Escopo | CRUD com permissões mais restritas (ADI-04) | TRANSCRICAO | [09:37] Sofia |
| FDD-CT-01 | `docs/FDD.md` | Requisito Funcional | POST de cadastro de webhook com url, events e secret gerada | TRANSCRICAO | [09:31] Marcos |
| FDD-CT-02 | `docs/FDD.md` | Requisito Funcional | GET de listagem dos webhooks de um customer | TRANSCRICAO | [09:33] Bruno |
| FDD-CT-03 | `docs/FDD.md` | Requisito Funcional | PATCH /api/v1/webhooks/:id para editar | TRANSCRICAO | [09:33] Bruno |
| FDD-CT-04 | `docs/FDD.md` | Requisito Funcional | DELETE /api/v1/webhooks/:id para remover | TRANSCRICAO | [09:33] Bruno |
| FDD-CT-05 | `docs/FDD.md` | Requisito Funcional | POST /api/v1/webhooks/:id/rotate-secret | TRANSCRICAO | [09:21] Sofia |
| FDD-CT-06 | `docs/FDD.md` | Requisito Funcional | GET /api/v1/webhooks/:id/deliveries (últimos 100) | TRANSCRICAO | [09:34] Marcos |
| FDD-CT-07 | `docs/FDD.md` | Requisito Funcional | POST /api/v1/admin/webhooks/dead-letter/:id/replay (ADMIN) | TRANSCRICAO | [09:18] Diego |
| FDD-CT-07 | `docs/FDD.md` | Requisito Funcional | requireRole('ADMIN') reaproveitado na rota de replay | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-CT-08 | `docs/FDD.md` | Requisito Funcional | Contrato do webhook enviado: payload snapshot e headers | TRANSCRICAO | [09:43] Diego |
| FDD-EXC-01 | `docs/FDD.md` | Adiado / Fora de Escopo | Arquivamento da outbox e retenção | TRANSCRICAO | [09:08] Diego |
| FDD-EXC-02 | `docs/FDD.md` | Adiado / Fora de Escopo | Vários workers em paralelo | TRANSCRICAO | [09:13] Diego |
| FDD-EXC-03 | `docs/FDD.md` | Adiado / Fora de Escopo | Partição por order_id ou lock pessimista | TRANSCRICAO | [09:13] Diego |
| FDD-EXC-04 | `docs/FDD.md` | Adiado / Fora de Escopo | Email como fallback | TRANSCRICAO | [09:37] Larissa |
| FDD-EXC-05 | `docs/FDD.md` | Adiado / Fora de Escopo | Rate limiting de saída | TRANSCRICAO | [09:39] Diego |
| FDD-EXC-06 | `docs/FDD.md` | Adiado / Fora de Escopo | Dashboard visual | TRANSCRICAO | [09:40] Larissa |
| FDD-EXC-07 | `docs/FDD.md` | Adiado / Fora de Escopo | Webhooks inbound | TRANSCRICAO | [09:02] Marcos |
| FDD-EXC-08 | `docs/FDD.md` | Adiado / Fora de Escopo | Endurecer permissões do CRUD | TRANSCRICAO | [09:37] Sofia |
| FDD-EXC-09 | `docs/FDD.md` | Alternativa Descartada | Disparo síncrono | TRANSCRICAO | [09:04] Bruno |
| FDD-EXC-10 | `docs/FDD.md` | Alternativa Descartada | Redis Streams/Cluster | TRANSCRICAO | [09:07] Diego |
| FDD-EXC-11 | `docs/FDD.md` | Alternativa Descartada | Trigger do banco | TRANSCRICAO | [09:09] Diego |
| FDD-EXC-12 | `docs/FDD.md` | Alternativa Descartada | Worker no processo da API | TRANSCRICAO | [09:11] Diego |
| FDD-EXC-13 | `docs/FDD.md` | Alternativa Descartada | Retry indefinido | TRANSCRICAO | [09:15] Diego |
| FDD-EXC-14 | `docs/FDD.md` | Alternativa Descartada | 3 tentativas | TRANSCRICAO | [09:16] Diego |
| FDD-EXC-15 | `docs/FDD.md` | Alternativa Descartada | DLQ só como failed na outbox | TRANSCRICAO | [09:18] Diego |
| FDD-EXC-16 | `docs/FDD.md` | Alternativa Descartada | Secret global | TRANSCRICAO | [09:21] Sofia |
| FDD-EXC-17 | `docs/FDD.md` | Alternativa Descartada | Truncar payload | TRANSCRICAO | [09:23] Sofia |
| FDD-EXC-18 | `docs/FDD.md` | Alternativa Descartada | Exactly-once | TRANSCRICAO | [09:25] Diego |
| FDD-EXC-19 | `docs/FDD.md` | Alternativa Descartada | Items no payload | TRANSCRICAO | [09:43] Diego |
| FDD-EXC-20 | `docs/FDD.md` | Alternativa Descartada | Injetar repository inteiro no OrderService | TRANSCRICAO | [09:41] Diego |
| FDD-EXC-21 | `docs/FDD.md` | Alternativa Descartada | Renderizar payload no envio | TRANSCRICAO | [09:52] Larissa |
| FDD-EXC-22 | `docs/FDD.md` | Alternativa Descartada | Id auto incremental na outbox | TRANSCRICAO | [09:51] Larissa |
| FDD-EXC-23 | `docs/FDD.md` | Alternativa Descartada | customer_id implícito no JWT | TRANSCRICAO | [09:32] Larissa |
| FDD-PROP-01 | `docs/FDD.md` | Proposta Derivada | Uma linha de outbox por par evento/webhook (base: filtro por webhook) | TRANSCRICAO | [09:34] Bruno |
| FDD-PROP-02 | `docs/FDD.md` | Proposta Derivada | Id da outbox = event_id, UUID gerado na inserção | TRANSCRICAO | [09:25] Diego |
| FDD-PROP-03 | `docs/FDD.md` | Proposta Derivada | Nomes de modelos e enum seguindo as convenções do schema | CODIGO | `prisma/schema.prisma` |
| FDD-PROP-04 | `docs/FDD.md` | Proposta Derivada | Lista events em coluna Json validada com z.nativeEnum(OrderStatus) | TRANSCRICAO | [09:33] Marcos |
| FDD-PROP-05 | `docs/FDD.md` | Proposta Derivada | Campos attempts, nextAttemptAt e lastError | TRANSCRICAO | [09:17] Larissa |
| FDD-PROP-06 | `docs/FDD.md` | Proposta Derivada | Campos previousSecret e previousSecretExpiresAt | TRANSCRICAO | [09:21] Sofia |
| FDD-PROP-07 | `docs/FDD.md` | Proposta Derivada | Nomes dos arquivos e classes do módulo webhooks | TRANSCRICAO | [09:27] Bruno |
| FDD-PROP-08 | `docs/FDD.md` | Proposta Derivada | Rotas concretas sob /api/v1, incluindo o replay admin | CODIGO | `src/routes/index.ts` |
| FDD-PROP-09 | `docs/FDD.md` | Proposta Derivada | Status codes 201/200/204 e listas em { data } | CODIGO | `src/modules/orders/order.controller.ts` |
| FDD-PROP-10 | `docs/FDD.md` | Proposta Derivada | Códigos WEBHOOK_* além dos três citados | TRANSCRICAO | [09:29] Larissa |
| FDD-PROP-11 | `docs/FDD.md` | Proposta Derivada | Classes Webhook*Error em http-errors.ts | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-PROP-12 | `docs/FDD.md` | Proposta Derivada | fetch nativo com AbortSignal.timeout(10_000) | TRANSCRICAO | [09:42] Diego |
| FDD-PROP-13 | `docs/FDD.md` | Proposta Derivada | node:crypto para secret (randomBytes) e HMAC (createHmac) | TRANSCRICAO | [09:22] Sofia |
| FDD-PROP-14 | `docs/FDD.md` | Proposta Derivada | X-Timestamp em ISO 8601 | TRANSCRICAO | [09:44] Diego |
| FDD-PROP-15 | `docs/FDD.md` | Proposta Derivada | 2xx = sucesso; qualquer outro resultado = falha com retry | TRANSCRICAO | [09:42] Diego |
| FDD-PROP-16 | `docs/FDD.md` | Proposta Derivada | Batch de 10, processamento sequencial, espera de 2s entre ciclos | TRANSCRICAO | [09:08] Diego |
| FDD-PROP-17 | `docs/FDD.md` | Proposta Derivada | Uma linha de webhook_deliveries por tentativa | TRANSCRICAO | [09:34] Marcos |
| FDD-PROP-18 | `docs/FDD.md` | Proposta Derivada | Replay reaproveita a linha da outbox e marca replayedAt/replayedById | TRANSCRICAO | [09:18] Diego |
| FDD-PROP-19 | `docs/FDD.md` | Proposta Derivada | Secret só nas respostas de criação e rotação | TRANSCRICAO | [09:31] Marcos |
| FDD-PROP-20 | `docs/FDD.md` | Proposta Derivada | Eventos de log da feature e redact de *.secret | CODIGO | `src/shared/logger/index.ts` |
| FDD-PROP-21 | `docs/FDD.md` | Proposta Derivada | Scripts worker e worker:dev | TRANSCRICAO | [09:11] Larissa |
| FDD-PROP-22 | `docs/FDD.md` | Proposta Derivada | publishWebhookEvent importada direto em order.service.ts | TRANSCRICAO | [09:41] Diego |
| FDD-PROP-23 | `docs/FDD.md` | Proposta Derivada | Shutdown gracioso do worker no molde de server.ts | CODIGO | `src/server.ts` |
| FDD-PROP-24 | `docs/FDD.md` | Proposta Derivada | Indicadores operacionais por consulta às tabelas da feature | TRANSCRICAO | [09:34] Marcos |
| FDD-PROP-25 | `docs/FDD.md` | Proposta Derivada | Limpeza das tabelas novas em tests/setup.ts | CODIGO | `tests/setup.ts` |
| FDD-PROP-26 | `docs/FDD.md` | Proposta Derivada | timestamp do payload = momento da inserção na outbox | TRANSCRICAO | [09:52] Larissa |
| FDD-PEND-01 | `docs/FDD.md` | Questão em Aberto | customer_id no body ou no path | TRANSCRICAO | [09:32] Larissa |
| FDD-PEND-02 | `docs/FDD.md` | Questão em Aberto | 5 tentativas: 5 envios ou 5 retentativas | TRANSCRICAO | [09:17] Larissa |
| FDD-PEND-03 | `docs/FDD.md` | Questão em Aberto | Qual secret assina durante as 24h de grace period | TRANSCRICAO | [09:21] Sofia |
| FDD-PEND-04 | `docs/FDD.md` | Questão em Aberto | Onde e com que efeito o limite de 64KB é aplicado | TRANSCRICAO | [09:24] Larissa |
| FDD-PEND-05 | `docs/FDD.md` | Questão em Aberto | Recuperação de eventos em PROCESSING após crash (restrição: single-worker) | TRANSCRICAO | [09:12] Diego |
| FDD-PEND-06 | `docs/FDD.md` | Questão em Aberto | Interação entre retry e ordem por pedido | TRANSCRICAO | [09:12] Diego |
| FDD-PEND-07 | `docs/FDD.md` | Questão em Aberto | Semântica do DELETE de webhook | TRANSCRICAO | [09:33] Bruno |
| FDD-PEND-08 | `docs/FDD.md` | Questão em Aberto | Eventos já gravados de webhook desativado | TRANSCRICAO | [09:21] Bruno |
| FDD-PEND-09 | `docs/FDD.md` | Questão em Aberto | WEBHOOK_INVALID_URL versus validação Zod (VALIDATION_ERROR) | TRANSCRICAO | [09:28] Bruno |
| FDD-PEND-10 | `docs/FDD.md` | Questão em Aberto | Papel do estado falhou diante da DLQ separada | TRANSCRICAO | [09:08] Diego |
| FDD-PEND-11 | `docs/FDD.md` | Questão em Aberto | Campos básicos da order além de total_cents | TRANSCRICAO | [09:43] Diego |
| FDD-PEND-12 | `docs/FDD.md` | Questão em Aberto | Retenção de deliveries e DLQ e tamanho do responseBody | TRANSCRICAO | [09:08] Diego |
| FDD-PEND-13 | `docs/FDD.md` | Questão em Aberto | Como o ADMIN descobre o id da DLQ | TRANSCRICAO | [09:18] Diego |
| FDD-PEND-14 | `docs/FDD.md` | Questão em Aberto | Autorização por customer sem vínculo User↔Customer | TRANSCRICAO | [09:32] Bruno |
| FDD-PEND-14 | `docs/FDD.md` | Questão em Aberto | model User sem relação com Customer | CODIGO | `prisma/schema.prisma` |
| FDD-PEND-15 | `docs/FDD.md` | Questão em Aberto | Métricas, alertas e tracing não definidos; sem biblioteca no projeto | CODIGO | `package.json` |
| FDD-PEND-16 | `docs/FDD.md` | Questão em Aberto | Nome do arquivo do processador do worker | TRANSCRICAO | [09:28] Bruno |
| FDD-PREM-01 | `docs/FDD.md` | Premissa | Só changeStatus gera eventos | TRANSCRICAO | [09:40] Bruno |
| FDD-PREM-01 | `docs/FDD.md` | Premissa | Nenhuma transição leva a PENDING (tabela transitions) | CODIGO | `src/modules/orders/order.status.ts` |
| FDD-PREM-02 | `docs/FDD.md` | Premissa | Uma única instância do worker por ambiente | TRANSCRICAO | [09:12] Diego |
| FDD-PREM-03 | `docs/FDD.md` | Premissa | Deliveries seguem a autorização do CRUD | TRANSCRICAO | [09:48] Larissa |
| FDD-PREM-04 | `docs/FDD.md` | Premissa | Payload real muito abaixo de 64KB | TRANSCRICAO | [09:24] Diego |
| FDD-DIV-01 | `docs/FDD.md` | Divergência | Reunião cita stock_quantity | TRANSCRICAO | [09:04] Bruno |
| FDD-DIV-01 | `docs/FDD.md` | Divergência | Coluna se chama stockQuantity no schema | CODIGO | `prisma/schema.prisma` |
| FDD-DIV-02 | `docs/FDD.md` | Divergência | Payload dito em snake_case versus camelCase do código | TRANSCRICAO | [09:43] Diego |
| FDD-DIV-03 | `docs/FDD.md` | Divergência | CODE_DRAFT diz que não há testes, mas tests/ existe e está configurado | CODIGO | `vitest.config.ts` |
| FDD-DIV-04 | `docs/FDD.md` | Divergência | Rota /admin dita sem o prefixo /api/v1 usado no projeto | TRANSCRICAO | [09:18] Diego |
| FDD-DIV-04 | `docs/FDD.md` | Divergência | Todas as rotas montadas sob /api/v1 em buildApiRouter | CODIGO | `src/routes/index.ts` |
| FDD-DIV-05 | `docs/FDD.md` | Divergência | Estado falhou (TEC-03) versus DLQ separada (DESC-06) | TRANSCRICAO | [09:08] Diego |
| FDD-DIV-06 | `docs/FDD.md` | Divergência | Sem divergência: ADR-008 e transcrição registram que body ou path não foi escolhido | TRANSCRICAO | [09:32] Larissa |
| FDD-DIV-07 | `docs/FDD.md` | Divergência | WEBHOOK_INVALID_URL citado | TRANSCRICAO | [09:28] Bruno |
| FDD-DIV-07 | `docs/FDD.md` | Divergência | validate gera VALIDATION_ERROR com código fixo | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-CA-01 | `docs/FDD.md` | Critério de Aceite | Mudança de status com webhook interessado cria 1 linha PENDING | TRANSCRICAO | [09:40] Bruno |
| FDD-CA-02 | `docs/FDD.md` | Critério de Aceite | Status não escutado não gera linha na outbox | TRANSCRICAO | [09:34] Bruno |
| FDD-CA-03 | `docs/FDD.md` | Critério de Aceite | Falha em publishWebhookEvent desfaz a mudança de status | TRANSCRICAO | [09:41] Diego |
| FDD-CA-04 | `docs/FDD.md` | Critério de Aceite | Ciclo do worker entrega e marca DELIVERED | TRANSCRICAO | [09:08] Diego |
| FDD-CA-05 | `docs/FDD.md` | Critério de Aceite | X-Signature confere com HMAC-SHA256 do corpo | TRANSCRICAO | [09:22] Sofia |
| FDD-CA-06 | `docs/FDD.md` | Critério de Aceite | Timeout de 10s gera falha e retry em 1m | TRANSCRICAO | [09:42] Diego |
| FDD-CA-07 | `docs/FDD.md` | Critério de Aceite | Intervalos 1m/5m/30m/2h/12h em ordem | TRANSCRICAO | [09:17] Larissa |
| FDD-CA-08 | `docs/FDD.md` | Critério de Aceite | Esgotou as tentativas: linha na DLQ e outbox FAILED | TRANSCRICAO | [09:18] Diego |
| FDD-CA-09 | `docs/FDD.md` | Critério de Aceite | Replay por ADMIN recoloca como PENDING e loga o usuário | TRANSCRICAO | [09:36] Sofia |
| FDD-CA-10 | `docs/FDD.md` | Critério de Aceite | Replay por OPERATOR retorna 403 | TRANSCRICAO | [09:36] Larissa |
| FDD-CA-11 | `docs/FDD.md` | Critério de Aceite | Replay repetido retorna 409 | TRANSCRICAO | [09:18] Diego |
| FDD-CA-12 | `docs/FDD.md` | Critério de Aceite | Cadastro com URL http retorna 400 | TRANSCRICAO | [09:23] Sofia |
| FDD-CA-13 | `docs/FDD.md` | Critério de Aceite | Secret só na resposta de criação, ausente na listagem | TRANSCRICAO | [09:31] Marcos |
| FDD-CA-14 | `docs/FDD.md` | Critério de Aceite | Rotação guarda a secret anterior por 24h | TRANSCRICAO | [09:21] Sofia |
| FDD-CA-15 | `docs/FDD.md` | Critério de Aceite | Deliveries devolve exatamente os 100 mais recentes | TRANSCRICAO | [09:34] Marcos |
| FDD-CA-16 | `docs/FDD.md` | Critério de Aceite | Dois eventos do mesmo pedido entregues em ordem | TRANSCRICAO | [09:12] Diego |
| FDD-CA-17 | `docs/FDD.md` | Critério de Aceite | Só a API não processa eventos; npm run worker processa | TRANSCRICAO | [09:11] Diego |
| FDD-CA-18 | `docs/FDD.md` | Critério de Aceite | Payload com exatamente os campos decididos, sem items | TRANSCRICAO | [09:43] Diego |
| FDD-CA-19 | `docs/FDD.md` | Critério de Aceite | X-Event-Id estável entre tentativas | TRANSCRICAO | [09:25] Diego |
| FDD-CA-20 | `docs/FDD.md` | Critério de Aceite | Suíte existente de pedidos e auth passa sem alteração | CODIGO | `tests/orders.test.ts` |
| FDD-CA-21 | `docs/FDD.md` | Critério de Aceite | Evento entregue em menos de 10s | TRANSCRICAO | [09:02] Marcos |
| FDD-CA-22 | `docs/FDD.md` | Critério de Aceite | Nenhum log contém secret | TRANSCRICAO | [09:22] Diego |
| FDD-INT-order.service.ts | `docs/FDD.md` | Integração com Código | changeStatus chama publishWebhookEvent(tx, ...) na mesma transação | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-INT-order.service.ts | `docs/FDD.md` | Integração com Código | Integração do evento dentro de changeStatus | TRANSCRICAO | [09:40] Bruno |
| FDD-INT-app.ts | `docs/FDD.md` | Integração com Código | buildControllers instancia WebhookRepository/Service/Controller | CODIGO | `src/app.ts` |
| FDD-INT-routes-index.ts | `docs/FDD.md` | Integração com Código | buildApiRouter monta /webhooks e /admin/webhooks | CODIGO | `src/routes/index.ts` |
| FDD-INT-http-errors.ts | `docs/FDD.md` | Integração com Código | Novas classes Webhook*Error ao lado das existentes | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-INT-errors-index.ts | `docs/FDD.md` | Integração com Código | Reexportação das classes novas | CODIGO | `src/shared/errors/index.ts` |
| FDD-INT-auth.middleware.ts | `docs/FDD.md` | Integração com Código | authenticate em todas as rotas; requireRole('ADMIN') no replay | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-INT-validate.middleware.ts | `docs/FDD.md` | Integração com Código | validate aplica os schemas do módulo | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-INT-error.middleware.ts | `docs/FDD.md` | Integração com Código | errorMiddleware trata Webhook*Error sem mudança | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-INT-order.schemas.ts | `docs/FDD.md` | Integração com Código | Modelo para webhook.schemas.ts e webhook.routes.ts | CODIGO | `src/modules/orders/order.schemas.ts` |
| FDD-INT-order.repository.ts | `docs/FDD.md` | Integração com Código | Modelo de $transaction em lote para o repository e o worker | CODIGO | `src/modules/orders/order.repository.ts` |
| FDD-INT-logger | `docs/FDD.md` | Integração com Código | Logs da feature e redact de secrets | CODIGO | `src/shared/logger/index.ts` |
| FDD-INT-database.ts | `docs/FDD.md` | Integração com Código | Worker importa prisma: outra instância por ser outro processo | CODIGO | `src/config/database.ts` |
| FDD-INT-env.ts | `docs/FDD.md` | Integração com Código | Worker reutiliza env (DATABASE_URL, LOG_LEVEL) | CODIGO | `src/config/env.ts` |
| FDD-INT-server.ts | `docs/FDD.md` | Integração com Código | Molde de bootstrap e shutdown para src/worker.ts (proposto) | CODIGO | `src/server.ts` |
| FDD-INT-response.ts | `docs/FDD.md` | Integração com Código | Formato de lista { data } derivado de PaginatedResponse | CODIGO | `src/shared/http/response.ts` |
| FDD-INT-schema.prisma | `docs/FDD.md` | Integração com Código | Novos modelos, enum e back-relation em Customer | CODIGO | `prisma/schema.prisma` |
| FDD-INT-package.json | `docs/FDD.md` | Integração com Código | Scripts worker e worker:dev, sem dependências novas | CODIGO | `package.json` |
| FDD-INT-tests-setup.ts | `docs/FDD.md` | Integração com Código | Limpeza das tabelas novas antes de customer.deleteMany | CODIGO | `tests/setup.ts` |
| FDD-INT-factories.ts | `docs/FDD.md` | Integração com Código | Fábrica createTestWebhook ao lado das existentes | CODIGO | `tests/helpers/factories.ts` |

## Resumo da conferência

Os números abaixo foram calculados por script: os itens identificáveis foram extraídos dos próprios documentos, e cada linha do tracker foi conferida contra `TRANSCRICAO.md` e o sistema de arquivos.

**Cobertura por documento:**

| Documento | Itens identificáveis | Com linha no tracker |
|---|---|---|
| `docs/PRD.md` (PRD-OBJ, PRD-FR, PRD-NFR, FE, PRD-RISK, PRD-CA) | 56 | 56 |
| `docs/RFC.md` (A1–A11, Q1–Q5 e 8 decisões linkadas na Proposta) | 24 | 24 |
| `docs/adrs/*.md` (8 decisões e 29 alternativas) | 37 | 37 |
| `docs/FDD.md` (CT, EXC, PROP, PEND, PREM, DIV, CA e 19 linhas da §12) | 126 | 125 |
| **Total** | **243** | **242 (99,6%)** |

**Linhas por fonte:**

| Indicador | Valor |
|---|---|
| Linhas no tracker | 260 |
| Fonte = TRANSCRICAO | 214 (82,3%) |
| Fonte = CODIGO | 46 (17,7%) |
| Linhas reprovadas na conferência | 0 |

**Item sem linha:**

| Item | Motivo |
|---|---|
| FDD-EXC-24 (jitter, prevenção de SSRF, distributed tracing e alertas operacionais) | O próprio FDD registra que esses mecanismos não foram discutidos na reunião. Não há fala para citar nem arquivo de código que os origine |
