---
status: Aceito
date: reunião técnica (quinta-feira)
decision-makers: Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança)
---

# ADR-008: Autorização dos endpoints de webhook e origem do `customer_id`

## Status

Aceito.

## Contexto e Problema

A feature expõe dois grupos de endpoints:
- **CRUD de configuração:** "O cliente precisa cadastrar webhook. Endpoint POST" ([09:31] Marcos), mais "PATCH pra editar, DELETE pra remover, GET pra listar os webhooks de um customer" ([09:33] Bruno).
- **Replay da DLQ:** "POST /admin/webhooks/dead-letter/:id/replay" ([09:18] Diego e [09:35] Diego).

Sobre quem é o usuário, Bruno observou: "o JWT atual é do usuário operador, não do cliente" ([09:32] Bruno). Marcos explicou que o cadastro é feito "Pela nossa API direto, autenticado com JWT do nosso sistema. A gente tem usuários que representam o cliente" ([09:32] Marcos).

No código, conforme `docs/drafts/CODE_DRAFT.md`:
- `authenticate` (`src/middlewares/auth.middleware.ts`) preenche `req.user` com `id`, `email` e `role` (COD-16).
- `requireRole(...roles)`, no mesmo arquivo, devolve 403 para roles fora da lista. Hoje é usado só em `src/modules/users/user.routes.ts`, com `requireRole('ADMIN')` (COD-17).
- As roles são `ADMIN` e `OPERATOR` (`enum UserRole` em `prisma/schema.prisma`, COD-18).
- Não há vínculo entre `User` e `Customer` no schema, nem prefixo `/admin` nas rotas (Seção 5).

**Problema:** quem pode chamar cada grupo de endpoints, e de onde vem o `customer_id`?

## Direcionadores da Decisão

- "Mexer em fila de entrega de notificação não é coisa de operador" ([09:36] Sofia).
- "o endpoint de admin tem que logar quem fez o replay, pra auditoria" ([09:36] Sofia).
- O JWT não é do cliente ([09:32] Bruno).

## Alternativas Consideradas

1. **CRUD aberto a qualquer usuário autenticado, replay restrito a ADMIN e `customer_id` informado na requisição.** Construída em [09:32] Larissa, [09:36] Larissa e [09:37] Sofia.
2. **`customer_id` implícito no JWT.** Proposta em [09:31] Marcos ("Customer_id implícito do JWT") e revista em [09:32] Larissa: "Não vem do JWT" (MUD-01).
3. **Replay acessível a operadores.** Implícita na pergunta "Quem é admin? Tem que ser role ADMIN do JWT?" ([09:35] Larissa). Rejeitada em [09:36] Sofia: "Tem que ser ADMIN sim. Mexer em fila de entrega de notificação não é coisa de operador."
4. **CRUD com permissões mais restritas.** Mencionada como possibilidade futura: "Mais pra frente a gente pode endurecer" ([09:37] Sofia). Ficou adiada (ADI-04, nível Baixa no rascunho).

## Decisão

**Opção escolhida: 1.**

- **Replay:** "Decidido, role ADMIN obrigatório no replay e a gente reaproveita o requireRole que já existe" ([09:36] Larissa). O endpoint registra quem fez o replay ([09:36] Sofia).
- **CRUD de configuração:** Marcos perguntou "O resto do CRUD de configuração de webhook pode ser qualquer role autenticada?" ([09:36] Marcos), e Sofia respondeu "Por enquanto sim" ([09:37] Sofia).
- **`customer_id`:** "Então é endpoint autenticado normal, e o customer_id é passado no body ou no path. Não vem do JWT" ([09:32] Larissa).
- O resumo confirma: "Endpoints CRUD de configuração autenticados normal, endpoint de replay de DLQ exige role ADMIN" ([09:48] Larissa).

## Consequências

**Positivas**
- **Sem mecanismo novo de autorização:** o controle reaproveita "o requireRole que já existe" ([09:36] Larissa).
- **Replay protegido e auditado:** a operação fica restrita a ADMIN e deixa registro de quem a executou ([09:36] Sofia).
- **Compatível com o modelo atual de usuários:** o cadastro funciona com "usuários que representam o cliente", autenticados com o JWT do sistema ([09:32] Marcos).

**Negativas**
- **Permissões amplas no CRUD:** o CRUD fica aberto a qualquer role autenticada "Por enquanto", e o endurecimento ficou para "Mais pra frente", sem fase definida ([09:37] Sofia, ADI-04).
- **Sem vínculo com o cliente:** o `customer_id` vem da requisição ([09:32] Larissa), e o schema atual não tem vínculo entre `User` e `Customer` (`CODE_DRAFT.md`, Seção 5).
- **Body ou path em aberto:** a fala diz "no body ou no path" ([09:32] Larissa), sem escolher entre os dois. A escolha fica para o FDD.
- **Prefixo `/admin` inédito:** a rota de replay usa um prefixo que não existe hoje no projeto, onde todas as rotas ficam sob `/api/v1/<recurso>` em `src/routes/index.ts` (`CODE_DRAFT.md`, Seção 5).

**Trade-off explícito:** a equipe aceita um CRUD aberto a qualquer role autenticada "Por enquanto" ([09:37] Sofia). Em troca, reaproveita os mecanismos atuais de autenticação ([09:32] Larissa e [09:36] Larissa) e só restringe a operação que Sofia considerou sensível ([09:36] Sofia).

## Mais Informações

- Origem no rascunho: DEC-14, DEC-15 e DEC-16. Contexto: RF-02, RF-03, RF-06, RF-08 e TEC-08. Alternativas: MUD-01 e [09:36] Sofia (observação do DEC-14). Consequências: ADI-04.
- Ganchos de código (`docs/drafts/CODE_DRAFT.md`): COD-16 (`authenticate`), COD-17 (`requireRole`) e COD-18 (`enum UserRole` e `model User`). Não encontrados: vínculo usuário–cliente e prefixo `/admin` (Seção 5).
- Relacionado: [ADR-003](ADR-003-retry-backoff-e-dlq.md).
