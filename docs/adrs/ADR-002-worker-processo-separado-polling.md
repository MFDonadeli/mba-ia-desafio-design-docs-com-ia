---
status: Aceito
date: reunião técnica (quinta-feira)
decision-makers: Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança)
---

# ADR-002: Worker em processo separado, com polling de 2s e um único worker

## Status

Aceito.

## Contexto e Problema

Com a outbox decidida no [ADR-001](ADR-001-outbox-no-mysql.md), a pergunta seguinte foi: "como o worker lê isso?" ([09:08] Larissa).

- O requisito de latência é "abaixo de 10 segundos" ([09:02] Marcos).
- Sobre ordem: "Os clientes nunca pediram garantia de ordering global, eles só querem saber se cada pedido deles mudou" ([09:14] Marcos).

No código, segundo `docs/drafts/CODE_DRAFT.md`:
- Existe um único entry-point, `src/server.ts` (`bootstrap()`), que monta a API e trata `SIGINT`/`SIGTERM`.
- A instância do Prisma vem de `src/config/database.ts` (`createPrismaClient()` e a instância exportada `prisma`).
- A `DATABASE_URL` é validada em `src/config/env.ts`.
- Os scripts `dev` e `start` do `package.json` só sobem a API.

**Problema:** onde o worker roda, como ele descobre que há eventos novos e quantas instâncias rodam?

## Direcionadores da Decisão

- "Senão se a API reinicia, perde o worker" ([09:11] Diego).
- "MySQL não tem listener nativo tipo o NOTIFY/LISTEN do Postgres" ([09:09] Diego).
- "mesmo banco, mesma stack" ([09:11] Diego).

## Alternativas Consideradas

1. **Polling em loop, a cada 2 segundos, num processo separado.** Proposta em [09:09] Diego: "Polling em loop. A cada 2 segundos, busca os eventos pendentes mais antigos, processa, marca."
2. **Trigger do banco para tornar o worker reativo.** Pergunta de Bruno: "Não dá pra usar trigger do banco pra ser mais reativo?" ([09:09] Bruno). Descartada em [09:09] Diego: a trigger "não notifica processo externo, ela só executa SQL", e avisar o worker exigiria improvisar algo que "fica esquisito".
3. **Worker dentro do mesmo processo da API.** Rejeitada em [09:11] Diego: "o worker tem que rodar como processo separado, não dentro da mesma instância da API. Senão se a API reinicia, perde o worker."
4. **Worker com o mesmo Prisma client da API.** Bruno disse primeiro: "vai precisar conectar no mesmo banco e usar o mesmo Prisma client" ([09:11] Bruno). Diego perguntou: "O worker abre o mesmo PrismaClient ou um separado?" ([09:29] Diego). Bruno respondeu "Separado" ([09:30] Bruno). O rascunho registra essa mudança de posição como MUD-02, com nível Baixa.
5. **Vários workers em paralelo.** "Aí dá pra particionar por order_id, ou usar lock pessimista. Mas isso é problema do futuro, não agora" ([09:13] Diego). Ficou adiada (ADI-02).

## Decisão

**Opção escolhida: 1**, registrada em "Vamos registrar isso como uma decisão. Worker em polling, 2s" ([09:10] Larissa), com "2 segundos serve, perfeito" ([09:10] Marcos).

- **Processo separado:** "Sim, mesmo banco, mesma stack. Só não pode ser o mesmo processo" ([09:11] Diego).
- **Instância própria de Prisma:** "Separado. PrismaClient é por processo. Mesmo banco, mesma DATABASE_URL, mas instância nova porque é outro processo Node" ([09:30] Bruno).
- **Um único worker:** "Por enquanto, single-worker e ordering implícita por order_id" ([09:12] Diego).
- **Entry-point:** "criar um src/worker.ts e um script 'npm run worker'" ([09:11] Larissa), confirmado em "Eu colocaria src/worker.ts como entry separada" ([09:28] Bruno). Nem o arquivo nem o script existem hoje; ambos estão em "itens novos" no `CODE_DRAFT.md`.
- O resumo confirma: "Worker separado em polling de 2 segundos" ([09:48] Larissa).

## Consequências

**Positivas**
- **Resiliência a restarts:** a API pode reiniciar sem derrubar o worker, e vice-versa. Esse foi o motivo dado em [09:11] Diego.
- **Latência dentro do requisito:** "Polling de 2 segundos atende o requisito de 'abaixo de 10 segundos' tranquilo" ([09:09] Diego).
- **Ordem por pedido:** "Se a gente tem um único worker rodando, ele processa em ordem de created_at do outbox. Aí o cliente recebe em ordem" ([09:12] Diego).

**Negativas**
- **Latência aceita:** "A latência mínima vai ser 2 segundos no pior caso. Aceitamos" ([09:10] Larissa).
- **Novo processo:** é preciso criar um entry-point e um script novos ([09:11] Larissa), e o worker abre uma instância nova de Prisma ([09:30] Bruno).
- **Limite de escala:** "Se a gente escala pra múltiplos workers em paralelo no futuro, perde a garantia" ([09:12] Diego). A limitação foi documentada: "Não é garantia de ordering global, só por order_id e enquanto for single-worker" ([09:13] Larissa). A escala foi adiada (ADI-02).

**Trade-off explícito:** a equipe aceita até 2s de latência ([09:10] Larissa) e um único worker ([09:12] Diego). Em troca, o worker não depende do ciclo de vida da API ([09:11] Diego) e a ordem por pedido fica preservada ([09:12] Diego).

## Mais Informações

- Origem no rascunho: DEC-03, DEC-04, DEC-05 e DEC-06. Contexto: RES-01, RES-05, RES-06 e TEC-05. Alternativas: DESC-03 e MUD-02. Consequências: ADI-02.
- Ganchos de código (`docs/drafts/CODE_DRAFT.md`): COD-22 (`src/server.ts`), COD-23 (`src/config/database.ts`), COD-24 (`src/config/env.ts`) e COD-28 (scripts do `package.json`).
