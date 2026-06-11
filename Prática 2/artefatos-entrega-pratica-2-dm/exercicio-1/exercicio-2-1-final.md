#### Exercício 2.1 — Definição do workflow de desenvolvimento AI First

**Projeto:** NovaTech Assistant — Assistente RAG de documentação interna
**Fase:** Cenário 2 — Estruturação pré-desenvolvimento
**Data:** 2026-06-10
**Elaborado por:** Delivery Manager (com apoio de Manager Assistant — DGS AI First Trail)

---

## Identificação do exercício

Este documento registra as decisões tomadas para o Exercício 2.1 da Trilha AI First DGS: definir como o time NovaTech operará no modelo AI First durante o desenvolvimento — quais ferramentas cada papel usa, em qual fase do ciclo, com quais gates de validação humana (HITL) e sob quais premissas.

O output deste exercício é insumo direto para os Exercícios 2.2 (Spec Driven Development) e 2.3 (configuração de MCP e skills).

---

## 1. Premissas adotadas

As premissas abaixo são acordos de trabalho explícitos. Se qualquer uma delas mudar, o workflow precisa ser revisado.

| # | Premissa | Impacto se quebrar |
|---|---|---|
| P1 | Todo o contexto do projeto (ADRs, specs, skills, AGENTS.md, prompts) vive no repositório `novatech-assistant` e é acessado via MCP filesystem/git | TL perde harness; agentes operam com contexto desatualizado |
| P2 | GitHub Copilot está licenciado para TL, Dev Pleno e Dev Sênior (QA: ver R3) | Sem Copilot, Devs perdem principal agente de codificação |
| P3 | DM, PS e QA têm acesso ao Claude Cowork | Se apenas chat disponível, capacidade de análise e geração de artefatos cai substancialmente |
| P4 | HITL é inegociável: nenhum artefato avança para a próxima fase sem gate humano explícito com responsável nomeado | Qualidade não rastreável; responsabilidade difusa |
| P5 | RAG tem comportamento probabilístico — critérios de aceite devem ser determinísticos e mensuráveis | Sem AC determinísticos, QA não consegue reprovar objetivamente |
| P6 | Os 12 documentos com contradições pendentes (Compliance NovaTech) exigem AC explícito antes de qualquer código | Sem AC para contradições, comportamento do assistente em casos de borda é indefinido |
| P7 | Azure DevOps é ferramenta de processo (boards, tracking), não ferramenta de IA | Confusão de papel gera expectativas erradas sobre automação |
| P8 | AGENTS.md é a constituição do projeto — decisão arquitetural não documentada no repo não existe para os agentes | Decisões verbais ou em ferramentas externas são invisíveis ao harness |

---

## 2. Ferramentas por papel

| Papel | Ferramenta principal | Ferramenta de apoio | O que NÃO usa |
|---|---|---|---|
| Delivery Manager | Claude Cowork | — | Claude Chat (sem file system; capacidade inferior) |
| Product Specialist | Claude Cowork | Claude Design (wireframes e protótipos com handoff bundle) | — |
| Tech Lead | GitHub Copilot + Harness ativo | — | Claude Chat (viola P1 — desincroniza contexto do harness) |
| Dev Pleno | GitHub Copilot + Harness ativo | — | Claude Chat |
| Dev Sênior | GitHub Copilot + Harness ativo | — | Claude Chat |
| QA | Claude Cowork | GitHub Copilot (se licenciado — ver R3) | — |

### O que é o Harness

O harness é o conjunto de artefatos acessíveis ao Copilot via MCP no IDE:

- `AGENTS.md` — constituição do projeto: regras, guardrails, boundary dos agentes
- `docs/adr/` — ADR-0001 a ADR-0004 com todas as decisões arquiteturais
- `specs/[módulo]/` — requirements.md, plan.md, tasks.md por componente
- `skills/` — Foundation → Domain → Artifact (TypeScript conventions, error handling, Azure patterns, testing patterns)
- `prompts/` — system prompt versionado e prompt-changelog
- `.mcp/mcp.json` — MCP servers ativos: filesystem, git, memory, everything

MCP servers configurados (locais, sem dependência de serviço externo):

| Necessidade | Server | Aponta para |
|---|---|---|
| Ler/editar código, specs, skills | `filesystem` | `./src ./specs ./skills` |
| Documentação de negócio NovaTech | `filesystem` | `./docs/novatech/` |
| Histórico, diff, branches | `git` | repositório local |
| Glossário e decisões persistentes | `memory` | grafo local |
| Explorar primitivas MCP | `everything` | — |

### Claude Design

Produto Anthropic Labs (powered by Claude Opus) usado pelo PS para criar wireframes e protótipos interativos. O handoff bundle exportado pelo Claude Design é consumido diretamente pelo Copilot/Claude Code na fase de implementação — sem necessidade de respecificação manual pelo Dev.

### Nota sobre Azure DevOps

Azure DevOps (boards e work items) é ferramenta de processo. Usado pelo DM para tracking de status e pelo Dev para registrar tasks. Não é agente de IA e não aparece no workflow como executor — aparece como destino de outputs (ex: tasks.md → work items).

---

## 3. Workflow por fase

### Legenda

- 🤖 Agente executa / propõe / gera rascunho
- 👤 Humano decide / valida / assina
- 🔒 Gate obrigatório — bloqueia avanço para próxima fase

### Tabela de workflow

| Fase | Papel | Atividade | Ferramenta | Entregável | Gate |
|---|---|---|---|---|---|
| **Spec** | PS | Escreve `requirements.md` por módulo: funcional, personas, exclusões, critérios de negócio | 🤖 Claude Cowork + Claude Design (wireframes) | `specs/[módulo]/requirements.md` | → G1a |
| **Spec** | QA | Adiciona acceptance criteria em `requirements.md` em paralelo: cenários pass/fail, edge cases, critério para docs contraditórios, golden queries | 🤖 Claude Cowork | `requirements.md` (seção AC) | → G1a.1 |
| **Spec** | PS | 🔒 Valida completude dos requirements | 👤 Revisão manual | — | **G1a** |
| **Spec** | QA | 🔒 Valida cobertura dos acceptance criteria | 👤 Revisão manual | — | **G1a.1** |
| **Spec** | DM | 🔒 Valida alinhamento estratégico e riscos | 👤 Claude Cowork como apoio | — | **G1b** |
| **Spec** | TL | 🔒 Valida viabilidade técnica da spec completa (requirements + AC) com harness | 👤 Copilot + Harness (ADRs, skills/) | — | **G1c** |
| **Plan** | TL | Escreve `plan.md`: decomposição técnica, componentes, dependências, estimativa | 🤖 Copilot + Harness | `specs/[módulo]/plan.md` | → G2 |
| **Plan** | PS | Revisa `plan.md` contra requirements.md | 👤 Copilot + Harness | — | → G2 |
| **Plan** | TL | 🔒 Aprova `plan.md` final | 👤 Revisão manual | — | **G2** |
| **Tasks** | Dev Sênior | Gera `tasks.md` a partir de `plan.md` com Copilot | 🤖 Copilot + Harness | `specs/[módulo]/tasks.md` | → G3 |
| **Tasks** | TL | 🔒 Aprova `tasks.md`: granularidade, completude, sequência | 👤 Copilot + Harness | — | **G3** |
| **Code** | Dev Pleno / Sênior | Implementa tasks guiado pelas `skills/` do harness | 🤖 Copilot + `skills/foundation/` + `skills/domain/` | Código em branch de feature | → G4 |
| **Code** | TL | 🔒 Code review no PR: conformidade com AGENTS.md, skills/, ADRs | 👤 Copilot + Harness | PR aprovado | **G4** |
| **Test** | QA | Executa acceptance criteria + testes automatizados (`tests/integration/`, `tests/e2e/`) | 🤖 Claude Cowork (análise) + Copilot (testes, se licenciado) | Relatório de teste | → G5 |
| **Test** | QA | 🔒 Valida que todos os AC passaram e testes automatizados estão verdes | 👤 Revisão manual | — | **G5** |
| **Review** | PS | 🔒 Valida funcionalmente: entrega cobre os requirements? | 👤 Claude Cowork | — | **G5** (complementar) |
| **Review** | DM | 🔒 Aprova fechamento da entrega: métricas, riscos, rastreabilidade | 👤 Claude Cowork | — | **G6** |

---

## 4. Validation Gates — detalhamento operacional

### G1a — Spec: Revisão pelo Product Specialist

**Responsável:** Product Specialist
**Timebox:** 1 dia útil por módulo
**Pré-condição:** `requirements.md` escrito e AC adicionados pelo QA

**O que verifica:**

- [ ] Todos os 5 módulos têm requirements.md: `pipeline-ingestao`, `query-endpoint`, `feedback-api`, `teams-bot`, `painel-web`
- [ ] Cada requirement tem: ID único, descrição funcional, persona afetada, critério de negócio mensurável
- [ ] Exclusões explícitas documentadas (o que o assistente NÃO faz — ex: não responde sobre fora da base indexada)
- [ ] Sem ambiguidade em termos críticos (ex: "resposta adequada" sem definição = BLOQUEANTE)
- [ ] Integração com Teams e painel web coberta nos módulos correspondentes

**Se reprovar — formato de gap:**

```
GAP [nº]: [descrição do item faltante ou ambíguo]
Tipo: BLOQUEANTE | NÃO-BLOQUEANTE | GRANULARIDADE
Ação: [o que PS precisa fazer] | Responsável: [nome] | Prazo: [data]
```

Devolve para PS com lista de gaps. PS corrige e reabre G1a. Não avança para G1a.1 com gaps `BLOQUEANTE` abertos.

---

### G1a.1 — Spec: Revisão dos Acceptance Criteria pelo QA

**Responsável:** QA
**Timebox:** 1 dia útil por módulo (em paralelo com G1a)
**Pré-condição:** requirements.md completo com seção de AC

**O que verifica:**

- [ ] Cada requirement tem pelo menos 1 cenário pass e 1 cenário fail explícitos e mensuráveis
- [ ] AC para documentos contraditórios: "quando chunks de documentos com datas de vigência distintas aparecem no top-5, o assistente prioriza o de maior data e indica a contradição na resposta"
- [ ] AC para ausência de resposta: "quando nenhum chunk relevante é recuperado, o assistente retorna mensagem padrão de não-encontrado sem gerar conteúdo inventado"
- [ ] Golden queries definidas em `prompts/eval/golden-queries.json` cobrindo os casos críticos de cada módulo
- [ ] Nenhum AC usa linguagem subjetiva sem métrica

**Categorias de AC inválido:**

- `INVENTADO` — critério que não tem base nos requirements
- `SUBJETIVO` — critério sem métrica (ex: "rápido", "relevante", "de qualidade")
- `INCOMPLETO` — definiu o cenário pass mas não o fail (ou vice-versa)

**Se reprovar:**

Devolve para PS + QA com gap por categoria. Se qualquer AC crítico estiver como `BLOQUEANTE`: G1c não abre até resolução. TL é notificado do bloqueio.

---

### G1b — Spec: Revisão pelo Delivery Manager

**Responsável:** Delivery Manager
**Timebox:** 4h por módulo
**Pré-condição:** G1a e G1a.1 aprovados

**O que verifica:**

- [ ] Escopo está dentro do acordado com NovaTech — sem escopo adicionado sem validação (ex: funcionalidade nova não prevista no kickoff)
- [ ] Estimativa implícita no requirements é compatível com o prazo contratado
- [ ] Os 12 docs contraditórios têm AC explícito no G1a.1 — risco do cenário 1 mitigado
- [ ] Nenhum requirement expõe dados sensíveis da NovaTech sem política de segurança definida
- [ ] ADRs referenciados no requirements existem em `docs/adr/` (sem referência fantasma)

**Se reprovar:**

- Escopo expandido → DM convoca PS + NovaTech para decisão explícita em 48h. Resultado documentado em novo ADR antes de liberar G1c.
- Risco não mitigado → DM abre item no registro de riscos (Máquina de Gestão) antes de liberar G1c.

---

### G1c — Spec: Revisão pelo Tech Lead (Viabilidade Técnica)

**Responsável:** Tech Lead
**Timebox:** 1 dia útil por módulo
**Pré-condição:** G1a, G1a.1, G1b todos aprovados — spec completa disponível no repo

**O que verifica (com harness ativo na IDE via MCP):**

- [ ] Spec é tecnicamente implementável com a stack definida: TypeScript, Azure Functions, React, Bicep
- [ ] Nenhum requirement contradiz ADR-0001 a ADR-0004 — verificado contra `docs/adr/`
- [ ] Context budget de ~12K tokens por interação respeitado pelos requirements de resposta (ADR-0002)
- [ ] Requirements de chunking cobrem o problema de tabelas identificado no protótipo (ADR-0004)
- [ ] Skills em `skills/domain/` cobrem os padrões necessários para implementação; se não, TL cria skill antes de abrir plan.md

**Se reprovar — protocolo por categoria:**

```
CONTRADIZ_ADR: cria novo ADR documentando decisão revisada, ou devolve spec. Não improvisa.
TECNICAMENTE_INVIÁVEL: convoca PS + Dev Sênior em 24h para alternativa. Documenta decisão em ADR.
SKILL_FALTANDO: TL cria skill em skills/domain/ antes de abrir plan.md (bloqueante — plan.md só começa com skill criada).
```

---

### G2 — Plan: Aprovação do plano técnico

**Responsável:** Tech Lead (com revisão do Product Specialist)
**Timebox:** 1 dia útil
**Pré-condição:** `plan.md` escrito pelo TL a partir da spec aprovada em G1c

**O que verifica:**

- [ ] Decomposição em componentes alinhada com a arquitetura dos 4 componentes do cenário 1: pipeline de ingestão, API do assistente, bot Teams, painel web
- [ ] Dependências entre módulos explicitadas (ex: `query-endpoint` depende de `pipeline-ingestao` estar operacional)
- [ ] Estimativa por componente presente e justificada (referência: PERT do cenário 1)
- [ ] PS confirma que o plano cobre todos os requirements.md sem lacunas

**Se reprovar:**

PS devolve com lista de requirements não cobertos pelo plano. TL revisa plan.md em 1 dia útil. DM acompanha se ciclo de revisão ultrapassa 2 rodadas.

---

### G3 — Tasks: Aprovação pelo Tech Lead

**Responsável:** Tech Lead
**Timebox:** 4h por módulo
**Pré-condição:** `tasks.md` gerado pelo Dev Sênior com Copilot a partir de `plan.md`

**O que verifica:**

- [ ] Granularidade: cada task executável em 1 turno de Copilot — sem tasks de "implementar módulo inteiro"
- [ ] Sequência respeita dependências definidas em plan.md
- [ ] Nenhuma task viola guardrails do AGENTS.md (TL verifica com harness)
- [ ] Tasks de teste automatizado presentes para cada componente com lógica de negócio
- [ ] Tasks registradas no Azure DevOps como work items vinculados ao módulo correspondente

**Se reprovar:**

TL devolve tasks com anotação de `GRANULARIDADE`, `DEPENDÊNCIA` ou `GUARDRAIL`. Dev Sênior corrige antes de abrir sprint. TL não aprova tasks em lote sem revisão por módulo.

---

### G4 — Code: Code Review via PR

**Responsável:** Tech Lead
**Timebox:** 1 dia útil por PR
**Pré-condição:** PR aberto, CI verde (lint + build)

**O que verifica:**

- [ ] Código segue `skills/foundation/typescript-conventions.md`
- [ ] Error handling conforme `skills/foundation/error-handling.md`
- [ ] Integração com Azure AI Search e Azure OpenAI conforme `skills/domain/azure-ai-search-integration.md` e `skills/domain/azure-functions-endpoint.md`
- [ ] Testes unitários cobrem os caminhos críticos — sem mock de banco de dados (integração real nos testes de integração, conforme convenção do cenário 1)
- [ ] Nenhuma chamada ao LLM sem validação determinística do output via `src/services/response-validator.ts`

**Se reprovar — categorias de comentário no PR:**

```
QUALITY: código que funciona mas não segue padrão da skill
PATTERN: viola padrão de arquitetura definido em ADR ou skill
SECURITY: expõe dado, ignora validação, hardcode de credencial
TEST: cobertura insuficiente ou mock indevido de componente real
```

Dev corrige e reabre o PR. Máximo 2 ciclos de revisão antes de escalar para DM — se ultrapassar, há problema de skill/padrão não documentado que precisa ser resolvido antes de continuar.

---

### G5 — Test: Validação pelo QA

**Responsável:** QA
**Timebox:** 2 dias úteis por módulo
**Pré-condição:** build verde em CI, código em branch de staging, `tests/unit/` e `tests/integration/` com status verde

**O que verifica:**

- [ ] 100% dos acceptance criteria passados — os mesmos definidos em G1a.1
- [ ] Testes automatizados verdes: `tests/unit/`, `tests/integration/`
- [ ] Golden queries de `prompts/eval/golden-queries.json` respondem dentro do critério esperado
- [ ] Cenário de contradição: os 12 documentos conflitantes respondidos conforme AC (prioridade por data de vigência + indicação de contradição)
- [ ] Cenário de ausência: sistema retorna mensagem padrão sem alucinação

**Se reprovar — formato de bug:**

```
AC FALHOU: [ID do acceptance criteria]
Input utilizado: [query ou dado de entrada]
Output obtido: [resposta do sistema]
Output esperado: [resposta conforme AC]
Severidade: BLOQUEANTE | DEGRADAÇÃO | COSMÉTICO
```

Dev Sênior triages em 24h. QA reabre gate após fix confirmado. PS valida funcionalmente em paralelo antes de G6.

---

### G6 — Review: Aprovação final pelo Delivery Manager

**Responsável:** Delivery Manager
**Timebox:** 4h
**Pré-condição:** G5 aprovado por QA e PS confirmou validação funcional

**O que verifica:**

- [ ] Todos os gates anteriores (G1a a G5) foram assinados e rastreáveis no repo/registro
- [ ] Métricas do one-pager são cobráveis: < 2 min de busca por chamado, 80% de respostas com fonte correta, 70% de adoção em 30 dias
- [ ] Riscos abertos no registro estão mitigados ou com plano de contingência documentado
- [ ] ADRs atualizados com decisões tomadas durante o desenvolvimento desta entrega
- [ ] AGENTS.md reflete o estado atual do projeto (guardrails, skills disponíveis, boundary)

**Se reprovar:**

DM abre item no registro de riscos e convoca retrospectiva com o time antes de liberar para revisão do cliente. Entrega não avança sem ADRs e AGENTS.md atualizados.

---

## 5. Riscos e oportunidades identificados

### Riscos

| ID | Risco | Prob | Impacto | Mitigação |
|---|---|---|---|---|
| R1 | TL usa ferramentas externas ao harness para decisões arquiteturais sem atualizar ADRs — harness desincroniza | Média | Alto — agentes operam com contexto incorreto | P8 obrigatória: decisão não no repo não existe. DM verifica sincronia do harness em G1b e G6. |
| R2 | 12 documentos contraditórios sem resolução do Compliance NovaTech bloqueiam AC de edge case | Alta | Médio — comportamento em borda indefinido até resolução | G1a.1 exige AC explícito para contradições antes de plan.md. DM escalona com NovaTech se AC não puder ser escrito. |
| R3 | QA sem licença GitHub Copilot — gap de ferramental para criação de testes automatizados no IDE | Média | Médio — qualidade de cobertura de testes cai; criação manual de scripts é mais lenta | Negociar licença Copilot para QA (ver O1). Fallback imediato: QA usa Claude Cowork para geração de scripts de teste fora do IDE. |
| R4 | `skills/` ou AGENTS.md divergem da implementação real após várias iterações de código | Média | Alto — Copilot passa a gerar código com padrões desatualizados | G4 verifica conformidade com `skills/`. TL responsável por atualizar harness antes de aprovar PR. |
| R5 | Acceptance criteria subjetivos passam G1a.1 sem detecção e só falham em G5 | Baixa | Médio — retrabalho tardio e custoso | Categorias `INVENTADO`, `SUBJETIVO`, `INCOMPLETO` no checklist de G1a.1 com definição explícita. |
| R6 | Context budget de ~12K tokens insuficiente para módulos complexos (ex: `painel-web` com múltiplos componentes React em uma única spec) | Baixa | Médio — TL precisa repartir spec em sub-specs antes de plan.md | G1c verifica viabilidade de budget por módulo. TL decompõe se necessário antes de abrir plan.md. |

### Oportunidades

| ID | Oportunidade | Quem aciona | Potencial |
|---|---|---|---|
| O1 | Negociar licença GitHub Copilot para QA — permite geração de testes automatizados assistida por IA diretamente no IDE, reduz tempo de criação de test suite | DM com NovaTech | Cobertura de testes maior; QA mais alinhado ao ritmo do Dev |
| O2 | Skills do projeto (`skills/domain/`, `skills/artifact/`) reaproveitáveis em futuros projetos RAG da DB1 | TL documenta; DM formaliza com gestão DGS | Aceleração em projetos similares; base de padrão DB1 para Azure AI |
| O3 | Golden queries (`prompts/eval/`) como base para demonstração objetiva ao cliente NovaTech — evidence-based delivery | PS + QA | Diferencial competitivo: qualidade demonstrada com dados, não com discurso |
| O4 | AGENTS.md como artefato de onboarding — novos membros chegam com contexto total via harness, sem depender de repasse verbal | TL cuida, DM garante atualização | Redução de ramping time; consistência de padrões independente de rotatividade |

---

## 6. Histórico das interações — Cenário 2, Exercício 2.1

Este registro documenta as principais decisões e iterações que moldaram o conteúdo deste documento.

---

### Iteração 1 — Levantamento inicial do workflow

**Questão de partida:** Como o time NovaTech opera no modelo AI First? Quais ferramentas por papel, em qual fase?

**Decisão inicial:** Tabela com ferramentas por papel e workflow por fase com gates.

**Problema identificado:** Claude Chat atribuído incorretamente a DM, PS e QA. Esses papéis têm acesso ao Claude Cowork, que inclui file system e workspace — capacidade superior ao Claude Chat.

**Correção aplicada:** DM, PS, QA → Claude Cowork em todas as fases. TL e Devs → GitHub Copilot como ferramenta principal.

---

### Iteração 2 — Remoção do Azure DevOps da tabela de IA

**Questão levantada:** Azure DevOps estava aparecendo como ferramenta de IA no workflow.

**Análise:** Azure DevOps é ferramenta de processo (boards, tracking de work items). Não executa, não propõe, não gera conteúdo. Misturá-lo com ferramentas de IA gera expectativas erradas.

**Decisão:** Azure DevOps movido para nota de disclaimer. Aparece no workflow como destino de outputs (tasks.md → work items), não como agente.

---

### Iteração 3 — Granularidade dos Validation Gates

**Problema identificado:** Gate Spec→Plan tinha DM + PS + TL como aprovadores conjuntos, sem responsável único e sem perspectiva diferenciada. Aprovação em conjunto sem critério individual é aprovação sem responsabilidade.

**Análise com /par-tecnico-dm e /especialista-ia-dgs:** Gates genéricos com múltiplos aprovadores são pontos de difusão de responsabilidade — ninguém reprova porque "alguém vai aprovar depois".

**Decisão:** Quebrar em 3 gates independentes:

- G1a → PS: completude e coerência dos requirements (perspectiva de produto)
- G1b → DM: alinhamento estratégico e riscos de escopo (perspectiva de entrega)
- G1c → TL: viabilidade técnica com harness ativo (perspectiva técnica)

**Detalhe operacional adicionado:** "O que verifica" com checklist itemizado e "Se reprovar" com formatos de gap explícitos e categorias de rejeição (`BLOQUEANTE`, `NÃO-BLOQUEANTE`, `GRANULARIDADE`, `INVENTADO`, `SUBJETIVO`, `INCOMPLETO`).

---

### Iteração 4 — Harness como premissa central e impacto no TL

**Premissa formalizada (P1 e P8):** Todo o contexto do projeto vive no repositório e é acessado via MCP (filesystem, git, memory). O harness é a fonte única de verdade para agentes.

**Estrutura de referência:** Anexo C — repositório `novatech-assistant` com AGENTS.md, specs/ (SDD), skills/ (Foundation → Domain → Artifact), docs/adr/, prompts/, .mcp/mcp.json.

**Questão levantada:** Com harness completo no IDE, faz sentido o TL usar Claude Chat?

**Análise:** Claude Chat para TL implica copiar contexto manualmente para fora do harness. Qualquer decisão tomada no Chat que não seja documentada de volta no repo cria divergência silenciosa — o harness fica desatualizado e o Copilot passa a gerar código com premissas antigas.

**Decisão:** TL sai do Claude Chat em todas as fases. Ferramenta principal: GitHub Copilot com harness ativo via MCP. Claude Chat removido do workflow do TL.

**Risco registrado:** R1 — harness desincronizado por uso de ferramentas externas sem atualização do repo.

---

### Iteração 5 — QA na fase de Spec e Acceptance Criteria

**Questão levantada:** QA só entrava no workflow a partir de Tasks/Test. Isso é tarde demais para um projeto RAG com comportamento probabilístico.

**Análise:** AC escritos após plan.md são critérios que o Dev não viu ao estimar. Em RAG, "funciona" não é critério — o comportamento esperado precisa ser especificado antes do código. Os 12 documentos contraditórios são o caso mais crítico: sem AC explícito escrito antes de qualquer código, o comportamento em borda permanece indefinido.

**Decisão:**
- QA entra na fase Spec em paralelo com PS
- Entregável: acceptance criteria em `requirements.md` (cenários pass/fail, edge cases, critério para 12 docs contraditórios, golden queries em `prompts/eval/golden-queries.json`)
- Gate G1a.1 adicionado: QA valida cobertura de AC antes de G1c
- G1c agora valida spec completa (requirements + AC) — TL não abre plan.md sem AC validados

---

### Iteração 6 — Risco de tooling do QA e oportunidade Copilot

**Questão levantada:** QA sem GitHub Copilot pode ser gap para criação de testes automatizados com qualidade e velocidade.

**Contexto:** Testes automatizados são especialmente críticos neste projeto — RAG com dados probabilísticos requer cobertura de integração real, não apenas mocks. QA precisa criar e manter `tests/integration/` e `tests/e2e/`.

**Decisão:**
- Registrado como R3 (risco de tooling)
- Oportunidade O1: DM negocia licença Copilot para QA com NovaTech
- Fallback: QA usa Claude Cowork para geração de scripts de teste fora do IDE até resolução da licença

---

*Elaborado com apoio do Manager Assistant — DGS AI First Trail*
*[RASCUNHO — revisar antes de usar como entrega oficial]*