# Webhooks de Notificação de Pedidos: design docs gerados com IA

## Sobre o desafio

O desafio era transformar a transcrição de uma reunião técnica em um pacote de design docs. Na reunião, o time de um OMS (Order Management System) decidiu como construir um sistema de webhooks de notificação de pedidos. O pacote tem PRD, RFC, FDD, ADRs e um tracker de rastreabilidade.

Usei IA como ferramenta principal de produção, e meu papel foi dirigir, revisar e corrigir. A regra que guiou o trabalho inteiro foi a rastreabilidade: toda afirmação nos documentos precisa vir de uma fala da transcrição (`[hh:mm] Nome`) ou de um arquivo real do código. Quando não há fala, não há afirmação.

## Ferramentas de IA utilizadas

- **Claude (chat, dentro de um Projeto com as transcrições das aulas): mentor e revisor.** Revisei cada prompt com ele antes de rodar. Depois de rodar, revisei com ele cada resultado contra os critérios de aceite.
- **Claude Code: executor.** Leu a transcrição e o código e gerou os rascunhos e os documentos finais.
- **Plugin adrs-management (repositório do curso): avaliado e não usado.** No prompt dos ADRs, incluí um template MADR tirado do repositório do MADR, e o resultado foi satisfatório.
- **ChatGPT (chat): adaptação de prompts.** Usei para modificar prompts prontos do curso, principalmente o do FDD, que funcionava em modo de entrevista.

## Workflow adotado

Segui esta ordem:

1. **Rascunho de decisões (`docs/drafts/DECISIONS_DRAFT.md`).** É um filtro da transcrição. Ele separa decisões, requisitos, restrições, itens descartados, adiados e em aberto, detalhes técnicos e mudanças de posição. Cada item tem evidência literal e `[hh:mm] Nome`. Comecei por aqui porque nem tudo o que se fala numa reunião vira requisito, e os documentos seguintes precisavam partir de uma base já filtrada.
2. **Rascunho de código (`docs/drafts/CODE_DRAFT.md`).** Localiza no código real os ganchos citados na reunião, como `changeStatus`, `requireRole`, as classes de erro e o logger. Fiz isso antes dos documentos para que as referências ao código apontassem para arquivos que existem.
3. **ADRs (`docs/adrs/`).** Aprovei a lista de decisões antes de qualquer ADR ser escrito. Escrevi os ADRs antes do RFC e do FDD porque os outros documentos fazem link para eles em vez de repetir as decisões.
4. **RFC (`docs/RFC.md`).** A proposta técnica para revisão: abordagem, alternativas e questões em aberto, com um link para o ADR de cada decisão.
5. **FDD (`docs/FDD.md`).** O documento mais detalhado: fluxos, contratos, erros e integração com o código. Ficou para depois do RFC porque depende das decisões e do mapeamento do código.
6. **PRD (`docs/PRD.md`).** A visão de produto: problema, objetivos, escopo e riscos. Os critérios de aceitação e os testes fazem link para o FDD.
7. **Tracker (`docs/TRACKER.md`).** Liga cada item dos documentos à sua origem na transcrição ou no código. Ficou por último porque depende de todos os IDs já existirem.
8. **README.** Este arquivo.

O padrão de interação foi o mesmo em todas as etapas:

1. Eu escrevia o prompt.
2. O mentor (Claude chat) revisava o prompt.
3. O Claude Code executava.
4. Eu conferia o resultado antes de seguir, inclusive procurando na transcrição uma amostra das citações para confirmar o horário, o nome e a fala.

Fiz um commit ao fim de cada etapa.

Mantive a pasta `docs/drafts/` como registro do processo. Ela tem os dois rascunhos e os arquivos de prompt de cada etapa (`Prompt0` a `Prompt6` e `FollowUp1-PostFDD.txt`).

## Prompts customizados

### Filtro da transcrição

Este prompt resolve a separação entre o que foi decidido, o que foi descartado e o que ficou em aberto. Cada item tem evidência literal e `[hh:mm] Nome`.

```text
Com base no arquivo TRANSCRICAO.md, e somente nele, filtre as informações ditas na reunião nas categorias abaixo:

1. Decisões fechadas
2. Requisitos funcionais explícitos
3. Restrições
4. Pontos descartados
5. Pontos adiados para fases futuras
6. Pontos não decididos (questões em aberto)
7. Detalhes técnicos secundários
8. Mudanças de posição (algo decidido ou proposto e depois alterado na reunião)

Regras:
- Cada item deve ser rastreado à transcrição no formato [hh:mm] Nome, onde Nome é quem falou o trecho que sustenta o item.
- Descartado é diferente de adiado. Descartado = não será feito. Adiado = ficou para depois.
- Não deduza itens que ninguém falou. Tudo deve ser rastreável a uma fala da reunião. Se não encontrar a fala, não inclua o item.
- Cada item entra em uma única categoria, a mais forte. Se ele também se encaixar em outra, cite isso na Observação.
- Mudanças de posição vão na categoria 8, registrando onde surgiu, onde mudou e por quê. O estado final também aparece na categoria correspondente (1, 4 ou 5), com referência ao ID da categoria 8.
- As questões em aberto o ponto precisa ter sido levantado por alguém na reunião apontando o ponto como pendente ou não resolvido.

Formato: uma tabela por categoria, todas com as mesmas colunas:

ID | Descrição | Evidência | Rastreamento | Nível de segurança | Observação

- ID: prefixo por categoria (DEC-01, RF-01, RES-01, DESC-01, ADI-01, ABE-01, TEC-01, MUD-01)
- Evidência: trecho curto e literal da fala
- Rastreamento: [hh:mm] Nome
- Nível de segurança: Alta (dito literalmente), Média (depende de juntar várias falas) ou Baixa (existe uma fala literal, mas não está claro se aquilo foi decidido ou em qual categoria entra)
- Observação, conforme a categoria:
  - Descartados: motivo do descarte
  - Adiados: para quando e por quê, com rastreamento
  - Não decididos: o que ficou pendente e quem ficou de resolver, se alguém foi citado
  - Mudanças de posição: [hh:mm] Nome de onde surgiu → [hh:mm] Nome de onde mudou, e o motivo
  - Demais categorias: livre, se necessário

Ao final, inclua um resumo com:
- quantidade de itens por categoria
- lista dos itens com Nível de segurança Média ou Baixa

Salve o resultado em docs/drafts/DECISIONS_DRAFT.md (pasta de rascunhos).
Não leia nenhum outro arquivo além de TRANSCRICAO.md. Não crie nem altere nenhum outro arquivo.
```

### FDD

É uma adaptação do prompt do curso, que funcionava em modo de entrevista. Ele impede que a IA preencha lacunas: o que não foi discutido vai para exclusões ou pendências, e o que é derivado aparece marcado como proposta.

```text
# Geração do FDD — Feature Design Document

## 1. Papel e objetivo

Atue como um **Arquiteto de Software Sênior, especializado em documentação técnica, arquitetura de sistemas e implementação de features**.

Sua responsabilidade é produzir a versão final do arquivo `docs/FDD.md`, detalhando o **como implementar** da feature de webhooks, utilizando como referência a documentação, as decisões técnicas já estabelecidas e o código-fonte existente no projeto.

O FDD deve ser suficientemente técnico, detalhado e acionável para que um desenvolvedor consiga iniciar a implementação sem depender de esclarecimentos adicionais.

## 2. Fontes obrigatórias de informação

Antes de produzir o documento, localize, leia e analise integralmente as seguintes fontes:

### 2.1. Transcrição da reunião — fonte primária

- `TRANSCRICAO.md`: fonte primária da verdade sobre os requisitos, as decisões técnicas, as restrições, as alternativas discutidas e os itens aprovados, descartados ou adiados durante a reunião.

Identifique na transcrição:

- Requisitos funcionais e não funcionais.
- Decisões técnicas e arquiteturais aprovadas.
- Restrições explicitamente estabelecidas.
- Alternativas consideradas e descartadas.
- Funcionalidades e mecanismos adiados.
- Pendências que permaneceram sem decisão.
- Responsáveis pelas declarações e respectivos timestamps.

Preserve o significado e o contexto das falas. Uma sugestão apresentada durante a reunião não deve ser interpretada automaticamente como uma decisão aprovada.

### 2.2. Documentação técnica consolidada

- **RFC:** utilize o RFC existente no projeto como referência para os requisitos, objetivos, escopo e solução técnica acordada.
- **ADRs:** utilize os Architecture Decision Records existentes como referência para as decisões arquiteturais consolidadas, suas consequências e restrições.

Não reproduza integralmente as justificativas arquiteturais já documentadas nos ADRs. Faça referências e utilize links relativos para os documentos correspondentes.

Verifique se as decisões registradas nesses documentos são compatíveis com a transcrição da reunião.

### 2.3. Rascunhos e documentos auxiliares

- `docs/drafts/DECISIONS_DRAFT.md`: utilize as decisões registradas, os requisitos funcionais e não funcionais, as restrições, as exclusões e as referências à reunião como insumos para o detalhamento técnico.
- `CODE_DRAFT.md`: utilize o levantamento prévio do código-fonte para identificar os arquivos, classes, métodos, componentes e pontos de integração relevantes para a implementação da feature.
- `docs/FDD.md`: utilize o documento existente como base estrutural e como referência para o conteúdo previamente elaborado. Preserve as informações válidas e sustentadas pelas fontes primárias.

Os rascunhos são documentos auxiliares. Sua existência não transforma automaticamente uma proposta em uma decisão aprovada.

### 2.4. Código-fonte existente

- `src/`: analise o código-fonte para verificar a arquitetura atual, os padrões de implementação, as classes, os métodos, as interfaces, os services, os controllers, os repositories, as entidades e os mecanismos de tratamento de erros.

Utilize o `CODE_DRAFT.md` como ponto de partida para direcionar a análise do código.

Valide diretamente em `src/` os caminhos de arquivos, nomes de classes, métodos e comportamentos apresentados no FDD.

O código-fonte deve servir como evidência da implementação atual e como referência para o detalhamento da implementação futura, não como autorização para ampliar o escopo da feature.

### 2.5. Localização e disponibilidade das fontes

Localize os arquivos RFC, ADRs, `TRANSCRICAO.md` e `CODE_DRAFT.md` pelos seus caminhos reais no repositório.

Não presuma caminhos que não tenham sido verificados.

Caso alguma fonte obrigatória não esteja disponível, registre essa limitação explicitamente no FDD, indicando quais informações não puderam ser verificadas.

Não invente o conteúdo de documentos ausentes.

---

## 3. Modo de execução e limites de inferência

### 3.1. Execução autônoma

Execute a tarefa de forma autônoma, sem interação com o usuário.

- Não faça perguntas.
- Não solicite esclarecimentos ou confirmações.
- Não interrompa a execução diante de informações incompletas.
- Leia todas as fontes obrigatórias disponíveis antes de iniciar a elaboração.
- Utilize o `CODE_DRAFT.md` para direcionar a exploração de `src/`.
- Preserve as decisões técnicas e arquiteturais estabelecidas.
- Identifique os pontos de integração com o sistema existente.
- Diferencie claramente o que já está implementado do que deverá ser implementado.
- Produza exclusivamente a documentação técnica.
- Não implemente a feature nem modifique o código-fonte.

A autonomia concedida refere-se à análise, organização, verificação e detalhamento das informações disponíveis. Ela não autoriza a criação de novas decisões, requisitos, restrições ou mecanismos arquiteturais.

### 3.2. Detalhes de implementação permitidos

Detalhes de implementação não explicitamente definidos durante a reunião podem ser propostos, desde que derivem diretamente de uma decisão registrada ou de um requisito aprovado e sejam compatíveis com os padrões existentes no código-fonte.

São exemplos de detalhes permitidos:

- Nomes de rotas HTTP.
- Nomes de campos e propriedades.
- Estrutura de requests e responses.
- Status codes HTTP.
- Códigos de erro no padrão `WEBHOOK_*`.
- Nomes de novos arquivos, classes e métodos.
- Assinaturas de métodos e interfaces.
- Organização dos componentes necessários à implementação de uma decisão existente.

Todos os detalhes não explicitamente definidos nas fontes deverão ser identificados como **Proposta de implementação**.

Cada proposta deverá apresentar:

- A decisão ou requisito aprovado que fundamenta sua existência.
- A referência à origem dessa decisão ou requisito.
- O padrão do código-fonte utilizado como referência, quando aplicável.
- O detalhamento técnico necessário para sua implementação.

Uma proposta de implementação não pode modificar, ampliar ou contrariar a decisão que lhe deu origem.

### 3.3. Decisões e mecanismos não permitidos

É proibido introduzir requisitos, restrições, mecanismos ou decisões arquiteturais que não possuam origem identificável nas fontes autorizadas.

Não utilize boas práticas de mercado, recomendações genéricas ou conhecimentos técnicos externos como justificativa suficiente para introduzir novas funcionalidades ou mecanismos.

Não inclua mecanismos que não foram discutidos na reunião, tais como:

- Jitter.
- Prevenção de SSRF.
- Distributed tracing.
- Alertas operacionais.

Esses itens somente poderão integrar o desenho técnico se houver evidência de sua aprovação nas fontes autorizadas.

A existência de um mecanismo em `src/` também não autoriza automaticamente sua inclusão no escopo da feature. Sua reutilização deverá estar fundamentada em uma necessidade decorrente de uma decisão ou requisito aprovado.

### 3.4. Tratamento de itens descartados ou adiados

Funcionalidades, mecanismos e alternativas explicitamente descartados, adiados ou considerados fora do escopo durante a reunião não deverão integrar o desenho técnico da implementação atual.

Identifique e registre esses itens na seção **Escopo e exclusões**, incluindo, conforme estabelecido na reunião:

- Arquivamento de eventos e políticas de retenção relacionadas ao arquivamento.
- Processamento com múltiplos workers.
- Mecanismos de concorrência específicos de uma arquitetura multi-worker.
- Envio de e-mail como fallback.
- Rate limiting.
- Demais itens descartados ou adiados identificados na transcrição.

Para cada exclusão, informe:

- Item excluído.
- Classificação: descartado, adiado ou fora do escopo.
- Motivo registrado na reunião, caso exista.
- Referência à fala correspondente no formato `[hh:mm] Nome`.

Não reintroduza esses itens em outras seções do documento como propostas de implementação, estratégias de resiliência, recomendações ou critérios de aceite.

Respeite a decisão de utilizar um único worker, sem antecipar mecanismos específicos de uma arquitetura multi-worker.

### 3.5. Tratamento de informações não definidas

Quando uma informação necessária não estiver definida nas fontes, aplique as seguintes regras:

1. Se for um detalhe de implementação derivável de uma decisão existente, apresente-o como **Proposta de implementação**, seguindo as regras da seção 3.2.
2. Se exigir uma nova decisão técnica ou arquitetural, registre-a como **Pendência técnica**, sem estabelecer uma solução.
3. Se tiver sido explicitamente descartada ou adiada, registre-a em **Escopo e exclusões**.
4. Se não possuir origem identificável e não for necessária para cumprir a estrutura obrigatória do FDD, não a inclua.
5. Se for exigida pela estrutura obrigatória do FDD, mas não tiver sido definida na reunião, registre a ausência de definição sem inventar uma solução.

Por exemplo, caso o enunciado exija a documentação de tracing, mas a reunião não tenha definido uma estratégia, registre:

> **Tracing:** não definido na reunião. Nenhuma estratégia de tracing foi estabelecida para esta feature.

Complemente essa informação com a situação atual do código-fonte somente após verificá-la diretamente em `src/`.

A ausência de uma decisão não constitui autorização para tomá-la.

### 3.6. Rastreabilidade obrigatória — sem fala, sem afirmação

Adote como princípio fundamental:

**Sem fala, sem afirmação de requisito ou decisão aprovada.**

Todo requisito, decisão, restrição ou exclusão atribuído à reunião deverá possuir uma referência explícita à transcrição, utilizando o formato:

`[hh:mm] Nome`

A referência deverá aparecer junto à afirmação que fundamenta, permitindo identificar sua origem sem depender de interpretações posteriores.

Quando uma afirmação depender de múltiplas falas, cite todas as referências relevantes.

Utilize também referências complementares conforme a natureza da informação:

- Requisitos: identificador original do requisito, como `RF-XX` ou `RNF-XX`.
- Decisões arquiteturais: identificador e link relativo para o ADR correspondente.
- Informações técnicas consolidadas: seção correspondente do RFC.
- Evidências do código-fonte: caminho real do arquivo, classe e método, quando aplicável.
- Propostas de implementação: referência à decisão ou requisito de origem e ao padrão de código utilizado.
- Exclusões: timestamp e responsável pela declaração correspondente.

Não invente timestamps, nomes de participantes, identificadores de requisitos, identificadores de ADRs ou referências ao código-fonte.

Não utilize uma fala como evidência de uma afirmação que extrapole seu significado original.

Preserve os identificadores existentes nos documentos de origem para facilitar a posterior atualização do tracker de rastreabilidade.

### 3.7. Classificação das informações

Diferencie explicitamente as seguintes categorias ao longo do FDD:

| Classificação | Significado | Evidência obrigatória |
|---|---|---|
| Decisão aprovada | Decisão efetivamente estabelecida na reunião | Transcrição e ADR/RFC, quando aplicável |
| Requisito aprovado | Comportamento ou restrição estabelecida para a feature | Transcrição e identificador do requisito, quando existente |
| Implementação existente | Comportamento atualmente presente no sistema | Código-fonte verificado |
| Proposta de implementação | Detalhamento técnico derivado de uma decisão ou requisito aprovado | Decisão de origem e padrão de código, quando aplicável |
| Pendência técnica | Informação necessária que permanece sem decisão | Evidência da ausência de definição ou referência à discussão |
| Item descartado | Alternativa explicitamente rejeitada | Transcrição |
| Item adiado | Funcionalidade ou mecanismo postergado | Transcrição |
| Fora do escopo | Item não contemplado pela implementação atual | Transcrição ou escopo aprovado |

Não apresente propostas de implementação, sugestões discutidas ou pendências como decisões consolidadas.

Não transforme a necessidade de preencher uma seção do FDD em justificativa para inventar conteúdo.

---

## 4. Hierarquia das fontes e resolução de divergências

### 4.1. Ordem de precedência

Utilize a seguinte hierarquia de autoridade para determinar os requisitos, as decisões e o escopo da feature:

| Prioridade | Fonte | Finalidade |
|---|---|---|
| 1 | `TRANSCRICAO.md` | Fonte primária dos requisitos, decisões, restrições e exclusões acordados na reunião |
| 2 | ADRs e RFC | Formalização das decisões arquiteturais, requisitos e solução técnica acordada |
| 3 | `DECISIONS_DRAFT.md`, `CODE_DRAFT.md` e conteúdo original de `docs/FDD.md` | Insumos auxiliares, levantamento técnico e organização das informações |
| 4 | Código-fonte em `src/` | Evidência da implementação atual, padrões técnicos e pontos reais de integração |

A transcrição é a fonte primária para determinar **o que foi decidido**.

Os ADRs e o RFC formalizam essas decisões e devem ser referenciados, evitando duplicação de conteúdo.

Os rascunhos auxiliam na elaboração do documento, mas não possuem autoridade para criar ou alterar decisões.

O código-fonte determina **o que existe atualmente** e fornece evidências para detalhar **como implementar o que foi decidido**.

### 4.2. Autoridade conforme a natureza da informação

A hierarquia documental não significa que uma descrição presente na transcrição ou nos rascunhos tenha precedência sobre a realidade verificável do código-fonte.

Aplique a autoridade de cada fonte conforme a natureza da informação:

- Para requisitos, escopo, restrições e decisões aprovadas: priorize a transcrição.
- Para formalização e referência de decisões arquiteturais: utilize os ADRs e o RFC, verificando sua correspondência com a transcrição.
- Para existência de arquivos, classes, métodos e comportamentos atuais: priorize o código-fonte.
- Para localização inicial dos pontos de integração: utilize o `CODE_DRAFT.md` e valide suas informações em `src/`.
- Para detalhes de implementação futuros: utilize as decisões aprovadas e os padrões existentes no código, identificando explicitamente as propostas.

### 4.3. Resolução de divergências

Caso sejam identificadas divergências entre as fontes:

1. Identifique as informações conflitantes.
2. Registre os documentos e referências envolvidos.
3. Determine qual fonte possui autoridade sobre a natureza da informação.
4. Preserve a decisão efetivamente aprovada na reunião.
5. Utilize o código-fonte como evidência da implementação atual.
6. Registre como pendência qualquer divergência que não possa ser resolvida pelas fontes disponíveis.

Quando um ADR, RFC ou rascunho apresentar uma decisão sem correspondência identificável na transcrição, não a considere automaticamente aprovada.

Quando o código-fonte apresentar uma implementação diferente daquela descrita na documentação, registre a diferença entre o estado atual e o estado esperado, sem inventar uma nova decisão para conciliá-los.

Quando uma discussão apresentar alternativas sem uma conclusão explícita, não selecione uma alternativa por conta própria.

Não resolva divergências mediante novas decisões arquiteturais.

### 4.4. Referências aos ADRs e ao RFC

O FDD deverá concentrar-se no detalhamento técnico de **como implementar** a feature.

Ao utilizar uma decisão arquitetural já documentada:

- Identifique a decisão.
- Referencie o ADR correspondente mediante link relativo.
- Preserve a referência à transcrição.
- Descreva suas consequências práticas para a implementação.

Não reproduza extensivamente o contexto, as alternativas consideradas, os trade-offs ou as justificativas já documentadas nos ADRs.

Utilize o RFC como referência para os requisitos e o escopo, mantendo seus identificadores originais e estabelecendo a relação entre esses requisitos e os componentes técnicos descritos no FDD.

### 4.5. Regra final de autoridade

Nenhuma seção obrigatória do FDD, recomendação técnica, boa prática de mercado ou sugestão gerada pela IA possui autoridade para substituir, ampliar ou contrariar as decisões estabelecidas nas fontes.

O objetivo é detalhar tecnicamente a implementação das decisões existentes, e não completar o processo de tomada de decisões em nome dos participantes da reunião.

## 5. Estrutura obrigatória do FDD

Produza o arquivo `docs/FDD.md` detalhando o **como implementar** da feature.

O documento deve seguir o formato apresentado no curso, respeitando a estrutura existente no FDD original e incluindo, no mínimo, as seguintes seções:

### 5.1. Contexto e motivação técnica

- Contextualização do sistema existente.
- Problema técnico que motivou a criação da feature.
- Limitações da arquitetura atual relacionadas à feature.
- Justificativa das decisões arquiteturais adotadas.
- Benefícios técnicos esperados.

### 5.2. Objetivos técnicos

- Objetivos da implementação.
- Comportamentos esperados.
- Requisitos funcionais e não funcionais relevantes.
- Garantias técnicas oferecidas pela solução.

### 5.3. Escopo e exclusões

- Funcionalidades contempladas.
- Componentes que serão criados.
- Componentes existentes que serão modificados.
- Responsabilidades do módulo de webhooks.
- Funcionalidades explicitamente fora do escopo.

### 5.4. Arquitetura e fluxos detalhados

Descreva detalhadamente os fluxos técnicos relacionados a:

- Geração do evento de domínio.
- Criação do evento na outbox.
- Persistência e consistência transacional.
- Identificação e processamento dos eventos pelo worker.
- Entrega do webhook.
- Processamento de respostas bem-sucedidas.
- Tratamento de falhas temporárias e permanentes.
- Retry e backoff.
- Encaminhamento para a Dead Letter Queue (DLQ).
- Idempotência.
- Concorrência e prevenção de processamento duplicado.
- Transições de estado.
- Recuperação em caso de falha ou interrupção do worker.

Para cada fluxo, descreva:

- Gatilho inicial.
- Componentes envolvidos.
- Sequência de operações.
- Condições e validações.
- Limites transacionais.
- Estados envolvidos.
- Comportamento em caso de sucesso ou falha.
- Resultado esperado.

Inclua diagramas Mermaid de sequência, fluxo ou estados quando contribuírem para a compreensão da implementação.

### 5.5. Contratos públicos

Documente todos os contratos públicos previstos para a feature, incluindo os endpoints HTTP aplicáveis.

Para cada endpoint, especifique:

- Método HTTP.
- Rota.
- Responsabilidade.
- Autenticação e autorização.
- Headers obrigatórios e opcionais.
- Parâmetros de entrada.
- Estrutura do request.
- Estrutura do response.
- Exemplos de payloads JSON.
- Status codes.
- Regras de validação.
- Semântica da operação.
- Comportamento em situações de erro.
- Requisitos de idempotência, quando aplicáveis.
- Mostre a requisição HTTP completa (método, rota, headers e corpo quando houver) e a resposta (status e corpo).

Documente também o contrato dos eventos e dos webhooks enviados aos consumidores externos.

Mantenha os contratos compatíveis com os padrões existentes no código-fonte e com as decisões técnicas estabelecidas.

### 5.6. Modelo de dados e persistência

Descreva, conforme aplicável:

- Entidades e tabelas necessárias.
- Campos e tipos de dados.
- Relacionamentos.
- Constraints.
- Índices.
- Estados e transições.
- Regras de persistência.
- Estratégias de consistência transacional.
- Migrations necessárias.
- Política de retenção dos eventos.

Diferencie os modelos existentes dos modelos propostos para a implementação.

### 5.7. Matriz de erros previstos

Elabore uma matriz de erros utilizando códigos no padrão `WEBHOOK_*`.

Para cada erro, informe:

| Código | Cenário | HTTP Status | Retryable | Tratamento | Resultado esperado |
|---|---|---|---|---|---|

Contemple os erros relevantes relacionados a validação, configuração, persistência, comunicação externa, timeout, processamento, retries e DLQ.

Identifique como as classes de erro existentes no projeto poderão ser reutilizadas ou estendidas.

Não apresente códigos de erro propostos como se já existissem no código-fonte.

### 5.8. Estratégias de resiliência

Detalhe as estratégias aplicáveis a:

- Timeouts.
- Retries.
- Backoff.
- Jitter.
- Limite de tentativas.
- Classificação de erros recuperáveis e não recuperáveis.
- Fallback.
- Dead Letter Queue.
- Idempotência.
- Recuperação após falhas.
- Prevenção de duplicidade.
- Isolamento de falhas.

Especifique parâmetros, limites e comportamentos conforme as decisões técnicas existentes.

Quando um parâmetro ainda não estiver definido, apresente uma proposta fundamentada e identifique-a explicitamente como tal.

### 5.9. Observabilidade

Defina os mecanismos necessários para monitoramento e diagnóstico da feature.

Inclua:

- Métricas operacionais.
- Métricas de sucesso e falha.
- Métricas de latência.
- Quantidade de eventos pendentes.
- Quantidade de retries.
- Quantidade de eventos na DLQ.
- Logs estruturados.
- Níveis de logging.
- Identificadores de correlação.
- Distributed tracing, quando aplicável.
- Alertas operacionais.
- Proteção de informações sensíveis nos logs.

Especifique o que deverá ser observado, em quais etapas do fluxo e com qual finalidade.

### 5.10. Segurança

Descreva os mecanismos de segurança aplicáveis à feature, considerando:

- Autenticação e autorização.
- Validação de URLs de destino.
- Prevenção de SSRF.
- Assinatura e verificação de autenticidade dos webhooks.
- Gerenciamento de segredos.
- Proteção de dados sensíveis.
- Validação de payloads.
- Prevenção de replay.
- Comunicação segura.

Respeite as decisões estabelecidas e diferencie requisitos obrigatórios de recomendações técnicas adicionais.

### 5.11. Dependências e compatibilidade

Identifique:

- Dependências internas.
- Dependências externas.
- Bibliotecas necessárias.
- Serviços e infraestrutura envolvidos.
- Configurações e variáveis de ambiente.
- Compatibilidade com a arquitetura existente.
- Impactos sobre funcionalidades atuais.
- Necessidade de migrations.
- Compatibilidade retroativa.

Não introduza novas tecnologias ou dependências sem justificativa técnica.

### 5.12. Integração com o sistema existente

**Esta seção é obrigatória e específica deste desafio.**

Analise diretamente o código-fonte presente em `src/` e identifique **pelo menos quatro caminhos de arquivos reais** que terão relação com a implementação do módulo de webhooks.

Para cada arquivo identificado, descreva:

- Caminho completo relativo à raiz do projeto.
- Responsabilidade atual do arquivo.
- Classes, métodos ou interfaces relevantes.
- Como a feature deverá se integrar ao componente.
- Alterações necessárias.
- Comportamentos existentes que deverão ser preservados.
- Possíveis impactos e dependências.

Apresente uma tabela seguindo o formato:

| Caminho real do arquivo | Componente ou método | Responsabilidade atual | Integração proposta | Alteração necessária |
|---|---|---|---|---|

Detalhe especialmente, caso estejam presentes no código-fonte:

- Como o método `changeStatus` será estendido para integrar a geração de eventos.
- Como a criação do evento na outbox será integrada à operação de negócio.
- Como as classes de erro existentes serão reutilizadas ou estendidas.
- Como os services, repositories e controllers existentes participarão da implementação.
- Como os mecanismos de persistência e gerenciamento de transações serão aproveitados.
- Como os padrões arquiteturais existentes serão preservados.

Todos os caminhos de arquivos, nomes de classes e métodos apresentados como existentes devem ser verificados diretamente no código-fonte.

Não invente referências para atender ao requisito mínimo de quatro arquivos. Caso não seja possível identificar quatro arquivos relevantes, registre explicitamente essa limitação.

### 5.13. Estratégia de implementação

Apresente um plano técnico de implementação organizado em etapas sequenciais.

Para cada etapa, informe:

- Objetivo.
- Arquivos existentes que deverão ser modificados.
- Novos arquivos que deverão ser criados.
- Componentes envolvidos.
- Dependências de etapas anteriores.
- Responsabilidades a serem implementadas.
- Resultado esperado.

Identifique claramente os caminhos de arquivos novos como **propostos**, diferenciando-os dos arquivos existentes.

Inclua pseudocódigo ou exemplos técnicos quando forem úteis para esclarecer a implementação.

### 5.14. Estratégia de testes

Defina os cenários de testes necessários para validar a feature:

- Testes unitários.
- Testes de integração.
- Testes end-to-end.
- Testes dos contratos HTTP.
- Testes de consistência transacional.
- Testes de idempotência.
- Testes de concorrência.
- Testes de retries e backoff.
- Testes de timeout.
- Testes de encaminhamento para DLQ.
- Testes de regressão.
- Testes de recuperação após falhas.

Relacione os testes aos fluxos técnicos e critérios de aceite.

### 5.15. Critérios de aceite técnicos

Defina critérios objetivos, verificáveis e mensuráveis.

Utilize identificadores únicos, como `CA-01`, `CA-02` e `CA-03`.

Para cada critério, especifique:

- Condição inicial.
- Ação executada.
- Comportamento esperado.
- Forma de validação.

Utilize o formato Given/When/Then quando apropriado.

Evite critérios genéricos ou subjetivos que não possam ser verificados por meio de testes.

### 5.16. Riscos e mitigação

Apresente uma matriz contendo:

| Risco | Probabilidade | Impacto | Estratégia de mitigação |
|---|---|---|---|

Considere riscos técnicos, arquiteturais, operacionais, de segurança, consistência de dados, desempenho e compatibilidade.

### 5.17. Decisões, premissas e pendências técnicas

Registre:

- Decisões técnicas consolidadas.
- Decisões propostas durante a elaboração do FDD.
- Premissas adotadas.
- Eventuais divergências entre a documentação e o código-fonte.
- Informações que não puderam ser verificadas.
- Pendências que deverão ser consideradas durante a implementação.

Não transforme pendências em perguntas ao usuário.

## 6. Regras de qualidade

O documento deverá:

- Ser escrito em português, mantendo a terminologia técnica em inglês quando apropriado.
- Utilizar linguagem técnica, objetiva e precisa.
- Ser escrito em Markdown válido.
- Priorizar detalhes de implementação em vez de explicações conceituais genéricas.
- Manter consistência com as decisões arquiteturais existentes.
- Utilizar os nomes reais de classes, métodos e arquivos identificados no projeto.
- Apresentar exemplos concretos e acionáveis.
- Evitar redundâncias e informações irrelevantes.
- Diferenciar fatos verificados, decisões estabelecidas, propostas e premissas.
- Garantir rastreabilidade entre decisões técnicas, componentes, fluxos, implementação e critérios de aceite.

Não invente funcionalidades existentes, endpoints, métodos, classes, bibliotecas, configurações ou arquivos.

Quando for necessário propor novos componentes, identifique-os explicitamente como parte da implementação futura.

## 7. Validação final

Antes de finalizar o documento, realize uma revisão técnica verificando:

- Se todas as seções obrigatórias foram contempladas.
- Se todas as decisões relevantes de `DECISIONS_DRAFTS.md` foram incorporadas.
- Se os caminhos de arquivos existentes foram verificados em `src/`.
- Se os contratos públicos são consistentes com os fluxos descritos.
- Se a matriz de erros utiliza o padrão `WEBHOOK_*`.
- Se os fluxos de outbox, worker, retry e DLQ estão suficientemente detalhados.
- Se os critérios de aceite são verificáveis.
- Se a seção de integração apresenta pelo menos quatro caminhos reais de arquivos ou registra justificadamente a impossibilidade.
- Se as propostas técnicas estão claramente diferenciadas das funcionalidades existentes.
- Se um desenvolvedor consegue iniciar a implementação utilizando o FDD como referência principal.

Corrija as inconsistências identificadas antes de concluir.

## 8. Formato e entrega

A saída final deverá ser exclusivamente o documento técnico em formato Markdown.

**Arquivo de destino:** `docs/FDD.md`

Leia e analise o conteúdo original desse arquivo antes de substituí-lo pela versão final, preservando todas as informações e decisões relevantes.

Grave diretamente o resultado em `docs/FDD.md`.

Não crie arquivos adicionais.
Não altere `docs/drafts/DECISIONS_DRAFTS.md`.
Não modifique nenhum arquivo da pasta `src/`.
Não gere JSON, PDF ou outros formatos.
Não apresente perguntas, sugestões de continuidade ou mensagens introdutórias.

Caso o ambiente não permita gravar arquivos, retorne exclusivamente o conteúdo Markdown completo que deverá compor `docs/FDD.md`.

**Execute a análise e produza o FDD final imediatamente.**
```

### ADRs

```text
Dentro das decisões geradas em docs/drafts/DECISIONS_DRAFT.md focando nos itens listados em "1. Decisões fechadas".

Use as demais seções do rascunho como fonte e conferência:
- Restrições (3) e Requisitos funcionais (2): explicam o Contexto da decisão.
- Pontos descartados (4) e Mudanças de posição (8): alimentam as Alternativas Consideradas.
- Pontos adiados (5): entram nas Consequências.
A Decisão registrada nunca pode adotar algo que foi descartado nem contrariar uma restrição.

Produza entre 5 e 8 ADRs em arquivos separados entro de docs/adrs/, nomeados no formato ADR-NNN-titulo-em-kebab-case.md (exemplo ADR-001-outbox-no-mysql.md).
Cada ADR deve seguir o formato MADR com no mínimo as seções: Status, Contexto, Decisão, Alterantivas Consideradas (pelo menos 1 alternativa real discutida ou plausível), consequências (positivas e negativas, com trade-off explícito).
Pelo menos 1 ADR deve referenciar explicitamente arquivos, módulos ou padrões do código existente.
O conjunto de ADRs deve cobrir, no mínimo, 5 das 6 decisões principais discutidas na reunião:

- Padrão Outbox no mysql
- Política de Retry com backoff e DLQ
- Autenticação HMAC-SHA256 com secret por endpoint
- Garantia at-least-once com X-Event-ID
- Worker em processo separado em polling
- Reuso dos padrões existentes do projeto

Decisões técnicas secundárias (como formato de payload, timeouts, headers, entre outras descrita em DECISION_DRAFT.md item "7. Detalhes técnicos secundários") podem virar ADRs adicionais.

Contexto, Decisão, Alternativas e Consequências devem citar a origem no formato [hh:mm] Nome.
- Use o DECISIONS_DRAFT.md como ponto de partida, mas a fonte da verdade é a TRANSCRICAO.md.
- Pode citar falas que não estejam no rascunho, desde que confira o trecho na TRANSCRICAO.md.
- Nunca substitua uma fala por cálculo, resumo ou interpretação sua. Se não houver fala que sustente uma afirmação, não faça a afirmação.

Use o arquivo docs/drafts/CODE_DRAFT.md para entender os padrões de código. 

- Decisões relacionadas devem ser agrupadas no mesmo ADR. Decisões menores podem ficar fora dos ADRs (vão para o FDD).
- Só cite caminhos de código que estejam listados em docs/drafts/CODE_DRAFT.md.
- Status de todos os ADRs: Aceito. Deciders: participantes da reunião. Data: não invente; use "reunião técnica (quinta-feira)", como na transcrição.
- Escreva em português. Não crie nem altere nenhum arquivo fora de docs/adrs/.

O formato de saída é o formato MADR, com as seções já citadas. Template de exemplo de saída em: https://github.com/adr/madr/blob/develop/template/adr-template.md

Sempre que for citar um código, tenha certeza que o código existe, não invente caminho. O caminho deve ser confirmado e não inferido, verifique duas vezes antes de seguir.

As alternativas consideradas (pelo menos 1 alternativa real discutida ou plausível), não deve ser inventada, dê preferência a alternativas reais do rascunho, e que qualquer alternativa não discutida na reunião seja marcada como tal.

Antes de escrever qualquer ADR, me traga uma lista (títulos e IDs de origem) dos ADRs que serão escritos.
```

## Iterações e ajustes

1. **Filtro da transcrição.** O primeiro prompt era genérico, e um pedido genérico não diz à IA o que filtrar nem como provar cada item. Refinei o prompt em 3 versões, acrescentando evidência literal, questões em aberto, mudanças de posição e IDs.
2. **Questões em aberto inventadas.** A legenda definia confiança "Baixa" como "interpretação", e com isso a IA inventou 2 questões em aberto que ninguém levantou na reunião. Corrigi a definição, as duas questões sumiram e o rascunho passou de 78 para 74 itens.
3. **Plugin adrs-management.** O plugin gera ADRs a partir de decisões que já estão implementadas no código. Aqui as decisões vinham de uma reunião e ainda não existiam no código. Substituí o `/adr-identify` pelo rascunho de decisões e usei o template MADR.
4. **Rascunho de código mal direcionado.** A primeira versão do prompt misturava itens que já existiam no código (como `OrderService` e `src/server.ts`) com itens que ainda seriam criados (como `webhook_outbox` e `src/worker.ts`), o que geraria uma lista de "não encontrado". Também limitava a leitura a `src/`, deixando de fora `prisma/schema.prisma` e `package.json`. Reestruturei o prompt em 5 seções (ganchos existentes, itens novos, módulo de referência, transversais, não encontrados), com IDs `COD-` e a regra de descrever só o que o código faz hoje, sem propor a implementação.
5. **Geração das ADRs.** A primeira versão do prompt dizia que os ADRs "não deveriam conter" restrições, pontos descartados e mudanças de posição. Isso eliminaria a seção de Alternativas Consideradas, que é obrigatória. Corrigi para usar essas categorias como fonte de contexto, alternativas e consequências, agrupando as 24 decisões fechadas em 8 ADRs. Também pedi a lista de ADRs antes da escrita, e na revisão dessa lista tirei o rate limiting (questão em aberto) das consequências do ADR-003 e reclassifiquei o prazo (DEC-24) como assunto do PRD.
6. **Cálculo no lugar de fala.** A regra "citar só o rascunho" fez a IA trocar a fala "quase 15 horas" ([09:17] Diego) por um cálculo próprio (14h36). A regra passou a ser: "a `TRANSCRICAO.md` é a fonte da verdade; sem fala, sem afirmação".
7. **Alternativa do ADR-007 marcada como "não discutida".** A IA marcou uma alternativa do ADR-007 como não discutida, mas ela foi discutida em [09:29] Bruno. Corrigi o ADR.
8. **Prompt de FDD que incentivava preencher lacunas.** O prompt do curso levava a IA a completar o que faltava, como jitter, SSRF e retenção. Adaptei o prompt com a regra de "proposta derivada" e mandei o que não foi discutido para exclusões e pendências.
9. **Frase sem origem no ADR-008.** Ao gerar o FDD, a IA detectou que o ADR-008 dizia "a escolha fica para o FDD", e essa frase não tinha origem na transcrição. Corrigi o ADR para registrar só que a reunião não escolheu entre body e path ([09:32] Larissa).
10. **Endpoints sem request e response.** Só 2 endpoints do FDD tinham exemplo de request e response. Corrigi com um follow-up (`docs/drafts/FollowUp1-PostFDD.txt`).
11. **Testes ignorados pelo rascunho de código.** O rascunho de código não leu a pasta `tests/` e afirmou que não havia testes. O FDD detectou a divergência e a registrou como DIV-03. Na integração com o código, o FDD usa a estrutura real de `tests/`.
12. **"Focar só em aspectos técnicos" descartado.** Pensei em restringir o filtro da transcrição ao conteúdo técnico, mas isso eliminaria o material do PRD: o problema dos clientes, a meta de latência abaixo de 10s e o risco de perder a Atlas. Mantive o filtro completo.
13. **Citação sem nome no RFC.** Um risco do RFC citava `[09:50]–[09:52]`, sem o nome do falante, o que quebra o formato `[hh:mm] Nome` exigido pelo tracker. Corrigi para as falas específicas.
14. **Números do PRD sem invenção.** O PRD exige meta quantitativa e riscos com probabilidade e impacto, mas a reunião só deu o número da latência. O prompt passou a exigir "meta a definir" quando não há número na fala e a declarar que probabilidade e impacto são avaliação do autor.
15. **Porcentagens do tracker calculadas, não estimadas.** O primeiro prompt do tracker não definia o que era um "item identificável" nem como calcular a cobertura. Defini o denominador pelos IDs já existentes nos documentos e exigi contagem por script, com conferência de cada timestamp na transcrição e de cada caminho no repositório.
16. **Revisão final**: O prompt de revisão final achou citações de anotações de saída e requests incompletos

Foram **15 iterações principais**.

## Como navegar a entrega

Ordem sugerida de leitura:

1. [`docs/PRD.md`](docs/PRD.md): por que fazer e o quê. Problema, público, objetivos, escopo e riscos.
2. [`docs/RFC.md`](docs/RFC.md): a proposta técnica para revisão, com alternativas e questões em aberto.
3. [`docs/adrs/`](docs/adrs/): ADR-001 a ADR-008, uma decisão arquitetural por arquivo, com contexto, alternativas e consequências.
4. [`docs/FDD.md`](docs/FDD.md): como construir, em detalhe. Fluxos, contratos, erros, integração com o código e testes.
5. [`docs/TRACKER.md`](docs/TRACKER.md): a origem de cada item dos documentos, na transcrição ou no código.

Material de origem:

- [`TRANSCRICAO.md`](TRANSCRICAO.md): a transcrição da reunião, que é a fonte da verdade.
- [`docs/drafts/`](docs/drafts/): os rascunhos de decisões e de código e os prompts de cada etapa.

---

Enunciado original do desafio: <https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia>
