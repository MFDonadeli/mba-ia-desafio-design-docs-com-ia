---
status: Aceito
date: reunião técnica (quinta-feira)
decision-makers: Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança)
---

# ADR-007: Reuso dos padrões existentes do projeto no módulo `webhooks`

## Status

Aceito.

## Contexto e Problema

Larissa abriu o bloco "estrutura do código e padrões" ([09:27] Larissa). Bruno descreveu o estado atual: "A gente tem um padrão claro na codebase. Cada domínio é um módulo em src/modules com controller, service, repository, routes e schemas" ([09:27] Bruno). Ele também citou o padrão de erros: "Tem classe AppError, classes específicas tipo InsufficientStockError, InvalidStatusTransitionError. Todas usam código tipo INSUFFICIENT_STOCK, INVALID_STATUS_TRANSITION" ([09:28] Bruno).

Os padrões citados existem no código, conforme `docs/drafts/CODE_DRAFT.md`:
- **Módulos:** `src/modules/orders/` (`order.controller.ts`, `order.service.ts`, `order.repository.ts`, `order.routes.ts` e `order.schemas.ts`), com o mesmo formato em `customers`, `products` e `users` (COD-21).
- **Erros:**
  - `AppError` em `src/shared/errors/app-error.ts` (COD-11).
  - `InvalidStatusTransitionError` e `InsufficientStockError` em `src/shared/errors/http-errors.ts` (COD-12).
  - Reexportação em `src/shared/errors/index.ts` (COD-13).
- **Middleware de erro:** `errorMiddleware` em `src/middlewares/error.middleware.ts`, que trata `AppError`, `ZodError` e erros conhecidos do Prisma (COD-14).
- **Logger:** Pino, em `src/shared/logger/index.ts` (COD-15).
- **Validação:** schemas Zod como os de `src/modules/orders/order.schemas.ts`, aplicados por `validate` em `src/middlewares/validate.middleware.ts` (COD-19 e COD-20).
- **IDs:** `@id @default(uuid()) @db.Char(36)` nos modelos de `prisma/schema.prisma` (COD-26).

**Problema:** o módulo de webhooks segue esses padrões ou introduz ferramentas e estruturas próprias?

## Direcionadores da Decisão

- "Webhook vai seguir igual" ([09:27] Bruno).
- O middleware de erro "Vai pegar nossos erros sem precisar mudar nada" ([09:29] Bruno).

## Alternativas Consideradas

1. **Reuso máximo dos padrões existentes.** Proposta em [09:27], [09:28] e [09:29] Bruno.
2. **Introduzir ferramentas novas no módulo**, como outro logger. Rejeitada na reunião: "E o logger, que é Pino, já tá no projeto inteiro. Não vamos botar nada novo" ([09:29] Bruno).
3. **Id auto incremental na outbox.** Pergunta de Diego: "prefere id auto incremental ou UUID?" ([09:51] Diego). Descartada em [09:51] Larissa: "UUID, segue o padrão do resto do projeto. Tudo é uuid."

## Decisão

**Opção escolhida: 1.** "Decisão: reuso máximo do que já existe. AppError, Pino, error middleware, padrão de módulos, padrão de schemas Zod, padrão de códigos de erro. Webhook fica como módulo igual aos outros" ([09:30] Larissa).

- **Módulo:** "Vou propor uma pasta src/modules/webhooks com toda a estrutura" ([09:27] Bruno), aprovada com "Faz" ([09:28] Diego). O módulo ainda não existe e aparece em "itens novos" no `CODE_DRAFT.md`.
- **Códigos de erro:** "Códigos tipo WEBHOOK_NOT_FOUND, WEBHOOK_INVALID_URL, WEBHOOK_SECRET_REQUIRED, etc." ([09:28] Bruno), com a regra "Prefixo WEBHOOK_ pra tudo do módulo" ([09:29] Larissa).
- **Logger e middleware:** Pino e o middleware de erro existentes, sem nada novo ([09:29] Bruno).
- **IDs:** UUID na outbox ([09:51] Larissa).
- O resumo confirma: "Padrões do projeto reaproveitados: AppError, Pino, error middleware, módulo em src/modules/webhooks, prefixo WEBHOOK_ nos códigos de erro" ([09:48] Larissa).

## Consequências

**Positivas**
- **Erros já tratados:** os erros do módulo passam pelo middleware atual "sem precisar mudar nada" ([09:29] Bruno).
- **Consistência:** o módulo segue o mesmo formato dos outros domínios ([09:27] Bruno e [09:30] Larissa).
- **Sem dependências novas:** nenhuma dependência nova de logging ([09:29] Bruno).

**Negativas**
- **Classes de erro a criar:** os códigos `WEBHOOK_*` citados em [09:28] Bruno não existem hoje (`CODE_DRAFT.md`, Seção 2). Além disso, o `NotFoundError` existente usa o código fixo `NOT_FOUND` (`src/shared/errors/http-errors.ts`, COD-13).
- **Worker sem padrão definido:** a parte de processamento do worker ficou com o nome do arquivo em aberto: "webhook.worker.ts ou webhook.processor.ts" ([09:28] Bruno, TEC-11).

**Trade-off explícito:** a equipe abre mão de ferramentas novas para o módulo ("Não vamos botar nada novo", [09:29] Bruno). Em troca, ganha um módulo "igual aos outros" ([09:30] Larissa), que o middleware de erro já atende sem mudanças ([09:29] Bruno).

## Mais Informações

- Origem no rascunho: DEC-11, DEC-12, DEC-13 e DEC-23. Contexto: RES-04 e TEC-07. Alternativas: [09:29] Bruno (observação do DEC-11) e DESC-14.
- Ganchos de código (`docs/drafts/CODE_DRAFT.md`): COD-11 a COD-15, COD-19 a COD-21 e COD-26.
