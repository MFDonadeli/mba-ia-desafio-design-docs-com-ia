# Rascunho de Decisões — Sistema de Webhooks de Notificação de Pedidos

> **Fonte única:** `TRANSCRICAO.md` (reunião técnica, quinta-feira, 09:00–09:53).
> **Participantes:** Larissa (Tech Lead), Marcos (PM), Bruno (Eng. Pleno, Pedidos), Diego (Eng. Sênior, Plataforma), Sofia (Eng. Segurança).
> **Status:** rascunho para revisão. Todos os itens se apoiam em pelo menos uma fala da reunião.

**Legenda do nível de segurança:**
- **Alta:** dito literalmente.
- **Média:** depende de juntar várias falas.
- **Baixa:** existe uma fala literal, mas não está claro se aquilo foi decidido ou em qual categoria entra.

---

## 1. Decisões fechadas

| ID | Descrição | Evidência | Rastreamento | Nível de segurança | Observação |
|---|---|---|---|---|---|
| DEC-01 | Usar o padrão outbox sobre o MySQL existente para registrar os eventos de webhook | "Tá decidido então: outbox em MySQL." | [09:08] Larissa | Alta | Alternativas descartadas: envio síncrono (DESC-01) e Redis Streams/Cluster (DESC-02). Confirmado no resumo final ([09:48] Larissa). |
| DEC-02 | A inserção na `webhook_outbox` ocorre dentro da mesma transação do `changeStatus` do order service. Se a inserção falhar, toda a transação sofre rollback | "A gente vai inserir na webhook_outbox dentro da mesma transação. Se a outbox falhar de inserir, rollback." | [09:40] Bruno | Alta | Diego reforçou: "Se ficar fora da transação, perde a garantia toda" ([09:41] Diego). Também se encaixa em Restrições: "Não pode ter caso de status mudar e evento não sair" ([09:40] Bruno). |
| DEC-03 | O worker lê a outbox por polling em loop a cada 2 segundos | "Vamos registrar isso como uma decisão. Worker em polling, 2s." | [09:10] Larissa | Alta | Proposta de Diego em [09:09] Diego, aceita por Marcos em [09:10] Marcos. |
| DEC-04 | O worker roda como processo separado da API, nunca dentro da mesma instância | "o worker tem que rodar como processo separado, não dentro da mesma instância da API" | [09:11] Diego | Alta | Motivo: "se a API reinicia, perde o worker". Também se encaixa em Restrições: "Só não pode ser o mesmo processo" ([09:11] Diego). |
| DEC-05 | O worker usa uma instância própria de `PrismaClient`, com o mesmo banco e a mesma `DATABASE_URL` | "Separado. PrismaClient é por processo. Mesmo banco, mesma DATABASE_URL, mas instância nova" | [09:30] Bruno | Alta | Estado final de **MUD-02**. |
| DEC-06 | Operar com um único worker (single-worker) por enquanto | "Por enquanto, single-worker e ordering implícita por order_id." | [09:12] Diego | Alta | A escala para múltiplos workers foi adiada (ADI-02). A limitação de ordering que resulta disso está em RES-06. |
| DEC-07 | Retry com backoff exponencial: 5 tentativas, com intervalos de 1m/5m/30m/2h/12h. Depois disso, o evento vai para a DLQ | "Decidido: 5 tentativas, backoff 1m/5m/30m/2h/12h." | [09:17] Larissa | Alta | Alternativas descartadas: retry indefinido (DESC-04) e 3 tentativas (DESC-05). |
| DEC-08 | A DLQ fica em uma tabela separada, `webhook_dead_letter`, com payload, motivo da falha e timestamp | "Eu fazia uma tabela webhook_dead_letter separada, com a payload, motivo da falha e timestamp." | [09:18] Diego | Média | A fala de Diego é uma proposta. A confirmação veio de Bruno ("Faz sentido", [09:18] Bruno) e do resumo "DLQ persistida em tabela separada" ([09:48] Larissa). Alternativa descartada: DESC-06. |
| DEC-09 | Assinatura HMAC-SHA256 sobre o corpo do request, com secret por endpoint e rotação com grace period de 24h | "Decidido: HMAC-SHA256 sobre o corpo do request, secret por endpoint, suporte a rotação com grace period de 24h." | [09:22] Sofia | Alta | A assinatura vai no header `X-Signature` ([09:20] Sofia). Secret global descartada (DESC-07). O endpoint de rotação está em RF-07. |
| DEC-10 | Garantia de entrega at-least-once, com `X-Event-Id` (UUID) para o cliente deduplicar do lado dele | "At-least-once com X-Event-Id pra dedup do lado do cliente. Decisão." | [09:26] Larissa | Alta | O UUID é gerado quando o evento entra na outbox ([09:25] Diego). Exactly-once foi descartado (DESC-09). Marcos ficou de documentar isso com destaque no portal de desenvolvedor ([09:26] Marcos). |
| DEC-11 | Reuso máximo dos padrões existentes: AppError, Pino, middleware de erro, padrão de módulos, schemas Zod e códigos de erro | "Decisão: reuso máximo do que já existe." | [09:30] Larissa | Alta | Também se encaixa em Restrições: "Não vamos botar nada novo" ([09:29] Bruno). |
| DEC-12 | Os códigos de erro do módulo usam o prefixo `WEBHOOK_` (ex.: `WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`) | "Prefixo WEBHOOK_ pra tudo do módulo." | [09:29] Larissa | Alta | Os exemplos de códigos vêm de [09:28] Bruno. |
| DEC-13 | O webhook é um módulo em `src/modules/webhooks`, com controller, service, repository, routes e schemas, no mesmo padrão dos outros domínios | "Vou propor uma pasta src/modules/webhooks com toda a estrutura." | [09:27] Bruno | Média | Diego aprovou ("Faz.", [09:28] Diego), e o item entrou no resumo final ([09:48] Larissa). |
| DEC-14 | O endpoint de replay da DLQ exige role ADMIN e reaproveita o `requireRole` existente | "Decidido, role ADMIN obrigatório no replay e a gente reaproveita o requireRole que já existe." | [09:36] Larissa | Alta | Justificativa: "Mexer em fila de entrega de notificação não é coisa de operador" ([09:36] Sofia). |
| DEC-15 | O CRUD de configuração de webhook aceita qualquer role autenticada | "Por enquanto sim." | [09:37] Sofia | Média | A resposta só faz sentido junto com a pergunta de Marcos ([09:36] Marcos). Confirmado no resumo: "Endpoints CRUD de configuração autenticados normal" ([09:48] Larissa). O endurecimento das permissões aparece em ADI-04. |
| DEC-16 | O `customer_id` não vem do JWT: é passado no body ou no path de um endpoint autenticado normal | "Então é endpoint autenticado normal, e o customer_id é passado no body ou no path. Não vem do JWT." | [09:32] Larissa | Alta | Estado final de **MUD-01**. A fala cita body ou path sem escolher entre os dois, e ninguém registrou essa escolha como pendente. |
| DEC-17 | O filtro de eventos é aplicado na inserção na outbox. Se nenhum webhook do customer quer aquele status, nada é inserido | "Na inserção. Se nenhum webhook do customer quer aquele status, nem insere." | [09:34] Bruno | Alta | Marcos já tinha dito "a gente filtra na hora de inserir na outbox" ([09:33] Marcos), e Diego concordou ([09:34] Diego). Motivo: "Economiza linha na tabela". |
| DEC-18 | A integração com o `OrderService` é feita pela função `publishWebhookEvent(tx, order, fromStatus, toStatus)`, que recebe o tx da transação atual | "Vou propor uma função publishWebhookEvent(tx, order, fromStatus, toStatus) que aceita o tx client da transação atual." | [09:41] Bruno | Média | Proposta de Bruno, aprovada por Diego: "Boa, função pura recebendo o tx" ([09:41] Diego). Alternativa descartada: DESC-12. |
| DEC-19 | O timeout da chamada HTTP do worker é de 10 segundos. Sem resposta nesse prazo, a chamada conta como falha e vai para retry | "10 segundos. Cliente lento que não responde em 10s a gente trata como falha e marca pra retry." | [09:42] Diego | Média | Diego respondeu à pergunta de Sofia, que aprovou ("Bom.", [09:42] Sofia). |
| DEC-20 | Formato do payload: JSON com event_id, event_type (`order.status_changed`), timestamp ISO 8601, order_id, order_number, from_status, to_status, customer_id e campos básicos da order (ex.: total_cents) | "JSON com event_id, event_type tipo \"order.status_changed\", timestamp ISO 8601, order_id, order_number, from_status, to_status, customer_id..." | [09:43] Diego | Média | Bruno aprovou ("Bom, mantém payload enxuto", [09:44] Bruno). A exclusão de items está em DESC-10. |
| DEC-21 | Headers do request: `X-Event-Id`, `X-Signature`, `X-Timestamp`, `X-Webhook-Id` e `Content-Type: application/json` | "Boa, X-Webhook-Id também." | [09:45] Diego | Média | Estado final de **MUD-03**. O `X-Timestamp` serve para o cliente "detectar replay attack se quiser" ([09:44] Diego). |
| DEC-22 | O evento guarda o payload já renderizado (snapshot) no momento da inserção na outbox | "Beleza, snapshot. Decidido." | [09:52] Bruno | Alta | A decisão saiu depois do encerramento formal, só com Larissa, Diego e Bruno (Marcos e Sofia já tinham saído). Alternativa descartada: DESC-13. |
| DEC-23 | Os ids da outbox são UUID, seguindo o padrão do projeto | "UUID, segue o padrão do resto do projeto. Tudo é uuid." | [09:51] Larissa | Alta | A decisão saiu depois do encerramento formal (Marcos e Sofia já tinham saído). Alternativa descartada: DESC-14. |
| DEC-24 | Prazo de três sprints, com a revisão de segurança da Sofia incluída no fim | "Combinado. Três sprints com a revisão da Sofia incluída no fim." | [09:47] Larissa | Alta | O detalhe da estimativa está em TEC-09. Marcos ficou de confirmar o prazo com a Atlas ([09:47] Marcos). Ver também RES-03. |

## 2. Requisitos funcionais explícitos

| ID | Descrição | Evidência | Rastreamento | Nível de segurança | Observação |
|---|---|---|---|---|---|
| RF-01 | Notificar os clientes B2B quando o status dos pedidos deles muda na plataforma | "Os três querem ser notificados em tempo real quando o status dos pedidos deles muda na nossa plataforma." | [09:00] Marcos | Alta | Requisito de origem, pedido por Atlas Comercial, MaxDistribuição e Nova Cargo. |
| RF-02 | O cliente cadastra um webhook por POST, com url e lista de status a receber. A secret é gerada pela plataforma e devolvida na criação | "O cliente precisa cadastrar webhook. Endpoint POST. Campos: url, secret é gerada pela gente e devolvida na criação. Lista de status que ele quer receber." | [09:31] Marcos | Alta | A parte de "Customer_id implícito do JWT" na mesma fala foi alterada (MUD-01 / DEC-16). |
| RF-03 | Endpoints PATCH para editar, DELETE para remover e GET para listar os webhooks de um customer | "PATCH pra editar, DELETE pra remover, GET pra listar os webhooks de um customer." | [09:33] Bruno | Alta | — |
| RF-04 | Filtro de eventos por endpoint: cada webhook tem uma lista dos status que quer ouvir | "Filtro de eventos é uma lista dos status que o webhook quer ouvir." | [09:33] Marcos | Alta | O momento em que o filtro é aplicado está em DEC-17. |
| RF-05 | Histórico de entregas via `GET /webhooks/:id/deliveries`, com os últimos 100 envios: sucesso/falha, payload, response e tempo de resposta | "esses são os últimos 100 webhooks que vocês mandaram pra mim, sucesso/falha, payload, response, tempo de resposta\". GET /webhooks/:id/deliveries." | [09:34] Marcos | Alta | — |
| RF-06 | Replay manual da DLQ via `POST /admin/webhooks/dead-letter/:id/replay`, que recoloca o evento na outbox como pendente | "Manual via endpoint admin. Tipo um POST /admin/webhooks/dead-letter/:id/replay. Recoloca na outbox como pendente." | [09:18] Diego | Alta | Larissa pediu para anotar ([09:19] Larissa). Reconfirmado em [09:35] Diego. A autorização está em DEC-14. |
| RF-07 | Endpoint para o cliente pedir nova secret pela API (rotação). A secret antiga continua válida por 24h em paralelo | "Endpoint pro cliente conseguir pedir nova secret pela API. Quando ele rotaciona, a antiga fica válida por 24 horas em paralelo" | [09:21] Sofia | Alta | A decisão de segurança correspondente está em DEC-09. |
| RF-08 | O endpoint de replay registra em log quem fez o replay, para auditoria | "o endpoint de admin tem que logar quem fez o replay, pra auditoria." | [09:36] Sofia | Alta | — |

## 3. Restrições

| ID | Descrição | Evidência | Rastreamento | Nível de segurança | Observação |
|---|---|---|---|---|---|
| RES-01 | A latência de notificação deve ficar abaixo de 10 segundos, o que os clientes consideram "tempo real" | "qualquer coisa abaixo de 10 segundos já é \"tempo real\"" | [09:02] Marcos | Alta | O polling de 2s atende esse limite ([09:09] Diego). |
| RES-02 | O escopo é só outbound: os webhooks saem da plataforma para os clientes, nunca o contrário | "Só saindo da gente pra eles. Eles querem receber, não mandar." | [09:02] Marcos | Alta | Também se encaixa em Pontos descartados (webhooks inbound fora de escopo). |
| RES-03 | Prazo de negócio: a Atlas ameaça migrar para o concorrente se a entrega atrasar | "se a gente não entregar isso até fim do trimestre, eles podem migrar pro nosso concorrente." | [09:00] Marcos | Alta | Mais adiante Marcos diz "A Atlas quer pra fim de novembro" ([09:45] Marcos) e fica de confirmar o prazo com eles ([09:47] Marcos). |
| RES-04 | Time pequeno: nada de subir infraestrutura nova. Usar o MySQL existente | "a gente é um time pequeno. Subir Redis Cluster pra isso é overengineering. Outbox no MySQL existente resolve." | [09:07] Diego | Alta | Justifica DEC-01 e DESC-02. |
| RES-05 | O worker usa o mesmo banco e a mesma stack da API | "Sim, mesmo banco, mesma stack. Só não pode ser o mesmo processo." | [09:11] Diego | Alta | — |
| RES-06 | Limitação conhecida: não há garantia de ordering global. A ordem só é garantida por order_id e enquanto houver um único worker | "Não é garantia de ordering global, só por order_id e enquanto for single-worker." | [09:13] Larissa | Alta | Marcos confirmou que os clientes nunca pediram ordering global ([09:14] Marcos). |
| RES-07 | TLS obrigatório: a URL do webhook tem que ser https. URLs http são recusadas com erro de validação no schema Zod | "TLS obrigatório. URL do webhook tem que ser https. Se o cliente cadastrar http, recusamos com erro de validação." | [09:23] Sofia | Alta | Também se encaixa em Requisitos funcionais (validação no cadastro). Sofia: "nem é decisão arquitetural, é só uma validação no schema Zod". |
| RES-08 | O payload tem limite de 64KB. Acima disso, o sistema retorna erro e não envia | "64KB de limite, erro caso ultrapasse." | [09:24] Larissa | Alta | Larissa classificou como "requisito não funcional". O valor foi proposto por Diego em [09:24] Diego. Truncar foi descartado (DESC-08). |
| RES-09 | Reservar pelo menos dois dias úteis para a revisão de segurança antes do deploy | "Reservem pelo menos dois dias úteis pra eu revisar o código de segurança antes do deploy." | [09:46] Sofia | Alta | Foco em HMAC e geração de secret. Reforçado em [09:49] Sofia: "não esqueçam de me agendar". |

## 4. Pontos descartados

| ID | Descrição | Evidência | Rastreamento | Nível de segurança | Observação |
|---|---|---|---|---|---|
| DESC-01 | Disparo síncrono do webhook dentro do service de orders | "Síncrono não rola." | [09:04] Bruno | Alta | **Motivo:** a transação já é pesada, um cliente lento travaria a mudança de status de outros pedidos ([09:04] Bruno) e não dá para fazer rollback se o cliente estiver fora ([09:04] Bruno). Diego confirmou: "Síncrono está fora de questão" ([09:06] Diego). |
| DESC-02 | Redis Streams ou Redis Cluster como fila de eventos | "Subir Redis Cluster pra isso é overengineering." | [09:07] Diego | Alta | **Motivo:** exigiria subir mais infraestrutura ([09:07] Larissa), e o time é pequeno ([09:07] Diego). |
| DESC-03 | Usar trigger do banco para tornar o worker reativo, em vez de polling | "MySQL não tem listener nativo tipo o NOTIFY/LISTEN do Postgres." | [09:09] Diego | Alta | **Motivo:** a trigger não notifica processo externo e exigiria improviso. O polling de 2s já atende o requisito de menos de 10s. Proposta original: [09:09] Bruno. |
| DESC-04 | Retry indefinido com backoff | "isso traz o problema de evento ficar pendurado pra sempre se o cliente sumiu." | [09:15] Diego | Alta | **Motivo:** eventos pendurados indefinidamente. |
| DESC-05 | Limite de 3 tentativas de retry, proposto por Bruno | "3 é pouco." | [09:16] Diego | Alta | **Motivo:** cobre só cerca de 30 minutos, e já houve cliente com indisponibilidade de duas horas em manutenção planejada. Proposta original: [09:16] Bruno. A proposta nunca foi adotada, por isso não está em Mudanças de posição. |
| DESC-06 | Representar a DLQ marcando "failed" na própria outbox | "Mais limpa a leitura da outbox principal, e fica como evidence pra debug e reprocessamento." | [09:18] Diego | Média | **Motivo:** leitura mais limpa da outbox e evidência para debug e reprocessamento. A alternativa foi levantada por Larissa em [09:17] Larissa. |
| DESC-07 | Secret global da plataforma, a mesma para todos os endpoints | "Não é uma secret global da nossa plataforma. Senão se vaza uma, vaza tudo." | [09:21] Sofia | Alta | **Motivo:** o vazamento de uma secret comprometeria todos os clientes. |
| DESC-08 | Truncar payloads acima do limite | "Trunca? Erra? Eu sou a favor de erra. Se chegou nesse tamanho, tem algo errado." | [09:23] Sofia | Média | **Motivo:** um payload desse tamanho indica erro. A escolha final por erro foi confirmada em [09:24] Larissa. |
| DESC-09 | Garantia exactly-once | "Garantir exactly-once exigiria coordenação dos dois lados e fica muito mais complexo." | [09:25] Diego | Alta | **Motivo:** complexidade. At-least-once com event_id é o padrão de mercado (Stripe, GitHub). |
| DESC-10 | Incluir os items do pedido no payload | "Não manda items pra não inflar." | [09:43] Diego | Alta | **Motivo:** manter o payload enxuto. O cliente consulta `GET /orders/:id` se quiser detalhes. |
| DESC-11 | Dashboard ou painel visual para o cliente ver os webhooks | "Não, agora não. Só endpoints. Painel é projeto separado do time de frontend." | [09:40] Larissa | Baixa | **Motivo:** é um projeto separado, do time de frontend. No resumo final aparece como "Dashboard visual fora de escopo" ([09:48] Larissa). Nível Baixa porque a categoria é incerta: o "agora não" sugere adiado, mas nenhuma fase futura foi citada, ao contrário do email (ADI-01). |
| DESC-12 | Injetar o repository inteiro do webhook no OrderService | "Não precisa injetar repository inteiro." | [09:41] Diego | Média | **Motivo:** uma função pura que recebe o tx resolve (DEC-18). A opção foi cogitada por Bruno em [09:41] Bruno. |
| DESC-13 | Guardar só o order_id na outbox e renderizar o payload na hora do envio | "Eu prefiro renderizado já, na hora da inserção. Se o pedido mudar depois, o evento ainda reflete o estado de quando o status mudou." | [09:52] Larissa | Média | **Motivo:** o evento deve refletir o estado do pedido no momento da mudança. Renderizar depois causaria "caso esquisito". Alternativa levantada em [09:51] Bruno. |
| DESC-14 | Id auto incremental na outbox | "UUID, segue o padrão do resto do projeto." | [09:51] Larissa | Média | **Motivo:** o projeto usa UUID em tudo. Alternativa levantada em [09:51] Diego. |

## 5. Pontos adiados para fases futuras

| ID | Descrição | Evidência | Rastreamento | Nível de segurança | Observação |
|---|---|---|---|---|---|
| ADI-01 | Notificar o cliente por email quando o webhook dele apresenta falhas (ex.: 3 falhas seguidas) | "Email tá fora de escopo dessa fase. Talvez próxima fase, depois que a gente medir o impacto." | [09:37] Larissa | Alta | **Quando:** próxima fase, segundo o resumo final: "Email como fallback fica pra próxima fase" ([09:48] Larissa). **Por quê:** antes, medir o impacto ([09:37] Larissa). Marcos registrou como "futuro" ([09:38] Marcos). |
| ADI-02 | Escalar para múltiplos workers em paralelo, particionando por order_id ou usando lock pessimista | "Aí dá pra particionar por order_id, ou usar lock pessimista. Mas isso é problema do futuro, não agora." | [09:13] Diego | Alta | **Quando:** futuro indefinido ([09:13] Diego). **Por quê:** por enquanto, um único worker basta ([09:12] Diego). |
| ADI-03 | Arquivar as linhas entregues da outbox depois de cerca de 30 dias | "Linhas entregues a gente arquiva depois de 30 dias ou assim, fora do escopo dessa feature." | [09:08] Diego | Baixa | **Quando:** fora desta feature, sem fase definida ([09:08] Diego). **Por quê:** não foi dito. Nível Baixa porque não está claro se o arquivamento foi decidido ou só mencionado, e o prazo também não foi fixado ("30 dias ou assim"). |
| ADI-04 | Endurecer as permissões do CRUD de configuração de webhook | "Mais pra frente a gente pode endurecer." | [09:37] Sofia | Baixa | **Quando:** "mais pra frente", sem fase definida ([09:37] Sofia). **Por quê:** não foi dito. Nível Baixa porque "pode endurecer" não deixa claro se o endurecimento foi decidido. O estado atual está em DEC-15. |

## 6. Pontos não decididos (questões em aberto)

| ID | Descrição | Evidência | Rastreamento | Nível de segurança | Observação |
|---|---|---|---|---|---|
| ABE-01 | Rate limiting de envio para o cliente (ex.: 50 mudanças de status em um minuto) | "A gente observa e implementa se virar problema. Mas vale registrar como ponto em aberto." | [09:39] Diego | Alta | **Pendente:** decidir se e como limitar o envio. Larissa: "Fica como 'observar e decidir depois'" ([09:39] Larissa), repetido no resumo: "Rate limiting de saída a gente observa" ([09:48] Larissa). Ninguém foi designado. Também se encaixa em Adiados (implementar se virar problema). |

## 7. Detalhes técnicos secundários

| ID | Descrição | Evidência | Rastreamento | Nível de segurança | Observação |
|---|---|---|---|---|---|
| TEC-01 | Hoje os clientes fazem polling em `GET /orders`, o que deixa a integração lenta e cara | "Hoje eles ficam batendo no GET /orders de tempos em tempos" | [09:00] Marcos | Alta | Contexto do problema. |
| TEC-02 | A transação atual de mudança de status atualiza `orders`, insere em `order_status_history` e decrementa `stock_quantity` | "atualiza orders, insere na order_status_history, decrementa stock_quantity dos produtos do pedido" | [09:04] Bruno | Alta | Repetido em [09:40] Bruno, que cita o método `changeStatus`. |
| TEC-03 | A outbox tem índice no campo status (pendente, processando, falhou, entregue) e em `created_at` | "A tabela tem índice no campo de status (pendente, processando, falhou, entregue) e em created_at." | [09:08] Diego | Alta | — |
| TEC-04 | O worker lê só os eventos pendentes, em batch pequeno e pelos mais antigos primeiro, processa e marca como entregue | "Worker lê só os pendentes em batch pequeno, processa, marca como entregue." | [09:08] Diego | Alta | A ordem por mais antigos vem de [09:09] Diego. |
| TEC-05 | Nova entry-point `src/worker.ts` e script `npm run worker`, no mesmo molde de `src/server.ts` | "criar um src/worker.ts e um script \"npm run worker\"" | [09:11] Larissa | Alta | Bruno confirmou `src/worker.ts` como entry separada em [09:28] Bruno. |
| TEC-06 | A tabela de configuração de webhook guarda url, secret, customer_id e estado ativo | "a tabela de configuração de webhook armazena url + secret + customer_id + estado ativo?" | [09:21] Bruno | Média | Pergunta de Bruno, confirmada por Sofia ("Sim.", [09:21] Sofia). |
| TEC-07 | O logger é Pino, e o middleware central de erro já trata AppError, Zod e Prisma sem alterações | "O middleware de erro centralizado já trata AppError, Zod e Prisma. Vai pegar nossos erros sem precisar mudar nada." | [09:29] Bruno | Alta | Classes existentes citadas: AppError, InsufficientStockError, InvalidStatusTransitionError ([09:28] Bruno). |
| TEC-08 | O JWT atual é do usuário operador. Existem usuários que representam o cliente e se autenticam com o JWT do sistema | "A gente tem usuários que representam o cliente." | [09:32] Marcos | Média | Junta a observação de Bruno ([09:32] Bruno) com a resposta de Marcos. Contexto de MUD-01. |
| TEC-09 | Estimativa por bloco: outbox+DLQ 1 sprint, worker+retry 1 sprint, CRUD+deliveries ½ sprint, integração+testes E2E ½ sprint, HMAC/schemas/validações "mais um pouco" | "Modelagem de outbox e DLQ é uma sprint. Worker e retry é uma sprint. CRUD de configuração e deliveries é meio sprint." | [09:46] Larissa | Alta | Resulta em DEC-24. |
| TEC-10 | Próximo passo: Larissa abre o doc de design e marca uma sessão de revisão com Bruno e Diego antes de começar a codar | "Eu vou abrir o doc de design da feature e marcar uma sessão pro Bruno e o Diego revisarem comigo antes da gente começar a codar." | [09:50] Larissa | Alta | Ação combinada, não uma decisão técnica. |
| TEC-11 | A lógica de processamento do worker fica num arquivo dentro do módulo: `webhook.worker.ts` ou `webhook.processor.ts` | "src/modules/webhooks/webhook.worker.ts ou webhook.processor.ts" | [09:28] Bruno | Baixa | Nível Baixa porque Bruno citou duas opções de nome e ninguém escolheu. Não entrou em Questões em aberto porque ninguém apontou o nome como pendente. |

## 8. Mudanças de posição

| ID | Descrição | Evidência | Rastreamento | Nível de segurança | Observação |
|---|---|---|---|---|---|
| MUD-01 | Origem do `customer_id` no cadastro de webhook: de "implícito do JWT" para "passado no body ou no path" | "Customer_id implícito do JWT." → "Não vem do JWT." | [09:32] Larissa | Alta | [09:31] Marcos → [09:32] Larissa. **Motivo:** o JWT atual é do usuário operador, não do cliente ([09:32] Bruno), e o cadastro é feito pela API com usuários que representam o cliente ([09:32] Marcos). Estado final em DEC-16. |
| MUD-02 | Prisma client do worker: de "o mesmo Prisma client" para uma instância separada de `PrismaClient` | "vai precisar conectar no mesmo banco e usar o mesmo Prisma client." → "Separado. PrismaClient é por processo." | [09:30] Bruno | Baixa | [09:11] Bruno → [09:30] Bruno. **Motivo:** `PrismaClient` é por processo, e o worker é outro processo Node. Foi uma resposta à pergunta de Diego em [09:29] Diego. Nível Baixa porque a primeira fala pode se referir ao mesmo client/schema, e não à mesma instância, então não está claro se houve de fato mudança de posição. Estado final em DEC-05. |
| MUD-03 | Lista de headers do request: X-Webhook-Id incluído na proposta original | "Adiciona um X-Webhook-Id também" → "Boa, X-Webhook-Id também." | [09:45] Diego | Alta | [09:44] Diego → [09:44] Sofia (aceito em [09:45] Diego). **Motivo:** permitir que um cliente com vários cadastros saiba qual webhook originou o envio. Estado final em DEC-21. |

---

## Resumo

### Quantidade de itens por categoria

| Categoria | Prefixo | Quantidade |
|---|---|---|
| 1. Decisões fechadas | DEC | 24 |
| 2. Requisitos funcionais explícitos | RF | 8 |
| 3. Restrições | RES | 9 |
| 4. Pontos descartados | DESC | 14 |
| 5. Pontos adiados para fases futuras | ADI | 4 |
| 6. Pontos não decididos | ABE | 1 |
| 7. Detalhes técnicos secundários | TEC | 11 |
| 8. Mudanças de posição | MUD | 3 |
| **Total** | | **74** |

### Itens com nível de segurança Média ou Baixa

**Média (14):**
- DEC-08: DLQ em tabela separada `webhook_dead_letter`
- DEC-13: módulo em `src/modules/webhooks`
- DEC-15: CRUD de configuração aberto a qualquer role autenticada
- DEC-18: função `publishWebhookEvent(tx, ...)`
- DEC-19: timeout HTTP de 10s
- DEC-20: formato do payload
- DEC-21: headers do request
- DESC-06: DLQ como "failed" na própria outbox
- DESC-08: truncar payload acima do limite
- DESC-12: injetar o repository inteiro no OrderService
- DESC-13: renderizar o payload na hora do envio
- DESC-14: id auto incremental na outbox
- TEC-06: campos da tabela de configuração
- TEC-08: JWT do operador e usuários que representam o cliente

**Baixa (5):**
- DESC-11: dashboard visual (não está claro se é descartado ou adiado)
- ADI-03: arquivamento das linhas entregues após cerca de 30 dias (não está claro se foi decidido)
- ADI-04: endurecimento das permissões do CRUD (não está claro se foi decidido)
- TEC-11: nome do arquivo de processamento do worker (nenhuma opção foi escolhida)
- MUD-02: Prisma client compartilhado → instância separada (não está claro se houve mudança de posição)
