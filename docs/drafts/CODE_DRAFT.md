# Rascunho de Código — Ganchos e Padrões para Webhooks de Pedidos

> **Entrada:** `docs/drafts/DECISIONS_DRAFT.md` (os IDs DEC, RF, RES, DESC, ADI, ABE, TEC e MUD vêm dele).
> **Escopo de leitura:** `src/`, `prisma/` e `package.json`.
> **Status:** rascunho de **fatos do código**. Este documento não contém proposta de design: como a feature vai usar cada gancho é assunto do FDD.

**Regras deste rascunho:**
- Um caminho só entra se o arquivo foi aberto e o símbolo foi encontrado nele. Não há números de linha.
- A descrição cobre o que o código faz **hoje**, sem propor como a feature vai usá-lo.
- Leitura restrita a `src/`, `prisma/` e `package.json`.
- A única saída é este arquivo. Nenhum outro arquivo foi alterado.
- O que foi mencionado no rascunho de decisões e não foi achado aparece como "não encontrado" (Seção 5), sem caminho inventado.

**Como foi verificado:** cada arquivo citado foi aberto. Uma busca textual em `src/`, `prisma/schema.prisma` e `package.json` por `webhook`, `outbox`, `dead_letter`, `hmac`, `crypto`, `signature`, `publishWebhookEvent`, `worker`, `deliveries`, `replay`, `fetch(`, `axios`, `undici`, `secret` e `setInterval` não encontrou nada relacionado à feature. Os únicos resultados para `secret` são `JWT_SECRET`, em `src/config/env.ts`, `src/middlewares/auth.middleware.ts` e `src/modules/auth/auth.service.ts`.

---

## Seção 1: Ganchos existentes

O que a feature vai tocar ou reutilizar.

| ID | Gancho | Caminho | Símbolo | O que faz hoje | Item(ns) do rascunho |
|---|---|---|---|---|---|
| COD-01 | Mudança de status do pedido (service) | `src/modules/orders/order.service.ts` | `OrderService.changeStatus` | Abre `this.prisma.$transaction(async (tx) => …)`, carrega o pedido com os items e valida a transição (`ConflictError` se `from === to`, `InvalidStatusTransitionError` se `canTransition` falhar). Debita ou repõe o estoque conforme a transição, atualiza `order.status`, cria o registro em `orderStatusHistory` e devolve o pedido recarregado com items, histórico e customer. | DEC-02, TEC-02, RF-01 |
| COD-02 | Classe do service de pedidos | `src/modules/orders/order.service.ts` | `OrderService` (construtor) | Recebe `OrderRepository` e `PrismaClient` no construtor. É instanciada em `src/app.ts` (`buildControllers`) como `new OrderService(orderRepository, prisma)`. | DEC-18, DESC-12 |
| COD-03 | Tipo do client de transação | `src/modules/orders/order.service.ts` | `type TxClient = Prisma.TransactionClient` | Alias local usado como parâmetro `tx` nos métodos privados `debitStock`, `replenishStock` e `reserveOrderNumber`, todos chamados dentro de `$transaction`. | DEC-18 |
| COD-04 | Mudança de status do pedido (HTTP) | `src/modules/orders/order.controller.ts` e `src/modules/orders/order.routes.ts` | `OrderController.changeStatus` e `buildOrderRouter` (`PATCH /:id/status`) | A rota valida `params` com `orderIdParamSchema` e `body` com `updateOrderStatusSchema` (`toStatus`, `reason?`). O controller exige `req.user`, chama `orders.changeStatus(id, body, req.user.id)` e responde 200 com o pedido atualizado. | DEC-02, RF-01 |
| COD-05 | Tabela `orders` | `prisma/schema.prisma` | `model Order` (`@@map("orders")`) | Pedido com `id` (uuid, `Char(36)`), `orderNumber` (único), `customerId`, `status` (`OrderStatus`), `subtotalCents`, `discountCents`, `totalCents`, `notes`, `createdById` e timestamps. Índices em `customerId`, `status`, `createdAt` e `createdById`. Os campos estão em camelCase, também no SQL da migração. | TEC-02, DEC-20 |
| COD-06 | Tabela `order_status_history` | `prisma/schema.prisma` | `model OrderStatusHistory` (`@@map("order_status_history")`) | Histórico com `orderId`, `fromStatus` (nullable), `toStatus`, `changedAt`, `changedById` e `reason`. Recebe um registro a cada criação de pedido (`fromStatus: null`) e a cada `changeStatus`. | TEC-02, DEC-02 |
| COD-07 | Estoque do produto | `prisma/schema.prisma` e `src/modules/orders/order.service.ts` | `model Product.stockQuantity` e `OrderService.debitStock` / `replenishStock` | `debitStock` checa a disponibilidade, lança `InsufficientStockError` se faltar estoque e faz `stockQuantity: { decrement }`. `replenishStock` faz `increment`. A coluna chama `stockQuantity`, e não `stock_quantity` (ver Seção 5). | TEC-02 |
| COD-08 | Enum de status do pedido | `prisma/schema.prisma` | `enum OrderStatus` | Valores: `PENDING`, `PAID`, `PROCESSING`, `SHIPPED`, `DELIVERED` e `CANCELLED`. É usado em `order.schemas.ts` via `z.nativeEnum(OrderStatus)`. | RF-04, DEC-17, DEC-20 |
| COD-09 | Tabela de clientes | `prisma/schema.prisma` | `model Customer` (`@@map("customers")`) | Cliente com `id` (uuid), `name`, `email` (único), `phone`, `document` e `address` (Json). Relação 1:N com `Order` via `Order.customerId`. | DEC-16, TEC-06, RF-03 |
| COD-10 | Consulta de pedidos | `src/modules/orders/order.routes.ts`, `order.controller.ts`, `order.service.ts` e `order.repository.ts` | `GET /` → `OrderController.list` → `OrderService.list` → `OrderRepository.list`; `GET /:id` → `OrderController.getById` → `OrderService.getById` → `OrderRepository.findByIdWithRelations` | A listagem é paginada e filtra por `status`, `customerId`, `from` e `to`. O detalhe traz items (com product `id`/`sku`/`name`), histórico e customer (`id`/`name`/`email`), ou `NotFoundError('Order')`. | TEC-01, DESC-10 |
| COD-11 | Classe base de erro | `src/shared/errors/app-error.ts` | `AppError` | Estende `Error` com `statusCode`, `errorCode` e `details` opcionais. | DEC-11, TEC-07 |
| COD-12 | Erros de domínio com código próprio | `src/shared/errors/http-errors.ts` | `InvalidStatusTransitionError` e `InsufficientStockError` | `InvalidStatusTransitionError` estende `ConflictError` (409, código `INVALID_STATUS_TRANSITION`, details `{ from, to }`). `InsufficientStockError` estende `UnprocessableEntityError` (422, código `INSUFFICIENT_STOCK`, details `{ unavailable }`). | TEC-07, DEC-12 |
| COD-13 | Erros HTTP genéricos | `src/shared/errors/http-errors.ts` e `src/shared/errors/index.ts` | `BadRequestError`, `ValidationError`, `UnauthorizedError`, `ForbiddenError`, `NotFoundError`, `ConflictError` e `UnprocessableEntityError` | Subclasses de `AppError` com status e código fixos ou parametrizáveis. `NotFoundError(resource)` gera a mensagem "`<resource>` not found" com código fixo `NOT_FOUND`. `BadRequestError`, `ConflictError` e `UnprocessableEntityError` aceitam código customizado. Todas são reexportadas por `index.ts`. | DEC-11, DEC-12 |
| COD-14 | Middleware central de erro | `src/middlewares/error.middleware.ts` | `errorMiddleware` | Converte `AppError` em `{ error: { code, message, details? } }` com o status do erro. `ZodError` vira 400 `VALIDATION_ERROR`, Prisma `P2002` vira 409 `CONFLICT` e `P2025` vira 404 `NOT_FOUND`. Qualquer outro erro é logado e vira 500 `INTERNAL_SERVER_ERROR`. | DEC-11, TEC-07 |
| COD-15 | Logger | `src/shared/logger/index.ts` | `createLogger` e `logger` | Instância Pino com o nível vindo de `env.LOG_LEVEL`, campos `redact` (authorization, cookie, `*.password`, `*.passwordHash`, `*.token`, `*.accessToken`), base `{ service: 'order-management-api', env }` e timestamp ISO. Usa `pino-pretty` em development. | DEC-11, TEC-07, RF-08 |
| COD-16 | Autenticação JWT | `src/middlewares/auth.middleware.ts` | `authenticate` e `type AuthUser` | Lê `Authorization: Bearer`, verifica o token com `env.JWT_SECRET` e preenche `req.user = { id: sub, email, role }`. O payload não traz nenhum identificador de customer. | DEC-15, DEC-16, TEC-08, MUD-01 |
| COD-17 | Autorização por role | `src/middlewares/auth.middleware.ts` | `requireRole(...roles)` | Retorna 401 (`UnauthorizedError`) se não houver `req.user` e 403 (`ForbiddenError('Insufficient permissions')`) se a role não estiver na lista. O único uso hoje é `requireRole('ADMIN')` em `GET /users/:id` (`src/modules/users/user.routes.ts`). | DEC-14 |
| COD-18 | Roles de usuário | `prisma/schema.prisma` | `enum UserRole` e `model User` | Roles `ADMIN` e `OPERATOR` (padrão `OPERATOR`). `User` não tem relação com `Customer`. | DEC-14, TEC-08 |
| COD-19 | Validação de request | `src/middlewares/validate.middleware.ts` | `validate({ body?, query?, params? })` | Faz o parse de `body`, `query` e `params` com os schemas Zod informados. Uma falha vira `ValidationError('Validation failed', details[])`. | DEC-11, RES-07 |
| COD-20 | Padrão de schemas Zod | `src/modules/orders/order.schemas.ts` | `orderIdParamSchema`, `createOrderSchema`, `updateOrderStatusSchema`, `listOrdersQuerySchema` e tipos `z.infer` | Um schema por entrada (params, body, query), com os tipos exportados via `z.infer`. Ids validados com `z.string().uuid()` e paginação com `page` e `pageSize` (máx. 100). | DEC-11, RES-07 |
| COD-21 | Padrão de módulo | `src/modules/orders/` (`order.controller.ts`, `order.service.ts`, `order.repository.ts`, `order.routes.ts`, `order.schemas.ts`, `order.status.ts`) | `OrderController`, `OrderService`, `OrderRepository` e `buildOrderRouter` | Cada domínio em `src/modules/<domínio>/`: a pasta tem nome no plural e os arquivos são `<entidade>.<camada>.ts` no singular. O mesmo formato aparece em `customers`, `products` e `users`. `auth` não tem repository. | DEC-13, DEC-11 |
| COD-22 | Entry-point da API | `src/server.ts` | `bootstrap()` | Monta o app com `buildApp({ prisma })`, inicia o `listen` em `env.PORT`, loga `server_started` e trata `SIGINT`/`SIGTERM` com `server.close` e `prisma.$disconnect()`. | TEC-05, DEC-04 |
| COD-23 | Instância do Prisma | `src/config/database.ts` | `createPrismaClient()` e `prisma` | A fábrica cria um `new PrismaClient` com log `['warn','error']` em development e `['error']` nos outros ambientes. Exporta uma instância única, `prisma`, que é a usada por `server.ts`. | DEC-05, MUD-02 |
| COD-24 | Configuração de ambiente | `src/config/env.ts` | `envSchema`, `loadEnv()` e `env` | Valida com Zod `NODE_ENV`, `PORT`, `LOG_LEVEL`, `DATABASE_URL`, `JWT_SECRET` e `JWT_EXPIRES_IN`. Se a validação falhar, encerra o processo. | DEC-05 |
| COD-25 | Datasource MySQL | `prisma/schema.prisma` | `datasource db` | `provider = "mysql"`, `url = env("DATABASE_URL")` e `shadowDatabaseUrl = env("SHADOW_DATABASE_URL")`. | DEC-01, RES-04, RES-05 |
| COD-26 | Convenção de ID | `prisma/schema.prisma` | `@id @default(uuid()) @db.Char(36)` | Todos os modelos usam esse padrão de ID, exceto `OrderNumberSequence`, que usa `Int @id @default(1)`. | DEC-23 |
| COD-27 | Geração de UUID em código | `src/middlewares/request-logger.middleware.ts` | `v4 as uuidv4` (pacote `uuid`) | Gera o `requestId` quando o header `x-request-id` não vem no request, e o devolve em `X-Request-Id`. | DEC-10 |
| COD-28 | Scripts npm | `package.json` | `scripts` | `dev` (`tsx watch --env-file=.env src/server.ts`), `build`, `start` (`node --env-file=.env dist/server.js`), `db:migrate`, `db:reset`, `db:seed`, `test` (`vitest run`), `test:watch`, `lint` e `format`. | TEC-05 |

## Seção 2: Itens novos

Itens que ainda não existem no código.

"Confirmado que não existe?" = **Sim** quando a busca textual em `src/`, `prisma/` e `package.json` (descrita no topo) não encontrou nada. A coluna "Onde se encaixa" descreve só a convenção atual do projeto, sem desenho da solução.

| Item | Item(ns) do rascunho | Confirmado que não existe? | Onde se encaixa pela convenção do projeto |
|---|---|---|---|
| Módulo `webhooks` (controller, service, repository, routes, schemas) | DEC-13, DEC-11 | Sim: não há `src/modules/webhooks/` | `src/modules/webhooks/webhook.<camada>.ts`, mesmo formato de `src/modules/orders/` (COD-21) |
| Registro do router de webhooks | DEC-13 | Sim: `src/routes/index.ts` monta só `auth`, `users`, `customers`, `products` e `orders` | Os routers são montados em `buildApiRouter` (`src/routes/index.ts`) sob `/api/v1`, e os controllers são instanciados em `buildControllers` (`src/app.ts`) |
| Entry-point `src/worker.ts` | TEC-05, DEC-04 | Sim: só existe `src/server.ts` | Raiz de `src/`, ao lado de `src/server.ts` (COD-22) |
| Script `npm run worker` | TEC-05 | Sim: não há script `worker` em `package.json` | Bloco `scripts` do `package.json`, ao lado de `dev` e `start` (COD-28) |
| Arquivo de processamento do worker (`webhook.worker.ts` ou `webhook.processor.ts`) | TEC-11 | Sim | `src/modules/webhooks/`, com o nome em aberto no rascunho (TEC-11, Baixa) |
| Tabela `webhook_outbox` (status, `created_at`, payload snapshot, id UUID) | DEC-01, DEC-02, DEC-22, DEC-23, TEC-03, TEC-04 | Sim: não há modelo nem tabela com esse nome no schema ou na migração | Novo `model` em `prisma/schema.prisma` com `@@map("webhook_outbox")`, id `@default(uuid()) @db.Char(36)` (COD-26) e `@@index` declarado no modelo, como em `Order` |
| Tabela `webhook_dead_letter` (payload, motivo, timestamp) | DEC-08 | Sim | Idem: `model` com `@@map("webhook_dead_letter")` |
| Tabela de configuração de webhook (url, secret, customer_id, ativo, lista de status) | TEC-06, RF-02, RF-04 | Sim: o rascunho não dá nome a essa tabela | Novo `model` em `prisma/schema.prisma`. A relação com `Customer` seguiria o formato de `Order.customerId` (COD-09) |
| Registro do histórico de entregas | RF-05 | Sim: o rascunho também não dá nome a essa tabela | Novo `model` em `prisma/schema.prisma` |
| Função `publishWebhookEvent(tx, order, fromStatus, toStatus)` | DEC-18 | Sim: o símbolo não aparece em `src/` | `src/modules/webhooks/`. O tipo de `tx` existente é `Prisma.TransactionClient` (COD-03) |
| Endpoints CRUD de webhook (POST, PATCH, DELETE, GET) | RF-02, RF-03, DEC-15, DEC-16 | Sim | `webhook.routes.ts`, com `router.use(authenticate)` e `validate(...)` por rota, como em `order.routes.ts` |
| Endpoint de rotação de secret | RF-07, DEC-09 | Sim | `webhook.routes.ts` |
| Endpoint `GET /webhooks/:id/deliveries` | RF-05 | Sim | `webhook.routes.ts` |
| Endpoint `POST /admin/webhooks/dead-letter/:id/replay` | RF-06, DEC-14, RF-08 | Sim: não existe nenhuma rota com prefixo `/admin` no projeto | Hoje toda rota fica sob `/api/v1/<recurso>` (`src/routes/index.ts`). Não há precedente de prefixo `/admin`. Role checada com `requireRole('ADMIN')`, como em `user.routes.ts` (COD-17) |
| Códigos de erro `WEBHOOK_*` (`WEBHOOK_NOT_FOUND`, `WEBHOOK_INVALID_URL`, `WEBHOOK_SECRET_REQUIRED`) | DEC-12 | Sim: nenhum código com esse prefixo | Classes em `src/shared/errors/http-errors.ts`, reexportadas em `index.ts`, como `InvalidStatusTransitionError` (COD-12) |
| Assinatura HMAC-SHA256 e geração de secret | DEC-09, RF-02 | Sim: nenhum uso de `crypto`/`createHmac` em `src/` | Não há precedente no código (ver Seção 5) |
| Headers `X-Event-Id`, `X-Signature`, `X-Timestamp` e `X-Webhook-Id` | DEC-21, DEC-10 | Sim | Não há precedente de request HTTP de saída. O único header customizado hoje é `X-Request-Id`, na resposta (COD-27) |
| Payload `order.status_changed` | DEC-20 | Sim | Não há precedente |
| Loop de polling de 2s | DEC-03 | Sim: nenhum `setInterval` ou loop em `src/` | Entry-point do worker (item acima) |
| Retry com backoff (1m/5m/30m/2h/12h) e envio para a DLQ | DEC-07 | Sim | Não há precedente |
| Cliente HTTP de saída com timeout de 10s | DEC-19 | Sim: nenhuma dependência de cliente HTTP em `package.json` e nenhum `fetch(` em `src/` | Não há precedente (ver Seção 5) |
| Validação de URL https | RES-07 | Sim | Schema Zod em `webhook.schemas.ts`, seguindo `order.schemas.ts` (COD-20) |
| Limite de payload de 64KB | RES-08 | Sim: o único limite existente é o de entrada, `express.json({ limit: '1mb' })` em `src/app.ts` | Não há precedente para payload de saída |
| Filtro de eventos por lista de status | RF-04, DEC-17 | Sim | Os valores possíveis vêm de `enum OrderStatus` (COD-08) |
| Log de auditoria do replay | RF-08 | Sim: não há log de auditoria dedicado | O logger existente é o Pino (COD-15) |

## Seção 3: Módulo de referência (orders)

**Estrutura de arquivos (`src/modules/orders/`):**
- `order.routes.ts`: `buildOrderRouter(controller)`.
- `order.controller.ts`: `OrderController`, com handlers como arrow functions `RequestHandler`.
- `order.service.ts`: `OrderService`, com as regras de negócio e as transações.
- `order.repository.ts`: `OrderRepository`, só com o acesso de leitura e exclusão via Prisma.
- `order.schemas.ts`: schemas Zod e tipos `z.infer`.
- `order.status.ts`: máquina de transição (`canTransition`, `allowedTransitions`, `isTerminal`, `shouldDebitStock` e `shouldReplenishStock`).

**Caminho de uma requisição:**
1. `src/routes/index.ts` (`buildApiRouter`) monta `buildOrderRouter` em `/orders`, e `src/app.ts` monta tudo sob `/api/v1`.
2. Em `order.routes.ts`, `router.use(authenticate)` vale para todas as rotas. Orders não usa `requireRole`.
3. Cada rota chama `validate({ params, body, query })` com os schemas de `order.schemas.ts`.
4. O controller exige `req.user` quando precisa do id do usuário (`create`, `changeStatus`), chama o service e responde com `res.status(...).json(...)`. Erros seguem por `next(err)`.
5. O service decide entre o repository e o Prisma direto:
   - `list`, `getById` e `delete` usam o `OrderRepository`.
   - `create` e `changeStatus` usam `this.prisma.$transaction(async (tx) => …)` e fazem as operações direto em `tx.*`, sem passar pelo repository.
6. Os erros lançados (`AppError` e subclasses) chegam ao `errorMiddleware`, registrado por último em `src/app.ts`, depois do handler de rota inexistente que lança `NotFoundError`.

**Transações:**
- **Transação interativa:** `this.prisma.$transaction(async (tx) => { … })` em `OrderService.create` e `OrderService.changeStatus`. Os helpers privados recebem `tx: TxClient` (`Prisma.TransactionClient`). Qualquer exceção lançada dentro do callback desfaz tudo, como a `InsufficientStockError` de `debitStock`.
- **Transação em lote (array):** `this.prisma.$transaction([findMany, count])` em `OrderRepository.list`, usada só para paginação. O mesmo formato aparece em `CustomerRepository.list` e `ProductRepository.list`.

**Formato de resposta de sucesso:** o corpo é o próprio objeto, sem envelope. Listagens usam `{ data, pagination }`.
- Exemplo real (`OrderController.changeStatus`):
  ```ts
  const updated = await this.orders.changeStatus(req.params.id!, req.body, req.user.id);
  res.status(200).json(updated);
  ```
  `updated` é um `OrderWithRelations`: `Order` + `items[]` (com `product { id, sku, name }`) + `history[]` + `customer { id, name, email }`.
- Exemplo real de listagem (`src/shared/http/response.ts`):
  ```ts
  export function paginated<T>(data: T[], page: number, pageSize: number, total: number): PaginatedResponse<T> {
    return { data, pagination: buildPagination(page, pageSize, total) };
  }
  ```
  O resultado tem o formato `{ data: T[], pagination: { page, pageSize, total, totalPages } }`.
- `DELETE` responde `res.status(204).send()`, sem corpo.

**Formato de resposta de erro HTTP:** `{ error: { code, message, details? } }`.
- Exemplo real (`src/middlewares/error.middleware.ts`):
  ```ts
  res.status(err.statusCode).json({
    error: {
      code: err.errorCode,
      message: err.message,
      ...(err.details !== undefined ? { details: err.details } : {}),
    },
  });
  ```
- Aplicado a um erro real de orders, `InvalidStatusTransitionError(from, to)` (`src/shared/errors/http-errors.ts`) produz HTTP 409 com `code: 'INVALID_STATUS_TRANSITION'`, `message: "Invalid status transition from ${from} to ${to}"` e `details: { from, to }`.
- Falha de validação (via `validate` → `ValidationError`): HTTP 400 com `code: 'VALIDATION_ERROR'`, `message: 'Validation failed'` e `details: [{ path, message }]`.

**Endpoints de orders** (prefixo `/api/v1/orders`):

| Método | Rota | Auth / Role | Status de sucesso |
|---|---|---|---|
| GET | `/` | `authenticate`, qualquer role | 200 |
| GET | `/:id` | `authenticate`, qualquer role | 200 |
| POST | `/` | `authenticate`, qualquer role | 201 |
| PATCH | `/:id/status` | `authenticate`, qualquer role | 200 |
| DELETE | `/:id` | `authenticate`, qualquer role | 204 |

## Seção 4: Transversais

| Aspecto | Caminho | Como funciona hoje |
|---|---|---|
| Entry-point | `src/server.ts` e `src/app.ts` | `server.ts` chama `buildApp({ prisma })` e faz o `listen` em `env.PORT`, com shutdown em `SIGINT`/`SIGTERM`. `buildApp` registra `express.json({ limit: '1mb' })`, `requestLogger`, `GET /health`, as rotas em `/api/v1` (`buildApiRouter`), o handler de 404 e o `errorMiddleware`. A injeção de dependências é manual em `buildControllers(prisma)`. |
| Instância do Prisma | `src/config/database.ts` | `createPrismaClient()` cria um `PrismaClient` com log conforme `NODE_ENV`. `export const prisma` é a instância única do processo, importada por `server.ts` e passada adiante por parâmetro. `prisma/seed.ts` cria a própria instância com `new PrismaClient()`. |
| Logger | `src/shared/logger/index.ts` e `src/middlewares/request-logger.middleware.ts` | Instância Pino única (`logger`) com redact e base `service`/`env`. O `requestLogger` gera ou propaga o `X-Request-Id` e, ao terminar a resposta, loga `http_request` com `requestId`, `method`, `path`, `statusCode`, `durationMs` e `userId`. As mensagens são em snake_case (`server_started`, `shutdown_initiated`). |
| Config / env | `src/config/env.ts` | Usa o schema Zod `envSchema` e `loadEnv()`, que encerra o processo se a config for inválida. Variáveis: `NODE_ENV`, `PORT`, `LOG_LEVEL`, `DATABASE_URL`, `JWT_SECRET` e `JWT_EXPIRES_IN`. O arquivo `.env` é carregado pela flag `--env-file=.env` nos scripts. `SHADOW_DATABASE_URL` só aparece em `prisma/schema.prisma`. |
| Scripts do npm | `package.json` | `dev`, `build`, `start`, `db:migrate`, `db:reset`, `db:seed`, `test`, `test:watch`, `lint` e `format`. Não há script para outro processo além do servidor. O projeto é ESM (`"type": "module"`, imports com sufixo `.js`) e exige Node >= 20. |
| Convenções do schema | `prisma/schema.prisma` e `prisma/migrations/20260519182739_init/migration.sql` | IDs `String @id @default(uuid()) @db.Char(36)`. Modelos em PascalCase no singular, com `@@map` para tabelas em snake_case no plural (`orders`, `order_items`, `order_status_history`), sendo `order_status_history` e `order_number_sequence` no singular. As colunas ficam em camelCase no banco (`orderNumber`, `stockQuantity`, `totalCents`). `createdAt` usa `@default(now())`, `updatedAt` usa `@updatedAt`, os índices são declarados com `@@index`, os valores monetários são `Int` em centavos e os enums são nativos (`UserRole`, `OrderStatus`). Há uma única migração (`init`). |
| Estrutura de testes | `package.json` | O runner é `vitest` (`test` e `test:watch`), com `supertest` e `@types/supertest` nas devDependencies. Não há arquivos `*.test.*`, `*.spec.*` ou `__tests__` em `src/` nem em `prisma/`. Pastas fora do escopo de leitura não foram verificadas (ver Seção 5). |

## Seção 5: Não encontrados

| Menção | Item do rascunho | Onde procurou |
|---|---|---|
| Coluna `stock_quantity` | TEC-02 | `prisma/schema.prisma` e `prisma/migrations/20260519182739_init/migration.sql`. O nome literal não existe: a coluna é `stockQuantity` (COD-07). |
| Vínculo entre usuário e cliente ("usuários que representam o cliente") | TEC-08 | `prisma/schema.prisma`, onde `User` não tem relação nem campo com `Customer`, e `src/middlewares/auth.middleware.ts`, onde o payload do JWT tem só `sub`, `email` e `role`. |
| Testes ponta a ponta | TEC-09 | `src/` e `prisma/`, sem nenhum arquivo de teste. `package.json` só tem `vitest` e `supertest` como dependências. Outras pastas estão fora do escopo de leitura. |
| Biblioteca ou uso de HMAC / `crypto` | DEC-09 | `src/` (sem `crypto` nem `createHmac`) e `package.json` (sem dependência de criptografia além de `bcrypt` e `jsonwebtoken`). |
| Cliente HTTP de saída (para a chamada com timeout de 10s) | DEC-19 | `src/` (sem `fetch(`, `axios` ou `undici`) e `package.json` (sem dependência de cliente HTTP). |
| Rota ou prefixo `/admin` | RF-06, DEC-14 | `src/routes/index.ts`, `src/app.ts` e todos os `*.routes.ts` em `src/modules/`. |

---

## Fechamento

**Contagem por seção:**

| Seção | Quantidade |
|---|---|
| 1. Ganchos existentes | 28 (COD-01 a COD-28) |
| 2. Itens novos | 25 |
| 3. Módulo de referência | 1 módulo (orders) e 5 endpoints |
| 4. Transversais | 7 aspectos |
| 5. Não encontrados | 6 |

**Não encontrados:**
1. Coluna `stock_quantity` (TEC-02): no código ela se chama `stockQuantity`.
2. Vínculo entre usuário e cliente (TEC-08).
3. Testes ponta a ponta (TEC-09).
4. Biblioteca ou uso de HMAC/`crypto` (DEC-09).
5. Cliente HTTP de saída (DEC-19).
6. Rota ou prefixo `/admin` (RF-06, DEC-14).
