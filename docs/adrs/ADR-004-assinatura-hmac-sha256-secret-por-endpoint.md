---
status: Aceito
date: reunião técnica (quinta-feira)
decision-makers: Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança)
---

# ADR-004: Assinatura HMAC-SHA256 com secret por endpoint e rotação com grace period de 24h

## Status

Aceito.

## Contexto e Problema

Sofia abriu o tema: "a gente tá expondo eventos com dados de pedidos pra um endpoint fora da nossa infra. O cliente tem que conseguir validar que a requisição veio realmente da gente, e que ninguém adulterou o payload no meio" ([09:19] Sofia).

Requisitos e restrições ligados ao tema:
- **Secret gerada pela plataforma:** "secret é gerada pela gente e devolvida na criação" ([09:31] Marcos).
- **Precedente de vazamento:** "A gente já teve cliente que vazou secret em log de aplicação dele uma vez" ([09:22] Diego).
- **Transporte:** "TLS obrigatório. URL do webhook tem que ser https" ([09:23] Sofia).
- **Revisão antes do deploy:** "Reservem pelo menos dois dias úteis pra eu revisar o código de segurança antes do deploy. HMAC e geração de secret eu quero olhar com calma" ([09:46] Sofia).

**Problema:** como autenticar a origem e garantir a integridade de cada envio, limitando o impacto de um vazamento de secret?

## Direcionadores da Decisão

- "HMAC-SHA256 é o padrão de mercado, todo cliente sério tem biblioteca pra isso" ([09:20] Sofia).
- "Senão se vaza uma, vaza tudo" ([09:21] Sofia).
- O cliente precisa de tempo "pra ele ter tempo de migrar os sistemas dele" ao trocar a secret ([09:21] Sofia).

## Alternativas Consideradas

1. **HMAC-SHA256 com secret única por endpoint e rotação com grace period.** Proposta em [09:20] e [09:21] Sofia.
2. **Secret global da plataforma.** Descartada em [09:21] Sofia: "Não é uma secret global da nossa plataforma. Senão se vaza uma, vaza tudo."

## Decisão

**Opção escolhida: 1.** "Decidido: HMAC-SHA256 sobre o corpo do request, secret por endpoint, suporte a rotação com grace period de 24h" ([09:22] Sofia).

- **Assinatura:** "A gente assina o payload com uma secret compartilhada entre nós e o cliente, manda a assinatura num header tipo X-Signature. Cliente verifica do lado dele" ([09:20] Sofia). O algoritmo é "SHA-256" ([09:20] Sofia).
- **Secret por endpoint:** "cada endpoint de webhook do cliente tem que ter uma secret única" ([09:21] Sofia). A configuração guarda "url + secret + customer_id + estado ativo" ([09:21] Bruno), confirmado com "Sim" ([09:21] Sofia).
- **Rotação:** "Endpoint pro cliente conseguir pedir nova secret pela API. Quando ele rotaciona, a antiga fica válida por 24 horas em paralelo [...] Depois disso, a antiga morre" ([09:21] Sofia).
- O resumo confirma: "HMAC-SHA256 sobre payload, secret por endpoint, rotação com grace period de 24h" ([09:48] Larissa).

## Consequências

**Positivas**
- **Verificação acessível:** o cliente valida com bibliotecas comuns, porque "todo cliente sério tem biblioteca pra isso" ([09:20] Sofia).
- **Vazamento isolado:** um vazamento fica restrito a um endpoint, evitando o "vaza tudo" ([09:21] Sofia).
- **Troca sem interrupção:** a rotação com 24h em paralelo dá ao cliente "tempo de migrar os sistemas dele" ([09:21] Sofia). Esse é o cenário de vazamento que já aconteceu ([09:22] Diego).

**Negativas**
- **Mais escopo:** além do cadastro, é preciso um endpoint de rotação ([09:21] Sofia).
- **Prazo fixo para o cliente migrar:** depois das 24h, "a antiga morre" ([09:21] Sofia).
- **Revisão obrigatória:** o código de HMAC e de geração de secret exige pelo menos dois dias úteis de revisão de segurança antes do deploy ([09:46] Sofia).

**Trade-off explícito:** a equipe aceita construir um endpoint de rotação, conviver com duas secrets válidas por 24h ([09:21] Sofia) e reservar tempo de revisão ([09:46] Sofia). Em troca, um vazamento não compromete todos os clientes ([09:21] Sofia).

## Mais Informações

- Origem no rascunho: DEC-09. Contexto: RF-02, RF-07, RES-07 e RES-09. Alternativas: DESC-07.
- Fatos de código (`docs/drafts/CODE_DRAFT.md`):
  - Não há uso de HMAC nem de `crypto` no projeto (Seção 5).
  - A lista `redact` do logger em `src/shared/logger/index.ts` cobre authorization, cookie, `*.password`, `*.passwordHash`, `*.token` e `*.accessToken` (COD-15).
- Os headers de entrega estão no [ADR-006](ADR-006-contrato-do-evento-payload-e-headers.md).
