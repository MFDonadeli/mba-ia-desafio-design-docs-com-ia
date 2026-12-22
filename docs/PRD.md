# PRD: Sistema de Webhooks de Notificação de Pedidos

| Campo | Valor |
|---|---|
| **Produto** | Marcos (Product Manager). Ele trouxe o pedido dos clientes ([09:00] Marcos) e listou os requisitos ([09:31] Marcos) |
| **Técnica** | Larissa (Tech Lead). Ela ficou de abrir o documento de design da feature ([09:50] Larissa) |
| **Status** | Em revisão |
| **Data** | reunião técnica (quinta-feira) |
| **Documentos relacionados** | [RFC](RFC.md) · [FDD](FDD.md) · [ADRs](adrs/) |

**Rastreabilidade:**
- Falas da reunião aparecem como `[hh:mm] Nome` (`TRANSCRICAO.md`).
- Fatos de código trazem o caminho do arquivo, o símbolo e o que ele faz hoje.
- Os IDs `DEC`, `RF`, `RES`, `DESC`, `ADI` e `ABE` vêm de `docs/drafts/DECISIONS_DRAFT.md`.
- Detalhes técnicos não são repetidos aqui: o documento linka o RFC, o FDD ou o ADR correspondente.

---

## 1. Resumo e contexto da feature

A feature envia uma notificação por webhook ao cliente B2B sempre que o status de um pedido dele muda na plataforma.

Três clientes fizeram o pedido formalmente: Atlas Comercial, MaxDistribuição e Nova Cargo. "Os três querem ser notificados em tempo real quando o status dos pedidos deles muda na nossa plataforma" ([09:00] Marcos).

O fluxo é só de saída: "Só saindo da gente pra eles. Eles querem receber, não mandar" ([09:02] Marcos).

**Como é hoje no código:**
- **Consulta usada pelos clientes:** `GET /api/v1/orders`, ligada em `buildOrderRouter` (`src/modules/orders/order.routes.ts`) a `OrderController.list`. Hoje ela devolve a lista paginada de pedidos, com filtros por `status`, `customerId`, `from` e `to`.
- **Mudança de status:** fica em `OrderService.changeStatus` (`src/modules/orders/order.service.ts`). Hoje o método valida a transição, ajusta o estoque, atualiza `order.status` e grava `orderStatusHistory` dentro de `this.prisma.$transaction(...)`. Nenhuma notificação sai do sistema.

A visão geral da solução está no [RFC §3](RFC.md).

## 2. Problema e motivação

| Problema | Evidência |
|---|---|
| Os clientes descobrem as mudanças fazendo polling, e isso deixa a integração lenta e cara | "Hoje eles ficam batendo no GET /orders de tempos em tempos pra ver se mudou alguma coisa, e isso tá deixando a integração lenta e cara pra eles" ([09:00] Marcos) |
| Os clientes não querem ficar atualizando manualmente | "O importante é que não fique pendurado e eles tenham que ficar atualizando manualmente" ([09:02] Marcos) |
| Há risco de perder um cliente | "A Atlas chegou a sugerir que se a gente não entregar isso até fim do trimestre, eles podem migrar pro nosso concorrente" ([09:00] Marcos) |

**O que os clientes esperam:** "qualquer coisa abaixo de 10 segundos já é 'tempo real'" ([09:02] Marcos).

## 3. Público-alvo e cenários de uso

### 3.1 Público-alvo

| Público | Papel | Evidência |
|---|---|---|
| Clientes B2B: Atlas Comercial, MaxDistribuição, Nova Cargo | Recebem as notificações | [09:00] Marcos |
| Usuários que representam o cliente | Cadastram e mantêm os webhooks pela API | "Pela nossa API direto, autenticado com JWT do nosso sistema. A gente tem usuários que representam o cliente" ([09:32] Marcos) |
| Desenvolvedores dos clientes | Integram seguindo o portal de desenvolvedor | "Eu documento no portal pros clientes saberem como integrar via API" ([09:40] Marcos) |
| Administradores internos (role ADMIN) | Reprocessam eventos que falharam | "Tem que ser ADMIN sim. Mexer em fila de entrega de notificação não é coisa de operador" ([09:36] Sofia) |

**Código:**
- `authenticate` (`src/middlewares/auth.middleware.ts`) hoje valida o JWT e preenche `req.user` com `id`, `email` e `role`.
- As roles existentes são `ADMIN` e `OPERATOR` (`enum UserRole`, `prisma/schema.prisma`).

### 3.2 Cenários de uso

| # | Cenário | Evidência |
|---|---|---|
| CEN-01 | O cliente quer ser avisado só quando o pedido vira SHIPPED ou DELIVERED | "Tipo 'só quero saber quando vira SHIPPED e DELIVERED'" ([09:33] Marcos) |
| CEN-02 | O sistema do cliente fica fora do ar durante uma manutenção planejada, e os envios são retentados | "Já tinha cliente nosso com indisponibilidade de duas horas em manutenção planejada" ([09:16] Diego) |
| CEN-03 | O cliente pede uma nova secret, e a antiga continua válida por 24h enquanto ele migra | [09:21] Sofia. Precedente citado: "A gente já teve cliente que vazou secret em log de aplicação dele uma vez" ([09:22] Diego) |
| CEN-04 | O cliente tem vários webhooks cadastrados e precisa saber qual deles originou o envio | "pra cliente que tem vários conseguir saber qual cadastro caiu naquele envio" ([09:44] Sofia) |
| CEN-05 | O cliente quer os detalhes do pedido e consulta a API depois de receber o evento | "Se o cliente quiser detalhes, ele bate no GET /orders/:id depois" ([09:43] Diego). **Código:** `OrderController.getById` → `OrderService.getById` (`src/modules/orders/`) devolve hoje o pedido com items, histórico e customer, ou `NotFoundError('Order')` |
| CEN-06 | O cliente confere o que foi enviado a ele | "esses são os últimos 100 webhooks que vocês mandaram pra mim, sucesso/falha, payload, response, tempo de resposta" ([09:34] Marcos) |
| CEN-07 | Um evento esgota as tentativas, e um ADMIN o reprocessa | "Manual via endpoint admin [...] Recoloca na outbox como pendente" ([09:18] Diego) |
| CEN-08 | O cliente recebe o mesmo evento duas vezes e descarta a duplicata | "Se o cliente recebeu duas vezes, ele dedupica pelo event_id do lado dele" ([09:25] Diego) |

## 4. Objetivos e métricas de sucesso

As metas numéricas abaixo usam só números ditos na reunião. Quando a reunião não deu um número, a meta aparece como "meta a definir". A forma de medir está no [FDD §9.4](FDD.md).

| ID | Objetivo | Métrica | Meta | Evidência |
|---|---|---|---|---|
| PRD-OBJ-01 | Notificar em "tempo real" | Tempo entre a mudança de status e a chegada da notificação ao cliente | **Abaixo de 10 segundos** | "qualquer coisa abaixo de 10 segundos já é 'tempo real'" ([09:02] Marcos) |
| PRD-OBJ-02 | Cobrir indisponibilidades temporárias do cliente | Janela entre a primeira falha e a última tentativa | **Quase 15 horas**, com intervalos de 1m/5m/30m/2h/12h | "Total de quase 15 horas entre primeira falha e última tentativa" ([09:17] Diego); "Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h" ([09:17] Larissa) |
| PRD-OBJ-03 | Histórico de envios visível para o cliente | Quantidade de envios consultáveis por webhook | **Últimos 100 envios** | [09:34] Marcos |
| PRD-OBJ-04 | Nenhuma mudança de status sem notificação registrada | Mudanças de status sem evento registrado | Meta a definir. A regra dita foi: "Não pode ter caso de status mudar e evento não sair" | [09:40] Bruno |
| PRD-OBJ-05 | Substituir o polling dos clientes que pediram a feature | Clientes integrados por webhook | Meta a definir | Pedido dos três clientes ([09:00] Marcos) |
| PRD-OBJ-06 | Entregas bem-sucedidas | Proporção de envios com sucesso | Meta a definir | Sucesso e falha aparecem no histórico ([09:34] Marcos) |

## 5. Escopo

### 5.1 Incluso

| Item | Evidência |
|---|---|
| Notificação a cada mudança de status de pedido | [09:00] Marcos, [09:40] Bruno |
| Cadastro, edição, remoção e listagem de webhooks, com filtro por status | [09:31] Marcos, [09:33] Bruno, [09:33] Marcos |
| Histórico de envios | [09:34] Marcos |
| Assinatura dos envios e rotação de secret | [09:22] Sofia |
| Retentativa automática e reprocessamento manual dos eventos que falharam | [09:17] Larissa, [09:18] Diego |
| Documentação da integração no portal de desenvolvedor | [09:26] Marcos, [09:40] Marcos |

### 5.2 Fora de escopo

| # | Item | Situação | Motivo / evidência |
|---|---|---|---|
| FE-01 | Email ao cliente quando o webhook falha várias vezes (ADI-01) | **Adiado** para a próxima fase | "Email tá fora de escopo dessa fase. Talvez próxima fase, depois que a gente medir o impacto" ([09:37] Larissa); "Email como fallback fica pra próxima fase" ([09:48] Larissa) |
| FE-02 | Dashboard ou painel visual para o cliente (DESC-11) | **Fora de escopo** | "Não, agora não. Só endpoints. Painel é projeto separado do time de frontend" ([09:40] Larissa) |
| FE-03 | Rate limiting de envio (ABE-01) | **Não decidido**, fica em observação | "A gente observa e implementa se virar problema" ([09:39] Diego); "Fica como 'observar e decidir depois'" ([09:39] Larissa) |
| FE-04 | Vários workers em paralelo (ADI-02) | **Adiado** | "isso é problema do futuro, não agora" ([09:13] Diego) |
| FE-05 | Arquivamento dos eventos já entregues (ADI-03) | **Fora desta feature** | "Linhas entregues a gente arquiva depois de 30 dias ou assim, fora do escopo dessa feature" ([09:08] Diego) |
| FE-06 | Permissões mais restritas no cadastro de webhooks (ADI-04) | **Adiado** | "Por enquanto sim. Mais pra frente a gente pode endurecer" ([09:37] Sofia) |
| FE-07 | Webhooks de entrada, do cliente para a plataforma (RES-02) | **Fora de escopo** | "Só saindo da gente pra eles" ([09:02] Marcos) |
| FE-08 | Garantia exactly-once (DESC-09) | **Descartado** | "Garantir exactly-once exigiria coordenação dos dois lados e fica muito mais complexo" ([09:25] Diego) |
| FE-09 | Items do pedido no conteúdo da notificação (DESC-10) | **Descartado** | "Não manda items pra não inflar" ([09:43] Diego) |

## 6. Requisitos funcionais

Contratos, payloads e status codes estão no [FDD §5](FDD.md).

| ID | Requisito | Evidência |
|---|---|---|
| PRD-FR-01 (RF-01) | O cliente é notificado quando o status de um pedido dele muda | [09:00] Marcos |
| PRD-FR-02 (RF-02) | O cliente cadastra um webhook com url e lista de status. A secret é gerada pela plataforma e devolvida na criação | "Endpoint POST. Campos: url, secret é gerada pela gente e devolvida na criação. Lista de status que ele quer receber" ([09:31] Marcos) |
| PRD-FR-03 (RF-03) | O cliente edita um webhook | "PATCH pra editar" ([09:33] Bruno) |
| PRD-FR-04 (RF-03) | O cliente remove um webhook | "DELETE pra remover" ([09:33] Bruno) |
| PRD-FR-05 (RF-03) | O cliente lista os webhooks de um customer | "GET pra listar os webhooks de um customer" ([09:33] Bruno) |
| PRD-FR-06 (RF-04) | Cada webhook escolhe quais status quer receber | "Filtro de eventos é uma lista dos status que o webhook quer ouvir" ([09:33] Marcos) |
| PRD-FR-07 (RF-05) | O cliente consulta os últimos 100 envios, com sucesso/falha, payload, response e tempo de resposta | [09:34] Marcos |
| PRD-FR-08 (RF-07) | O cliente pede uma nova secret pela API, e a antiga continua válida por 24h | "Endpoint pro cliente conseguir pedir nova secret pela API. Quando ele rotaciona, a antiga fica válida por 24 horas em paralelo" ([09:21] Sofia) |
| PRD-FR-09 (RF-06) | Um ADMIN reprocessa manualmente um evento que esgotou as tentativas | "Manual via endpoint admin. Tipo um POST /admin/webhooks/dead-letter/:id/replay. Recoloca na outbox como pendente" ([09:18] Diego); "role ADMIN obrigatório no replay" ([09:36] Larissa) |
| PRD-FR-10 (RF-08) | O reprocessamento registra quem o executou, para auditoria | "o endpoint de admin tem que logar quem fez o replay, pra auditoria" ([09:36] Sofia) |
| PRD-FR-11 (DEC-20) | A notificação traz os dados da mudança: identificador do evento, tipo `order.status_changed`, data/hora, pedido, status de origem e de destino, customer e campos básicos do pedido, sem items | [09:43] Diego; "Bom, mantém payload enxuto" ([09:44] Bruno) |
| PRD-FR-12 (DEC-21) | Cada envio identifica o evento, a assinatura, o horário do envio e o webhook de origem | [09:44] Diego, [09:44] Sofia, [09:45] Diego |

**Sobre o cadastro:** o `customer_id` "é passado no body ou no path. Não vem do JWT" ([09:32] Larissa). A reunião não escolheu entre body e path ([FDD PEND-01](FDD.md)). **Código:** hoje o JWT verificado por `authenticate` (`src/middlewares/auth.middleware.ts`) traz só `sub`, `email` e `role`.

## 7. Requisitos não funcionais

| ID | Requisito | Evidência |
|---|---|---|
| PRD-NFR-01 (RES-01) | **Latência:** menos de 10s | [09:02] Marcos; "A latência mínima vai ser 2 segundos no pior caso. Aceitamos" ([09:10] Larissa) |
| PRD-NFR-02 (DEC-02) | **Consistência:** o evento é registrado junto com a mudança de status. Se o registro falhar, a mudança é desfeita | "Se a outbox falhar de inserir, rollback" ([09:40] Bruno). **Código:** `OrderService.changeStatus` já executa a mudança inteira em `this.prisma.$transaction(...)` |
| PRD-NFR-03 (DEC-10) | **Entrega at-least-once:** o cliente pode receber duplicatas e deduplica pelo identificador do evento | "At-least-once com X-Event-Id pra dedup do lado do cliente. Decisão" ([09:26] Larissa) |
| PRD-NFR-04 (DEC-07, DEC-19) | **Retentativa:** 5 tentativas com backoff de 1m/5m/30m/2h/12h. Sem resposta em 10s, o envio conta como falha | [09:17] Larissa, [09:42] Diego |
| PRD-NFR-05 (DEC-09) | **Autenticidade:** os envios são assinados com HMAC-SHA256, com uma secret por endpoint | [09:22] Sofia |
| PRD-NFR-06 (RES-07) | **Transporte:** só URLs https | "TLS obrigatório. URL do webhook tem que ser https" ([09:23] Sofia) |
| PRD-NFR-07 (RES-08) | **Tamanho:** limite de 64KB, com erro se ultrapassar | "64KB de limite, erro caso ultrapasse" ([09:24] Larissa) |
| PRD-NFR-08 (RES-06) | **Ordem:** garantida só por pedido e enquanto houver um único worker | "Não é garantia de ordering global, só por order_id e enquanto for single-worker" ([09:13] Larissa); "Os clientes nunca pediram garantia de ordering global" ([09:14] Marcos) |
| PRD-NFR-09 (RES-04) | **Sem infraestrutura nova:** usar o MySQL existente | [09:07] Diego. **Código:** `datasource db` com `provider = "mysql"` em `prisma/schema.prisma` |
| PRD-NFR-10 (DEC-04) | **Independência da API:** a entrega roda em processo separado | "Senão se a API reinicia, perde o worker" ([09:11] Diego). **Código:** hoje `src/server.ts` (`bootstrap()`) é o único entry-point e só sobe a API |
| PRD-NFR-11 (DEC-14, DEC-15) | **Acesso:** o cadastro aceita qualquer usuário autenticado "por enquanto", e o reprocessamento exige ADMIN | [09:37] Sofia, [09:36] Larissa. **Código:** `requireRole` (`src/middlewares/auth.middleware.ts`) hoje responde 403 para roles fora da lista |

## 8. Decisões e trade-offs principais

| Decisão | Resumo (decisão e trade-off) | Evidência | ADR |
|---|---|---|---|
| Outbox no MySQL | O evento é gravado na mesma transação da mudança de status. Isso dá consistência sem infraestrutura nova, mas a tabela cresce sem arquivamento | [09:08] Larissa, [09:08] Diego | [ADR-001](adrs/ADR-001-outbox-no-mysql.md) |
| Worker separado, com polling | Até 2s de latência e um único worker, em troca de independência da API | [09:10] Larissa, [09:12] Diego | [ADR-002](adrs/ADR-002-worker-processo-separado-polling.md) |
| Retry, timeout e DLQ | O cliente fora do ar pode ficar quase 15h sem o evento, e a recuperação da DLQ é manual. Em troca, nenhum evento fica pendurado | [09:17] Diego, [09:17] Marcos, [09:18] Diego | [ADR-003](adrs/ADR-003-retry-backoff-e-dlq.md) |
| HMAC com secret por endpoint | Mais escopo (rotação) e revisão obrigatória, em troca de isolar vazamentos | [09:21] Sofia, [09:46] Sofia | [ADR-004](adrs/ADR-004-assinatura-hmac-sha256-secret-por-endpoint.md) |
| At-least-once | "Isso joga responsabilidade pro cliente", em troca de seguir o padrão de mercado | [09:25] Sofia, [09:25] Diego | [ADR-005](adrs/ADR-005-entrega-at-least-once-com-x-event-id.md) |
| Payload enxuto em snapshot | O cliente faz uma chamada extra para obter detalhes, em troca de uma notificação leve e fiel ao momento da mudança | [09:43] Diego, [09:52] Larissa | [ADR-006](adrs/ADR-006-contrato-do-evento-payload-e-headers.md) |
| Reuso dos padrões do projeto | Nada novo de ferramenta, em troca de um módulo igual aos outros | [09:29] Bruno, [09:30] Larissa | [ADR-007](adrs/ADR-007-reuso-dos-padroes-existentes.md) |
| Autorização e `customer_id` | Permissões amplas "por enquanto", em troca de reaproveitar a autenticação atual | [09:32] Larissa, [09:37] Sofia | [ADR-008](adrs/ADR-008-autorizacao-endpoints-e-customer-id.md) |

## 9. Dependências

| Dependência | Tipo | Evidência |
|---|---|---|
| **Prazo de entrega:** três sprints, com a revisão da Sofia incluída no fim (DEC-24) | Prazo | "Combinado. Três sprints com a revisão da Sofia incluída no fim" ([09:47] Larissa) |
| **Confirmação do prazo com a Atlas**, que quer a feature para o fim de novembro (RES-03) | Negócio | "A Atlas quer pra fim de novembro" ([09:45] Marcos); "Eu confirmo prazo com eles" ([09:47] Marcos) |
| **Revisão de segurança antes do deploy:** pelo menos dois dias úteis, com foco em HMAC e geração de secret (RES-09) | Processo | "Reservem pelo menos dois dias úteis pra eu revisar o código de segurança antes do deploy" ([09:46] Sofia); "não esqueçam de me agendar" ([09:49] Sofia) |
| **Sessão de revisão do design** com Bruno e Diego antes de codar | Processo | [09:50] Larissa |
| **Portal de desenvolvedor** com a garantia at-least-once e a forma de integrar | Produto | [09:26] Marcos, [09:40] Marcos |
| **Comunicação com os clientes** | Produto | "Eu atualizo os clientes hoje à tarde" ([09:49] Marcos) |
| **MySQL existente** | Infraestrutura | [09:07] Diego |
| **Alteração em `OrderService.changeStatus`** (`src/modules/orders/order.service.ts`), que hoje muda o status, ajusta o estoque e grava o histórico em transação | Código | "a alteração crítica é dentro do service de orders, no método changeStatus" ([09:40] Bruno) |
| **Novo processo de worker.** Hoje os scripts do `package.json` só sobem a API (`dev`, `start`) | Operação | "criar um src/worker.ts e um script 'npm run worker'" ([09:11] Larissa) |

## 10. Riscos e mitigação

> **Probabilidade e impacto não foram discutidos na reunião.** Os valores abaixo são uma avaliação do autor deste documento.

| ID | Risco | Probabilidade | Impacto | Mitigação | Evidência |
|---|---|---|---|---|---|
| PRD-RISK-01 | **Perda de cliente por atraso:** a Atlas ameaçou migrar para o concorrente | Média | Alto | Prazo de três sprints acompanhado e confirmado com a Atlas | [09:00] Marcos, [09:47] Larissa, [09:47] Marcos |
| PRD-RISK-02 | **A revisão de segurança não entra no cronograma** antes do deploy | Média | Alto | A revisão já está incluída no fim das três sprints, e é preciso agendar a Sofia | [09:46] Sofia, [09:47] Larissa, [09:49] Sofia |
| PRD-RISK-03 | **O cliente não deduplica** os eventos repetidos | Média | Médio | Documentação destacada no portal de desenvolvedor | [09:25] Sofia, [09:26] Marcos |
| PRD-RISK-04 | **Um cliente fora do ar fica sem notificação** por até quase 15h, sem aviso proativo | Média | Médio | Histórico de envios e reprocessamento manual. O email ficou adiado (FE-01) | [09:17] Diego, [09:17] Marcos, [09:37] Larissa |
| PRD-RISK-05 | **Volume alto de chamadas** para um cliente com muitos pedidos mudando de status | Média | Médio | Observar e implementar o limite se virar problema (FE-03) | [09:38] Diego, [09:39] Larissa |
| PRD-RISK-06 | **Permissões amplas no cadastro:** qualquer role autenticada pode usar o CRUD "por enquanto". **Código:** `model User` (`prisma/schema.prisma`) não tem relação com `Customer` | Média | Alto | Revisão de segurança antes do deploy. O endurecimento ficou adiado (FE-06) | [09:37] Sofia; [ADR-008](adrs/ADR-008-autorizacao-endpoints-e-customer-id.md) |
| PRD-RISK-07 | **A base de eventos cresce** sem arquivamento | Média | Médio | Índices em status e data de criação. O arquivamento fica para depois (FE-05) | [09:07] Bruno, [09:08] Diego |
| PRD-RISK-08 | **Vazamento da secret** de um cliente | Baixa | Alto | Secret por endpoint e rotação com 24h em paralelo | [09:21] Sofia, [09:22] Diego |

## 11. Critérios de aceitação

São critérios do ponto de vista do cliente. Os critérios técnicos verificáveis estão no [FDD §15](FDD.md).

| ID | O cliente percebe que... | Evidência |
|---|---|---|
| PRD-CA-01 | ...recebe a notificação em menos de 10 segundos depois da mudança de status, quando o sistema dele está respondendo | [09:02] Marcos |
| PRD-CA-02 | ...recebe só as notificações dos status que escolheu | [09:33] Marcos |
| PRD-CA-03 | ...consegue verificar que a notificação veio da plataforma e não foi adulterada | [09:19] Sofia, [09:22] Sofia |
| PRD-CA-04 | ...continua recebendo depois de ficar fora do ar por algumas horas, porque os envios são retentados | [09:16] Diego, [09:17] Larissa |
| PRD-CA-05 | ...consegue identificar duplicatas pelo identificador do evento | [09:25] Diego |
| PRD-CA-06 | ...consegue cadastrar, editar, remover e listar os seus webhooks pela API | [09:31] Marcos, [09:33] Bruno |
| PRD-CA-07 | ...tem o cadastro recusado se informar uma URL http | [09:23] Sofia |
| PRD-CA-08 | ...recebe a secret na criação e consegue trocá-la sem interrupção por 24h | [09:31] Marcos, [09:21] Sofia |
| PRD-CA-09 | ...consegue ver os últimos 100 envios, com resultado, conteúdo, resposta e tempo | [09:34] Marcos |
| PRD-CA-10 | ...tem um evento que esgotou as tentativas reenviado por um administrador | [09:18] Diego, [09:36] Larissa |

## 12. Estratégia de testes e validação

**Testes automatizados.** Cobrem:
- a consistência entre a mudança de status e o evento;
- o filtro por status;
- a assinatura;
- o retry e o timeout;
- a DLQ e o reprocessamento;
- os endpoints;
- a regressão do fluxo de pedidos.

O plano detalhado está no [FDD §14](FDD.md). A estimativa inclui "Integração no order.service e testes ponta a ponta" ([09:46] Larissa).

**Código:** o projeto já usa `vitest` e `supertest` (`package.json`). `tests/orders.test.ts` hoje cobre criação, transições, estoque, listagem e exclusão de pedidos, e serve de base para a regressão.

**Validação além dos testes:**
- **Revisão de segurança:** Sofia revisa o código de HMAC e de geração de secret antes do deploy ([09:46] Sofia).
- **Revisão de design:** Bruno e Diego revisam o design antes de começar a codar ([09:50] Larissa).
- **Validação com os clientes:** Marcos atualiza os clientes e documenta a integração no portal ([09:49] Marcos, [09:40] Marcos).
