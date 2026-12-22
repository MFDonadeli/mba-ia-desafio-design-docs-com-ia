# RFC: Webhooks de notificação de mudança de status de pedidos

| Campo | Valor |
|---|---|
| **Autor** | Larissa (Tech Lead). Ela ficou de abrir o documento de design: "Eu vou abrir o doc de design da feature e marcar uma sessão pro Bruno e o Diego revisarem comigo antes da gente começar a codar" ([09:50] Larissa, TEC-10) |
| **Status** | Em revisão. A revisão foi combinada antes de começar a codar ([09:50] Larissa) |
| **Data** | reunião técnica (quinta-feira), aberta em [09:00] Larissa |
| **Revisores** | Bruno (Eng. Pleno, Pedidos) e Diego (Eng. Sênior, Plataforma), na sessão de revisão ([09:50] Larissa); Sofia (Eng. Segurança), na revisão de segurança ([09:46] Sofia); Marcos (Product Manager), que trouxe os requisitos ([09:31] Marcos) |

---

## 1. Resumo (TL;DR)

Propomos notificar os clientes B2B por **webhooks outbound** quando o status de um pedido muda ([09:00] Marcos, [09:02] Marcos). A proposta tem quatro partes:

- **Outbox no MySQL existente.** A mudança de status grava um evento em uma tabela de outbox na mesma transação ([09:06] Diego, [09:08] Larissa).
- **Worker separado.** Um worker roda em outro processo e lê a outbox por polling a cada 2s ([09:09] Diego, [09:10] Larissa, [09:11] Diego).
- **Entrega com retry.** O worker envia cada evento com garantia **at-least-once**, com retry em backoff exponencial e DLQ em tabela separada ([09:17] Larissa, [09:18] Diego, [09:26] Larissa).
- **Segurança e padrões.** Cada envio é assinado com **HMAC-SHA256**, usando uma secret por endpoint ([09:22] Sofia). O módulo reaproveita os padrões que o projeto já tem ([09:30] Larissa).

A proposta não sobe infraestrutura nova ([09:07] Diego) e atende ao limite de latência de "abaixo de 10 segundos" ([09:02] Marcos, [09:09] Diego).

## 2. Contexto e problema

Três clientes B2B (Atlas Comercial, MaxDistribuição e Nova Cargo) pediram para ser avisados quando o status dos pedidos deles muda ([09:00] Marcos). Hoje esses clientes "ficam batendo no GET /orders de tempos em tempos pra ver se mudou alguma coisa, e isso tá deixando a integração lenta e cara pra eles" ([09:00] Marcos). A Atlas sinalizou que pode "migrar pro nosso concorrente" se a entrega atrasar ([09:00] Marcos).

As restrições que orientam a proposta são:

- **Latência:** "qualquer coisa abaixo de 10 segundos já é 'tempo real'" ([09:02] Marcos).
- **Escopo só outbound:** "Só saindo da gente pra eles. Eles querem receber, não mandar" ([09:02] Marcos).
- **Time pequeno, sem infraestrutura nova:** "a gente é um time pequeno. Subir Redis Cluster pra isso é overengineering. Outbox no MySQL existente resolve" ([09:07] Diego).
- **Mesmo banco e mesma stack, mas em outro processo:** "Sim, mesmo banco, mesma stack. Só não pode ser o mesmo processo" ([09:11] Diego).
- **Transação de status já pesada:** a transação de mudança de status "atualiza orders, insere na order_status_history, decrementa stock_quantity" ([09:04] Bruno). Mesmo assim, "Não pode ter caso de status mudar e evento não sair" ([09:40] Bruno).
- **Dados saindo da nossa infraestrutura:** "O cliente tem que conseguir validar que a requisição veio realmente da gente, e que ninguém adulterou o payload no meio" ([09:19] Sofia).

**Problema:** "a gente dispara isso sincronamente no service de orders quando o status muda, ou faz algum tipo de fila/outbox?" ([09:03] Larissa). A solução precisa:

- avisar o cliente em menos de 10s ([09:02] Marcos);
- não colocar uma chamada HTTP dentro da transação de pedidos ([09:04] Bruno);
- não perder eventos ([09:40] Bruno);
- não subir infraestrutura nova ([09:07] Diego).

## 3. Proposta técnica

### 3.1 Visão geral

```
OrderService.changeStatus ──(mesma transação)──► webhook_outbox (MySQL)
                                                     │
                                       polling a cada 2s (processo separado)
                                                     ▼
                                                  worker ──HTTPS + HMAC──► endpoint do cliente
                                                     │
                                        5 tentativas esgotadas
                                                     ▼
                                          webhook_dead_letter ──replay manual (ADMIN)──► outbox
```

Cada parte do fluxo vem de uma fala:

| Parte do fluxo | Origem |
|---|---|
| Outbox gravada na mesma transação da mudança de status | [09:06] Diego, [09:40] Bruno |
| Polling a cada 2s, em processo separado | [09:09] Diego, [09:11] Diego |
| Envio por HTTPS, assinado com HMAC | [09:20] Sofia, [09:23] Sofia |
| 5 tentativas antes da DLQ | [09:17] Larissa |
| DLQ em tabela separada, com replay manual | [09:18] Diego |
| Replay só por ADMIN | [09:36] Larissa |

### 3.2 Componentes

**Registro do evento: outbox transacional no MySQL.** Propomos gravar o evento em uma tabela de outbox, dentro da mesma transação que muda o status. Assim, "se a transação principal commitou, o evento foi registrado, e se ela deu rollback, o evento some junto" ([09:06] Diego). Se a gravação na outbox falhar, a transação inteira sofre rollback ([09:40] Bruno). O filtro por status acontece na hora da gravação: "Se nenhum webhook do customer quer aquele status, nem insere" ([09:34] Bruno). Detalhes no [ADR-001](adrs/ADR-001-outbox-no-mysql.md).

**Consumo: worker separado em polling.** Propomos um worker em processo próprio, porque "se a API reinicia, perde o worker" ([09:11] Diego). O worker usa o mesmo banco e a mesma stack da API ([09:11] Diego). Ele faz polling a cada 2s, e por enquanto roda uma única instância, com ordem implícita por `order_id` ([09:12] Diego). Detalhes no [ADR-002](adrs/ADR-002-worker-processo-separado-polling.md).

**Falhas: retry, timeout e DLQ.** Propomos 5 tentativas com backoff de 1m/5m/30m/2h/12h ([09:17] Larissa). Uma chamada sem resposta em 10s conta como falha ([09:42] Diego). Quando as tentativas se esgotam, o evento vai para uma DLQ em tabela separada ([09:18] Diego). Um ADMIN pode reenviá-lo pelo endpoint de replay ([09:18] Diego, [09:36] Larissa). Detalhes no [ADR-003](adrs/ADR-003-retry-backoff-e-dlq.md).

**Autenticidade: HMAC-SHA256.** Propomos assinar o corpo de cada envio com HMAC-SHA256. Cada endpoint tem a sua secret, que pode ser rotacionada com 24h de convivência entre a antiga e a nova ([09:22] Sofia). A URL do webhook tem de ser https ([09:23] Sofia). Detalhes no [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md).

**Garantia de entrega: at-least-once.** O cliente pode receber o mesmo evento mais de uma vez e deduplica pelo `X-Event-Id` ([09:25] Diego, [09:26] Larissa). Detalhes no [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md).

**Contrato do evento.** Propomos um payload JSON enxuto, sem os items do pedido ([09:43] Diego, [09:44] Bruno). O payload é montado como snapshot no momento da gravação na outbox ([09:52] Larissa, [09:52] Bruno). Os headers são `X-Event-Id`, `X-Signature`, `X-Timestamp` e `X-Webhook-Id` ([09:44] Diego, [09:44] Sofia, [09:45] Diego). Eventos acima de 64KB geram erro e não são enviados ([09:24] Larissa). Detalhes no [ADR-006](adrs/ADR-006-contrato-do-evento-payload-e-headers.md).

**Código: reuso dos padrões existentes.** O webhook vira um módulo em `src/modules/webhooks` (proposto), igual aos outros domínios ([09:27] Bruno). Ele usa AppError, Pino, o middleware de erro, schemas Zod e códigos de erro com prefixo `WEBHOOK_` ([09:29] Larissa, [09:30] Larissa). Detalhes no [ADR-007](adrs/ADR-007-reuso-dos-padroes-existentes.md).

**Acesso: autorização e `customer_id`.** O CRUD de configuração aceita qualquer usuário autenticado ([09:37] Sofia). O replay da DLQ exige a role ADMIN e registra quem o executou ([09:36] Sofia, [09:36] Larissa). O `customer_id` vem da requisição, e não do JWT ([09:32] Larissa). Detalhes no [ADR-008](adrs/ADR-008-autorizacao-endpoints-e-customer-id.md).

### 3.3 Superfície exposta ao cliente

- **CRUD de webhooks.** Cadastro por POST, com a secret gerada pela plataforma ([09:31] Marcos), além de PATCH, DELETE e GET ([09:33] Bruno).
- **Rotação de secret.** Um endpoint para o cliente pedir uma secret nova ([09:21] Sofia).
- **Histórico de entregas.** `GET /webhooks/:id/deliveries` traz os últimos 100 envios ([09:34] Marcos).

## 4. Alternativas consideradas

Todas as alternativas abaixo foram discutidas e descartadas na reunião. A coluna "Trade-off" traz o motivo do descarte, como foi dito.

| # | Alternativa | Trade-off que levou ao descarte | Origem |
|---|---|---|---|
| A1 | **Disparo síncrono** do webhook dentro do service de orders | "qualquer cliente lento vai travar mudança de status pra outros pedidos". Além disso, "se o cliente tiver fora do ar, o que a gente faz, dá rollback na mudança de status? Não dá" | [09:03] Larissa (levantou), [09:04] Bruno, [09:06] Diego ("Síncrono está fora de questão"). Ver [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| A2 | **Redis Streams / Redis Cluster** como fila | "a gente acabaria precisando subir mais infra" ([09:07] Larissa). Para um time pequeno, "é overengineering" ([09:07] Diego) | [09:07] Larissa, [09:07] Diego. Ver [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| A3 | **Trigger do banco** para o worker reagir sem polling | O MySQL "não tem listener nativo tipo o NOTIFY/LISTEN do Postgres". Avisar o worker exigiria um improviso que "fica esquisito". "Polling de 2 segundos atende o requisito de 'abaixo de 10 segundos' tranquilo" | [09:09] Bruno (levantou), [09:09] Diego. Ver [ADR-002](adrs/ADR-002-worker-processo-separado-polling.md) |
| A4 | **Worker no mesmo processo da API** | "se a API reinicia, perde o worker" | [09:11] Diego. Ver [ADR-002](adrs/ADR-002-worker-processo-separado-polling.md) |
| A5 | **Retry indefinido** com backoff | "traz o problema de evento ficar pendurado pra sempre se o cliente sumiu" | [09:15] Diego. Ver [ADR-003](adrs/ADR-003-retry-backoff-e-dlq.md) |
| A6 | **3 tentativas** de retry | "a gente retentaria três vezes em 30 minutos e mataria. Já tinha cliente nosso com indisponibilidade de duas horas em manutenção planejada" | [09:16] Bruno (propôs), [09:16] Diego. Ver [ADR-003](adrs/ADR-003-retry-backoff-e-dlq.md) |
| A7 | **DLQ como "failed" na própria outbox** | Com a tabela separada, fica "Mais limpa a leitura da outbox principal", e o evento "fica como evidence pra debug e reprocessamento" | [09:17] Larissa (levantou), [09:18] Diego. Ver [ADR-003](adrs/ADR-003-retry-backoff-e-dlq.md) |
| A8 | **Secret global** da plataforma | "Senão se vaza uma, vaza tudo" | [09:21] Sofia. Ver [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md) |
| A9 | **Exactly-once** | "exigiria coordenação dos dois lados e fica muito mais complexo" | [09:25] Diego. Ver [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| A10 | **Renderizar o payload no envio**, guardando só o `order_id` | "Se o pedido mudar depois, o evento ainda reflete o estado de quando o status mudou. Senão tem caso esquisito" | [09:51] Bruno (levantou), [09:52] Larissa. Ver [ADR-006](adrs/ADR-006-contrato-do-evento-payload-e-headers.md) |
| A11 | **`customer_id` implícito no JWT** | "o JWT atual é do usuário operador, não do cliente" | [09:31] Marcos (propôs), [09:32] Bruno, [09:32] Larissa. Ver [ADR-008](adrs/ADR-008-autorizacao-endpoints-e-customer-id.md) |

## 5. Questões em aberto

Estes pontos foram levantados na reunião e ficaram sem decisão ou para depois ([09:39] Larissa, [09:48] Larissa). Pedimos aos revisores que os considerem.

| # | Questão | Situação na reunião | Origem |
|---|---|---|---|
| Q1 | **Rate limiting de saída:** "Se o cliente tem 50 pedidos mudando de status em um minuto, a gente bombardeia ele com 50 chamadas?" | Não decidido: "A gente observa e implementa se virar problema. Mas vale registrar como ponto em aberto". Larissa registrou como "observar e decidir depois", e o resumo repete: "Rate limiting de saída a gente observa" | [09:38] Diego, [09:39] Diego, [09:39] Larissa, [09:48] Larissa |
| Q2 | **Escala para vários workers:** "Aí dá pra particionar por order_id, ou usar lock pessimista" | Adiado: "Mas isso é problema do futuro, não agora" | [09:13] Bruno (perguntou), [09:13] Diego |
| Q3 | **Arquivamento da outbox:** "Linhas entregues a gente arquiva depois de 30 dias ou assim" | Fora desta entrega: "fora do escopo dessa feature". O prazo ficou em "30 dias ou assim" | [09:08] Diego |
| Q4 | **Endurecer as permissões do CRUD** de configuração | Adiado sem fase: "Por enquanto sim. Mais pra frente a gente pode endurecer" | [09:36] Marcos (perguntou), [09:37] Sofia |
| Q5 | **Aviso por email** ao cliente com falhas seguidas | Adiado: "Email tá fora de escopo dessa fase. Talvez próxima fase, depois que a gente medir o impacto". O resumo repete: "Email como fallback fica pra próxima fase" | [09:37] Marcos (pediu), [09:37] Larissa, [09:48] Larissa |

## 6. Impacto e riscos

### 6.1 Impacto

**No sistema:**
- **`changeStatus` alterado.** O `changeStatus` do service de orders passa a gravar na outbox dentro da transação: "a alteração crítica é dentro do service de orders, no método changeStatus" ([09:40] Bruno). Ver [ADR-001](adrs/ADR-001-outbox-no-mysql.md).
- **Novo processo.** Surge um segundo processo, o worker, com entry-point e script próprios: "criar um src/worker.ts e um script 'npm run worker'" ([09:11] Larissa). Ele abre uma instância própria de Prisma: "instância nova porque é outro processo Node" ([09:30] Bruno). Ver [ADR-002](adrs/ADR-002-worker-processo-separado-polling.md).
- **Novos recursos.** Entram:
  - um módulo `webhooks` no padrão dos outros domínios ([09:27] Bruno, [09:30] Larissa);
  - a tabela de DLQ ([09:18] Diego), além da outbox ([09:06] Diego);
  - a rota de replay `POST /admin/webhooks/dead-letter/:id/replay` ([09:18] Diego). Ver [ADR-008](adrs/ADR-008-autorizacao-endpoints-e-customer-id.md).
- **Sem infraestrutura nova.** Tudo roda no MySQL existente: "Outbox no MySQL existente resolve" ([09:07] Diego).
- **Latência:** "A latência mínima vai ser 2 segundos no pior caso. Aceitamos" ([09:10] Larissa). Ver [ADR-002](adrs/ADR-002-worker-processo-separado-polling.md).

**No time e nos clientes:**
- **Os clientes precisam deduplicar eventos.** "Isso joga responsabilidade pro cliente" ([09:25] Sofia). Marcos se ofereceu para documentar isso: "Eu posso documentar isso bem destacado no portal de desenvolvedor pros clientes" ([09:26] Marcos). Ver [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md).
- **A recuperação da DLQ é manual:** "Manual via endpoint admin" ([09:18] Diego). Ela é feita só por ADMIN, porque "Mexer em fila de entrega de notificação não é coisa de operador" ([09:36] Sofia). Ver [ADR-003](adrs/ADR-003-retry-backoff-e-dlq.md).
- **O deploy depende da revisão de segurança:** "Reservem pelo menos dois dias úteis pra eu revisar o código de segurança antes do deploy" ([09:46] Sofia), "só não esqueçam de me agendar" ([09:49] Sofia). Ver [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md).

### 6.2 Riscos

| Risco | Origem |
|---|---|
| **A outbox cresce sem arquivamento.** Bruno perguntou: "Se acumular muito evento na tabela, o worker não fica lento?". O arquivamento ficou "fora do escopo dessa feature" (Q3) | [09:07] Bruno, [09:08] Diego; [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| **Permissões abertas no CRUD.** O CRUD pode ser usado por qualquer role autenticada "Por enquanto", e o endurecimento ficou para "Mais pra frente" (Q4) | [09:36] Marcos, [09:37] Sofia; [ADR-008](adrs/ADR-008-autorizacao-endpoints-e-customer-id.md) |
| **Não há vínculo entre `User` e `Customer`.** Na reunião, Bruno observou que "o JWT atual é do usuário operador, não do cliente", e Marcos explicou que "A gente tem usuários que representam o cliente". Por isso o `customer_id` "é passado no body ou no path. Não vem do JWT". A análise do código feita com IA mostrou que o schema atual não tem vínculo entre `User` e `Customer` (ADR-008). Pedimos aos revisores que avaliem este ponto junto com o risco anterior | [09:32] Bruno, [09:32] Marcos, [09:32] Larissa; [ADR-008](adrs/ADR-008-autorizacao-endpoints-e-customer-id.md) |
| **Rajadas de chamadas para o cliente.** Diego perguntou: "a gente bombardeia ele com 50 chamadas?". Ficou para "observar e decidir depois" (Q1) | [09:38] Diego, [09:39] Larissa |
| **A ordem só é garantida com um único worker.** "Se a gente escala pra múltiplos workers em paralelo no futuro, perde a garantia". A limitação registrada é: "Não é garantia de ordering global, só por order_id e enquanto for single-worker" (Q2) | [09:12] Diego, [09:13] Larissa; [ADR-002](adrs/ADR-002-worker-processo-separado-polling.md) |
| **Um cliente fora do ar pode ficar muito tempo sem eventos.** Diego estimou "quase 15 horas entre primeira falha e última tentativa", e Marcos aceitou: "Acho aceitável". O aviso por email ficou para a próxima fase (Q5) | [09:17] Diego, [09:17] Marcos, [09:37] Larissa; [ADR-003](adrs/ADR-003-retry-backoff-e-dlq.md) |
| **Eventos duplicados.** "Pode acontecer de o cliente receber o mesmo evento duas vezes. Ele tem que estar preparado" | [09:24] Diego, [09:25] Sofia; [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| **Prazo fixo para trocar a secret.** "a antiga fica válida por 24 horas em paralelo [...] Depois disso, a antiga morre". Há precedente: "A gente já teve cliente que vazou secret em log de aplicação dele uma vez" | [09:21] Sofia, [09:22] Diego; [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md) |
| **Decisões tomadas sem parte do grupo.** O snapshot do payload e o uso de UUID na outbox foram decididos depois que Marcos e Sofia saíram da call, só entre Larissa, Diego e Bruno | Quando estas falas aconteceram, Marcos e Sofia já tinham saído da call. UUID: [09:51] Larissa. Snapshot: [09:52] Larissa, [09:52] Diego, [09:52] Bruno; [ADR-006](adrs/ADR-006-contrato-do-evento-payload-e-headers.md) |
| **Risco de negócio.** A Atlas "pode migrar pro nosso concorrente" se a entrega atrasar | [09:00] Marcos |

## 7. Decisões relacionadas

| ADR | Fala que fechou a decisão |
|---|---|
| [ADR-001: Padrão outbox no MySQL com inserção atômica na mudança de status](adrs/ADR-001-outbox-no-mysql.md) | "Tá decidido então: outbox em MySQL" ([09:08] Larissa) |
| [ADR-002: Worker em processo separado, com polling de 2s e um único worker](adrs/ADR-002-worker-processo-separado-polling.md) | "Worker em polling, 2s" ([09:10] Larissa) |
| [ADR-003: Retry com backoff exponencial, timeout de 10s e DLQ em tabela separada](adrs/ADR-003-retry-backoff-e-dlq.md) | "Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h" ([09:17] Larissa) |
| [ADR-004: Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h](adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md) | "Decidido: HMAC-SHA256 sobre o corpo do request, secret por endpoint, suporte a rotação com grace period de 24h" ([09:22] Sofia) |
| [ADR-005: Entrega at-least-once com deduplicação por X-Event-Id](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) | "At-least-once com X-Event-Id pra dedup do lado do cliente. Decisão" ([09:26] Larissa) |
| [ADR-006: Contrato do evento, com payload em snapshot enxuto e headers de entrega](adrs/ADR-006-contrato-do-evento-payload-e-headers.md) | "Beleza, snapshot. Decidido" ([09:52] Bruno) |
| [ADR-007: Reuso dos padrões existentes do projeto no módulo `webhooks`](adrs/ADR-007-reuso-dos-padroes-existentes.md) | "Decisão: reuso máximo do que já existe" ([09:30] Larissa) |
| [ADR-008: Autorização dos endpoints de webhook e origem do `customer_id`](adrs/ADR-008-autorizacao-endpoints-e-customer-id.md) | "Decidido, role ADMIN obrigatório no replay e a gente reaproveita o requireRole que já existe" ([09:36] Larissa) |
