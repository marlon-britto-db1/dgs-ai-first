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

#### Exercício 2.2 — Governança de specs no modelo SDD

**Projeto:** NovaTech Assistant — Assistente RAG de documentação interna
**Fase:** Cenário 2 — Estruturação pré-desenvolvimento
**Data:** 2026-06-10
**Elaborado por:** Delivery Manager (com apoio de Manager Assistant — DGS AI First Trail)

---

## Identificação do exercício

Este documento define como specs são criadas, aprovadas, versionadas e rastreadas no projeto NovaTech usando Spec Driven Development. Specs não são documentos passivos — são contratos executáveis que governam o que agentes e humanos constroem. Uma spec aprovada tem o mesmo peso de um acordo formal entre papéis.

O documento está organizado em três entregas:
- **Entrega 1** — Governança de specs
- **Entrega 2** — Board de tracking
- **Entrega 3** — Processo de change management

---

# Entrega 1 — Documento de Governança de Specs

---

## 1. Papéis e responsabilidades

### Quem cria e quem aprova

| Artefato | Quem cria | Quem revisa | Gates de aprovação |
|---|---|---|---|
| `requirements.md` | Product Specialist | QA (acceptance criteria em paralelo) | G1a (PS) → G1a.1 (QA) → G1b (DM) → G1c (TL) |
| `plan.md` | Tech Lead | Product Specialist | G2: TL + PS + DM + QA |
| `tasks.md` | Dev Sênior (com Copilot) | Tech Lead + QA | G3: TL + QA |

Referência de gates: Exercício 2.1 — Validation Gates G1a a G6.

### O que cada papel verifica por artefato

| Papel | requirements.md | plan.md | tasks.md |
|---|---|---|---|
| Product Specialist | Completude funcional, personas, exclusões | Plano cobre todos os requirements? | — |
| QA | Acceptance criteria: cenários pass/fail, edge cases, golden queries | Testabilidade da arquitetura: componentes com interfaces claras, sem acoplamento que inviabilize mocks de integração | Tasks de teste presentes, sequenciadas corretamente e com esforço realista |
| DM | Alinhamento estratégico, riscos de escopo, compatibilidade com prazo | Estimativas compatíveis com compromisso de entrega | — |
| TL | Viabilidade técnica, conformidade com ADRs | Decomposição técnica correta, dependências mapeadas | Granularidade, sequência, conformidade com AGENTS.md |

---

## 2. Nomenclatura e localização

### Estrutura de diretório (conforme Anexo C)

```
specs/
├── pipeline-ingestao/
│   ├── requirements.md
│   ├── plan.md
│   ├── tasks.md
│   └── changelog.md          ← criado no primeiro RFC
├── query-endpoint/
│   ├── requirements.md
│   ├── plan.md
│   ├── tasks.md
│   └── changelog.md
├── feedback-api/
│   ├── ...
├── teams-bot/
│   ├── ...
└── painel-web/
    ├── ...
```

### Regras de nomenclatura

- Nomes de arquivo fixos: `requirements.md`, `plan.md`, `tasks.md` — sem data, sem versão no nome. A versão vive no cabeçalho e no histórico Git.
- Slugs de módulo imutáveis após criação — renomear um diretório quebra referências no harness e invalida contexto de agentes.
- Nenhuma spec fora de `specs/[módulo]/` — se surgir necessidade de sub-componente, cria-se subpasta dentro do módulo com aprovação do TL.
- `changelog.md` criado no momento do primeiro RFC aprovado, não antes.

---

## 3. Cabeçalho de versionamento

Obrigatório em toda spec (`requirements.md`, `plan.md`, `tasks.md`). Deve ser o primeiro bloco do arquivo — antes de qualquer conteúdo.

```yaml
---
módulo: [slug do módulo — ex: pipeline-ingestao]
artefato: requirements | plan | tasks
versão: 1.0
status: Rascunho | Em Revisão | Aprovada | Em Implementação | Validada
autor: [nome]
data-criação: AAAA-MM-DD
última-alteração: AAAA-MM-DD
resumo-alteração: [uma linha — ex: "criação inicial" ou "RFC-2026-003 aprovado: AC de contradição revisado"]
aprovado-por: [nome] | [data]  ← preencher somente após gate formal
---
```

### Regras do cabeçalho

- `versão` incrementa `+0.1` para clarificações (sem impacto em contrato) e `+1.0` para mudanças de contrato via RFC aprovado.
- Em caso de dúvida sobre se é `+0.1` ou `+1.0`, o TL decide em até 4h — decisão registrada no commit.
- `status` deve estar sempre sincronizado com o board de tracking (Entrega 2). Divergência entre cabeçalho e board é sinalizada pelo DM.
- `aprovado-por` nunca preenchido antecipadamente — somente após o último gate do tipo ter passado.
- O cabeçalho é legível por agentes via MCP filesystem e alimenta o contexto operacional do Copilot. É contrato de máquina, não apenas documentação humana.

---

## 4. Ciclo de vida de uma spec

```
Rascunho → Em Revisão → Aprovada → Em Implementação → Validada
```

| Status | Significado | Quem transiciona | Condição de entrada | Timebox |
|---|---|---|---|---|
| **Rascunho** | Sendo escrito, não está pronto para revisão | Autor | — | Sem limite, mas DM acompanha evolução semanalmente |
| **Em Revisão** | Pronto para gates — conteúdo mínimo presente | Autor | Cabeçalho completo + conteúdo mínimo (ver abaixo) | — |
| **Aprovada** | Todos os gates do tipo passaram | Último aprovador do gate | Nenhum gap BLOQUEANTE aberto | Gate tem timebox definido no Exercício 2.1 |
| **Em Implementação** | Dev iniciou execução | TL (ao abrir sprint) | `tasks.md` aprovada em G3 | — |
| **Validada** | QA confirmou que implementação atende a spec | QA (G5) | 100% dos AC passados, testes verdes | — |

### Conteúdo mínimo para transição Rascunho → Em Revisão

Uma spec só pode ser marcada como "Em Revisão" quando atender ao mínimo abaixo. Sem isso, o gate é recusado na abertura — antes de qualquer revisão de conteúdo.

| Artefato | Conteúdo mínimo obrigatório |
|---|---|
| `requirements.md` | Cabeçalho completo + ao menos 3 requirements com ID, descrição e critério de negócio + seção de exclusões preenchida |
| `plan.md` | Cabeçalho completo + decomposição de todos os componentes do módulo + dependências entre componentes listadas |
| `tasks.md` | Cabeçalho completo + tasks cobrindo 100% dos componentes do plan.md + ao menos 1 task de teste por componente de negócio |

### Regra crítica de implementação

Uma spec em status `Em Implementação` não pode ser editada diretamente sem RFC aprovado. Qualquer commit que altere o conteúdo funcional de uma spec nesse status sem RFC associado é uma violação de governança — DM é notificado e o commit pode ser revertido a critério do TL.

---

## 5. Rastreabilidade

Cada spec conecta-se aos seguintes artefatos do harness:

| Conexão | Onde | Como referenciar |
|---|---|---|
| ADRs | `docs/adr/` | requirements.md menciona o ADR pelo nome no campo de critério que ele embasou (ex: "contexto limitado a ~12K tokens — ver ADR-0002") |
| Acceptance Criteria | Seção dedicada em `requirements.md` | QA referencia os IDs de AC nos scripts de teste em `tests/` |
| Golden queries | `prompts/eval/golden-queries.json` | requirements.md e changelog.md citam os IDs das queries afetadas por mudanças |
| Changelog de mudanças | `specs/[módulo]/changelog.md` | Todo RFC aprovado é registrado aqui — é o histórico auditável do módulo |
| Work items | Azure DevOps | tasks.md pode incluir IDs de work items criados a partir das tasks — vínculo bidirecional para rastreamento de processo |

---

# Entrega 2 — Board de Tracking de Specs

---

## Legenda de status

| Status | Significado |
|---|---|
| 🟡 Rascunho | Em elaboração |
| 🔵 Em Revisão | Aguardando gates |
| 🟢 Aprovada | Todos os gates passados |
| 🟠 Em Implementação | Dev executando |
| ✅ Validada | QA confirmou |
| ⬜ Bloqueada | Dependência não resolvida — não pode avançar |

---

## Board

| Módulo | Artefato | Status | Responsável | Versão | Data | Gate pendente | Solicitante | Aprovado por | Última alteração |
|---|---|---|---|---|---|---|---|---|---|
| pipeline-ingestao | requirements | 🟡 Rascunho | PS | 0.1 | — | G1a | — | — | Criação inicial |
| pipeline-ingestao | plan | ⬜ Bloqueada | TL | — | — | Dep: requirements Aprovada | — | — | — |
| pipeline-ingestao | tasks | ⬜ Bloqueada | Dev Sênior | — | — | Dep: plan Aprovada | — | — | — |
| query-endpoint | requirements | 🟡 Rascunho | PS | 0.1 | — | G1a | — | — | Criação inicial |
| query-endpoint | plan | ⬜ Bloqueada | TL | — | — | Dep: requirements Aprovada | — | — | — |
| query-endpoint | tasks | ⬜ Bloqueada | Dev Sênior | — | — | Dep: plan Aprovada | — | — | — |
| feedback-api | requirements | 🟡 Rascunho | PS | 0.1 | — | G1a | — | — | Criação inicial |
| feedback-api | plan | ⬜ Bloqueada | TL | — | — | Dep: requirements Aprovada | — | — | — |
| feedback-api | tasks | ⬜ Bloqueada | Dev Sênior | — | — | Dep: plan Aprovada | — | — | — |
| teams-bot | requirements | 🟡 Rascunho | PS | 0.1 | — | G1a | — | — | Criação inicial |
| teams-bot | plan | ⬜ Bloqueada | TL | — | — | Dep: requirements Aprovada | — | — | — |
| teams-bot | tasks | ⬜ Bloqueada | Dev Sênior | — | — | Dep: plan Aprovada | — | — | — |
| painel-web | requirements | 🟡 Rascunho | PS | 0.1 | — | G1a | — | — | Criação inicial |
| painel-web | plan | ⬜ Bloqueada | TL | — | — | Dep: requirements Aprovada | — | — | — |
| painel-web | tasks | ⬜ Bloqueada | Dev Sênior | — | — | Dep: plan Aprovada | — | — | — |

---

## Nota de uso do board

- **Gate pendente vs. Dependência:** "Gate" é uma aprovação humana deliberada. "Dep:" é uma dependência técnica — o artefato não pode nem começar enquanto o predecessor não estiver Aprovado. São conceitos distintos propositalmente.
- **Solicitante e Aprovado por** ficam vazios até que a spec entre em revisão ou sofra um RFC. Para specs em Rascunho, o traço é esperado.
- **Este board é visão de status pontual.** O histórico completo de cada spec vive no `changelog.md` do módulo e no `git log`. O board não substitui o changelog.
- **Atualização do board:** responsabilidade do autor do artefato ao mudar de status. DM verifica consistência com os cabeçalhos de spec na weekly de acompanhamento.

---

# Entrega 3 — Processo de Change Management

---

## 1. Definição de mudança de contrato

É mudança de contrato qualquer alteração que afete:

- **(a)** o que o Dev precisa construir,
- **(b)** o que o QA precisa validar, ou
- **(c)** o que o cliente vai ver ou medir.

**Não é mudança de contrato:** correção de typo, ajuste de formatação, clarificação de frase sem alterar sentido funcional. Essas edições podem ser feitas diretamente no arquivo com commit descritivo e sem RFC.

**Zona cinzenta:** se houver dúvida se é contrato ou clarificação, o critério de desempate é o TL. TL decide em até 4h. A decisão é registrada no commit — não verbalmente.

---

## 2. RFC — Request for Change

### Quando abrir

Um RFC deve ser aberto **antes** de qualquer edição em spec com status `Em Implementação` ou `Aprovada`. O RFC é o gatilho do processo — sem ele, não há trilha, não há gate, não há aprovação válida.

### Formato obrigatório

Registrado via append em `specs/[módulo]/changelog.md`:

```markdown
## RFC-[AAAA]-[NNN] — AAAA-MM-DD

**Módulo:** [slug]
**Artefato alterado:** requirements | plan | tasks
**Tipo:** mudança de contrato
**Solicitante:** [nome] | [papel]
**Causa:** descoberta técnica | pedido de cliente | erro de spec | mudança de negócio
**O que muda:** [descrição objetiva em até 3 linhas]
**Downstream afetado:** [ ] plan.md  [ ] tasks.md  [ ] AC/QA  [ ] ADR  [ ] golden queries
**Status RFC:** Aberto | Aprovado | Rejeitado
**Aprovado por:** [nome] | [data]
**Versão resultante:** [ex: 2.0]
```

### Numeração

Sequência **global do projeto** — não por módulo. Formato: `RFC-[AAAA]-[NNN]`.
Exemplos: `RFC-2026-001`, `RFC-2026-002`.
Mantida em `specs/rfc-index.md` com uma linha por RFC: número, módulo, data, status.

---

## 3. Trilha de aprovação — curta e proporcional

A trilha cascateia somente até onde a mudança alcança. Gates podem ser executados em paralelo quando os aprovadores não têm dependência entre si.

| Artefato alterado | Gates obrigatórios | Timebox total |
|---|---|---|
| `requirements.md` — funcional, sem impacto em AC | G1b (DM) + G1c (TL) | 1 dia útil |
| `requirements.md` — muda ou adiciona AC | G1a.1 (QA) + G1b (DM) + G1c (TL) | 2 dias úteis |
| `plan.md` | G2: TL + PS + **DM** + **QA** | 2 dias úteis |
| `tasks.md` | G3: TL + **QA** | 4h |

### Execução paralela

DM e TL podem revisar o mesmo RFC simultaneamente. O gate fecha quando **todos** os aprovadores do tipo assinaram. A assinatura é o commit de aprovação no `changelog.md` com o nome do aprovador e a data.

### Desempate em divergência

Se aprovadores de um mesmo gate divergem:

- Questão de **escopo ou prazo** → DM tem voto de minerva
- Questão **técnica** → TL tem voto de minerva
- Questão que cruza escopo e técnica → reunião de 30 minutos com DM + TL obrigatória antes de fechar o gate. Resultado documentado no RFC.

---

## 4. Cascata de impacto downstream

Ao preencher o RFC, o campo **Downstream afetado** é obrigatório. O solicitante mapeia o impacto antes de abrir a trilha — não depois.

| Artefato downstream | Ação obrigatória antes de retomar implementação |
|---|---|
| `plan.md` já existente | TL revisa e atualiza versão do plan. Novo G2 parcial (apenas itens afetados). |
| `tasks.md` já existente | Dev Sênior re-avalia tasks afetadas com Copilot. TL revalida (G3 parcial). QA confirma tasks de teste. |
| Acceptance criteria | QA atualiza AC em `requirements.md`, re-executa golden queries afetadas. |
| ADR existente | TL cria novo ADR ou abre revisão do ADR afetado **antes** de fechar o RFC. |
| `prompts/eval/golden-queries.json` | QA atualiza queries e re-roda avaliação. Resultado registrado no RFC. |

### Regra de parada

Se o Dev já iniciou execução de uma task afetada pela mudança: **a task é pausada imediatamente**. Nenhuma task avança com spec em revisão ativa. O Dev registra o ponto de parada no work item do Azure DevOps antes de aguardar a aprovação do RFC.

---

## 5. O que não pode acontecer

Violações de governança de specs — qualquer ocorrência deve ser registrada pelo DM no Exercício 2.1 como risco ativo (R1):

- Spec `Em Implementação` editada diretamente sem RFC aberto
- RFC aprovado sem campo "Downstream afetado" preenchido
- Mudança de contrato classificada como clarificação para evitar RFC
- Gate fechado sem todos os aprovadores do tipo terem assinado
- `aprovado-por` preenchido no cabeçalho antes do gate formal

---

## 6. Histórico das interações — Exercício 2.2

### Iteração 1 — Triagem inicial

**Perguntas de triagem feitas antes do rascunho:**
1. Granularidade do board: por módulo (5 linhas) ou por artefato (15 linhas)?
2. Versionamento: Git apenas ou com cabeçalho interno no arquivo?
3. Gatilho de change management: qualquer mudança, mudança de contrato ou classificação por impacto?

**Decisões tomadas:**
- Board por artefato (15 linhas) — preserva granularidade SDD onde cada transição é checkpoint independente
- Cabeçalho interno obrigatório — o cabeçalho é contexto operacional para agentes, não apenas documentação; Git puro seria opaco para o harness
- Mudança de contrato + registro obrigatório — mais preciso que "qualquer mudança" (cria fricção desnecessária) e mais seguro que "só Major" (subjetividade sem critério)

### Iteração 2 — Avaliação GitHub Projects

**Proposta:** GitHub Projects + Issues como board visual automatizado ("plus")

**Problema identificado:** Repositório é local nesta fase — sem remoto, sem GitHub, sem Actions. GitHub Projects exige 5 dependências antes de funcionar: remote → org → Projects → Actions → automação.

**Decisão:** Descartado para esta fase. Incluída nota de "evolução futura" possível quando projeto migrar para remote. Risco de fragmentação de contexto identificado: status no Projects não alimenta o harness (Copilot não enxerga).

### Iteração 3 — Gaps nos rascunhos (crítica via /especialista-ia-dgs e /par-tecnico-dm)

**Gaps identificados e corrigidos:**

1. **DM fora do G2 (plan.md):** DM precisa aprovar o plan.md — é onde as estimativas são geradas. DM que não vê o plan aprova prazos sem base. Corrigido: DM adicionado ao G2.

2. **QA só em requirements e test:** QA precisa validar testabilidade no plan.md (arquitetura testável?) e presença de tasks de teste no tasks.md. Corrigido: QA adicionado a G2 e G3 com foco explícito por nível.

3. **Gate vs. Dependência misturados no board:** "Aguarda requirements" não é um gate — é uma dependência técnica. Distinção explicitada: coluna Gate pendente para aprovação humana, "Dep:" para bloqueio de pré-requisito.

4. **RFC numerado por módulo:** criaria colisão (RFC-001 de dois módulos diferentes). Corrigido: numeração global `RFC-AAAA-NNN` com índice em `specs/rfc-index.md`.

5. **Sem conteúdo mínimo definido:** spec poderia ser marcada "Em Revisão" incompleta, gerando ciclo de recusa sem critério. Corrigido: tabela de conteúdo mínimo por artefato.

6. **Sem regra de desempate para gates paralelos:** dois aprovadores divergindo em um gate não tinha protocolo. Corrigido: DM tem voto de minerva em questões de escopo/prazo; TL em questões técnicas; reunião de 30 minutos se ambas as dimensões estiverem em conflito.

---

*Elaborado com apoio do Manager Assistant — DGS AI First Trail*
*[RASCUNHO — revisar antes de usar como entrega oficial]*

#### Exercício 2.2 — Governança de specs no modelo SDD

**Projeto:** NovaTech Assistant — Assistente RAG de documentação interna
**Fase:** Cenário 2 — Estruturação pré-desenvolvimento
**Data:** 2026-06-10
**Elaborado por:** Delivery Manager (com apoio de Manager Assistant — DGS AI First Trail)

---

## Identificação do exercício

Este documento define como specs são criadas, aprovadas, versionadas e rastreadas no projeto NovaTech usando Spec Driven Development. Specs não são documentos passivos — são contratos executáveis que governam o que agentes e humanos constroem. Uma spec aprovada tem o mesmo peso de um acordo formal entre papéis.

O documento está organizado em três entregas:
- **Entrega 1** — Governança de specs
- **Entrega 2** — Board de tracking
- **Entrega 3** — Processo de change management

---

# Entrega 1 — Documento de Governança de Specs

---

## 1. Papéis e responsabilidades

### Quem cria e quem aprova

| Artefato | Quem cria | Quem revisa | Gates de aprovação |
|---|---|---|---|
| `requirements.md` | Product Specialist | QA (acceptance criteria em paralelo) | G1a (PS) → G1a.1 (QA) → G1b (DM) → G1c (TL) |
| `plan.md` | Tech Lead | Product Specialist | G2: TL + PS + DM + QA |
| `tasks.md` | Dev Sênior (com Copilot) | Tech Lead + QA | G3: TL + QA |

Referência de gates: Exercício 2.1 — Validation Gates G1a a G6.

### O que cada papel verifica por artefato

| Papel | requirements.md | plan.md | tasks.md |
|---|---|---|---|
| Product Specialist | Completude funcional, personas, exclusões | Plano cobre todos os requirements? | — |
| QA | Acceptance criteria: cenários pass/fail, edge cases, golden queries | Testabilidade da arquitetura: componentes com interfaces claras, sem acoplamento que inviabilize mocks de integração | Tasks de teste presentes, sequenciadas corretamente e com esforço realista |
| DM | Alinhamento estratégico, riscos de escopo, compatibilidade com prazo | Estimativas compatíveis com compromisso de entrega | — |
| TL | Viabilidade técnica, conformidade com ADRs | Decomposição técnica correta, dependências mapeadas | Granularidade, sequência, conformidade com AGENTS.md |

---

## 2. Nomenclatura e localização

### Estrutura de diretório (conforme Anexo C)

```
specs/
├── pipeline-ingestao/
│   ├── requirements.md
│   ├── plan.md
│   ├── tasks.md
│   └── changelog.md          ← criado no primeiro RFC
├── query-endpoint/
│   ├── requirements.md
│   ├── plan.md
│   ├── tasks.md
│   └── changelog.md
├── feedback-api/
│   ├── ...
├── teams-bot/
│   ├── ...
└── painel-web/
    ├── ...
```

### Regras de nomenclatura

- Nomes de arquivo fixos: `requirements.md`, `plan.md`, `tasks.md` — sem data, sem versão no nome. A versão vive no cabeçalho e no histórico Git.
- Slugs de módulo imutáveis após criação — renomear um diretório quebra referências no harness e invalida contexto de agentes.
- Nenhuma spec fora de `specs/[módulo]/` — se surgir necessidade de sub-componente, cria-se subpasta dentro do módulo com aprovação do TL.
- `changelog.md` criado no momento do primeiro RFC aprovado, não antes.

---

## 3. Cabeçalho de versionamento

Obrigatório em toda spec (`requirements.md`, `plan.md`, `tasks.md`). Deve ser o primeiro bloco do arquivo — antes de qualquer conteúdo.

```yaml
---
módulo: [slug do módulo — ex: pipeline-ingestao]
artefato: requirements | plan | tasks
versão: 1.0
status: Rascunho | Em Revisão | Aprovada | Em Implementação | Validada
autor: [nome]
data-criação: AAAA-MM-DD
última-alteração: AAAA-MM-DD
resumo-alteração: [uma linha — ex: "criação inicial" ou "RFC-2026-003 aprovado: AC de contradição revisado"]
aprovado-por: [nome] | [data]  ← preencher somente após gate formal
---
```

### Regras do cabeçalho

- `versão` incrementa `+0.1` para clarificações (sem impacto em contrato) e `+1.0` para mudanças de contrato via RFC aprovado.
- Em caso de dúvida sobre se é `+0.1` ou `+1.0`, o TL decide em até 4h — decisão registrada no commit.
- `status` deve estar sempre sincronizado com o board de tracking (Entrega 2). Divergência entre cabeçalho e board é sinalizada pelo DM.
- `aprovado-por` nunca preenchido antecipadamente — somente após o último gate do tipo ter passado.
- O cabeçalho é legível por agentes via MCP filesystem e alimenta o contexto operacional do Copilot. É contrato de máquina, não apenas documentação humana.

---

## 4. Ciclo de vida de uma spec

```
Rascunho → Em Revisão → Aprovada → Em Implementação → Validada
```

| Status | Significado | Quem transiciona | Condição de entrada | Timebox |
|---|---|---|---|---|
| **Rascunho** | Sendo escrito, não está pronto para revisão | Autor | — | Sem limite, mas DM acompanha evolução semanalmente |
| **Em Revisão** | Pronto para gates — conteúdo mínimo presente | Autor | Cabeçalho completo + conteúdo mínimo (ver abaixo) | — |
| **Aprovada** | Todos os gates do tipo passaram | Último aprovador do gate | Nenhum gap BLOQUEANTE aberto | Gate tem timebox definido no Exercício 2.1 |
| **Em Implementação** | Dev iniciou execução | TL (ao abrir sprint) | `tasks.md` aprovada em G3 | — |
| **Validada** | QA confirmou que implementação atende a spec | QA (G5) | 100% dos AC passados, testes verdes | — |

### Conteúdo mínimo para transição Rascunho → Em Revisão

Uma spec só pode ser marcada como "Em Revisão" quando atender ao mínimo abaixo. Sem isso, o gate é recusado na abertura — antes de qualquer revisão de conteúdo.

| Artefato | Conteúdo mínimo obrigatório |
|---|---|
| `requirements.md` | Cabeçalho completo + ao menos 3 requirements com ID, descrição e critério de negócio + seção de exclusões preenchida |
| `plan.md` | Cabeçalho completo + decomposição de todos os componentes do módulo + dependências entre componentes listadas |
| `tasks.md` | Cabeçalho completo + tasks cobrindo 100% dos componentes do plan.md + ao menos 1 task de teste por componente de negócio |

### Regra crítica de implementação

Uma spec em status `Em Implementação` não pode ser editada diretamente sem RFC aprovado. Qualquer commit que altere o conteúdo funcional de uma spec nesse status sem RFC associado é uma violação de governança — DM é notificado e o commit pode ser revertido a critério do TL.

---

## 5. Rastreabilidade

Cada spec conecta-se aos seguintes artefatos do harness:

| Conexão | Onde | Como referenciar |
|---|---|---|
| ADRs | `docs/adr/` | requirements.md menciona o ADR pelo nome no campo de critério que ele embasou (ex: "contexto limitado a ~12K tokens — ver ADR-0002") |
| Acceptance Criteria | Seção dedicada em `requirements.md` | QA referencia os IDs de AC nos scripts de teste em `tests/` |
| Golden queries | `prompts/eval/golden-queries.json` | requirements.md e changelog.md citam os IDs das queries afetadas por mudanças |
| Changelog de mudanças | `specs/[módulo]/changelog.md` | Todo RFC aprovado é registrado aqui — é o histórico auditável do módulo |
| Work items | Azure DevOps | tasks.md pode incluir IDs de work items criados a partir das tasks — vínculo bidirecional para rastreamento de processo |

---

# Entrega 2 — Board de Tracking de Specs

---

## Legenda de status

| Status | Significado |
|---|---|
| 🟡 Rascunho | Em elaboração |
| 🔵 Em Revisão | Aguardando gates |
| 🟢 Aprovada | Todos os gates passados |
| 🟠 Em Implementação | Dev executando |
| ✅ Validada | QA confirmou |
| ⬜ Bloqueada | Dependência não resolvida — não pode avançar |

---

## Board

| Módulo | Artefato | Status | Responsável | Versão | Data | Gate pendente | Solicitante | Aprovado por | Última alteração |
|---|---|---|---|---|---|---|---|---|---|
| pipeline-ingestao | requirements | 🟡 Rascunho | PS | 0.1 | — | G1a | — | — | Criação inicial |
| pipeline-ingestao | plan | ⬜ Bloqueada | TL | — | — | Dep: requirements Aprovada | — | — | — |
| pipeline-ingestao | tasks | ⬜ Bloqueada | Dev Sênior | — | — | Dep: plan Aprovada | — | — | — |
| query-endpoint | requirements | 🟡 Rascunho | PS | 0.1 | — | G1a | — | — | Criação inicial |
| query-endpoint | plan | ⬜ Bloqueada | TL | — | — | Dep: requirements Aprovada | — | — | — |
| query-endpoint | tasks | ⬜ Bloqueada | Dev Sênior | — | — | Dep: plan Aprovada | — | — | — |
| feedback-api | requirements | 🟡 Rascunho | PS | 0.1 | — | G1a | — | — | Criação inicial |
| feedback-api | plan | ⬜ Bloqueada | TL | — | — | Dep: requirements Aprovada | — | — | — |
| feedback-api | tasks | ⬜ Bloqueada | Dev Sênior | — | — | Dep: plan Aprovada | — | — | — |
| teams-bot | requirements | 🟡 Rascunho | PS | 0.1 | — | G1a | — | — | Criação inicial |
| teams-bot | plan | ⬜ Bloqueada | TL | — | — | Dep: requirements Aprovada | — | — | — |
| teams-bot | tasks | ⬜ Bloqueada | Dev Sênior | — | — | Dep: plan Aprovada | — | — | — |
| painel-web | requirements | 🟡 Rascunho | PS | 0.1 | — | G1a | — | — | Criação inicial |
| painel-web | plan | ⬜ Bloqueada | TL | — | — | Dep: requirements Aprovada | — | — | — |
| painel-web | tasks | ⬜ Bloqueada | Dev Sênior | — | — | Dep: plan Aprovada | — | — | — |

---

## Nota de uso do board

- **Gate pendente vs. Dependência:** "Gate" é uma aprovação humana deliberada. "Dep:" é uma dependência técnica — o artefato não pode nem começar enquanto o predecessor não estiver Aprovado. São conceitos distintos propositalmente.
- **Solicitante e Aprovado por** ficam vazios até que a spec entre em revisão ou sofra um RFC. Para specs em Rascunho, o traço é esperado.
- **Este board é visão de status pontual.** O histórico completo de cada spec vive no `changelog.md` do módulo e no `git log`. O board não substitui o changelog.
- **Atualização do board:** responsabilidade do autor do artefato ao mudar de status. DM verifica consistência com os cabeçalhos de spec na weekly de acompanhamento.

---

# Entrega 3 — Processo de Change Management

---

## 1. Definição de mudança de contrato

É mudança de contrato qualquer alteração que afete:

- **(a)** o que o Dev precisa construir,
- **(b)** o que o QA precisa validar, ou
- **(c)** o que o cliente vai ver ou medir.

**Não é mudança de contrato:** correção de typo, ajuste de formatação, clarificação de frase sem alterar sentido funcional. Essas edições podem ser feitas diretamente no arquivo com commit descritivo e sem RFC.

**Zona cinzenta:** se houver dúvida se é contrato ou clarificação, o critério de desempate é o TL. TL decide em até 4h. A decisão é registrada no commit — não verbalmente.

---

## 2. RFC — Request for Change

### Quando abrir

Um RFC deve ser aberto **antes** de qualquer edição em spec com status `Em Implementação` ou `Aprovada`. O RFC é o gatilho do processo — sem ele, não há trilha, não há gate, não há aprovação válida.

### Formato obrigatório

Registrado via append em `specs/[módulo]/changelog.md`:

```markdown
## RFC-[AAAA]-[NNN] — AAAA-MM-DD

**Módulo:** [slug]
**Artefato alterado:** requirements | plan | tasks
**Tipo:** mudança de contrato
**Solicitante:** [nome] | [papel]
**Causa:** descoberta técnica | pedido de cliente | erro de spec | mudança de negócio
**O que muda:** [descrição objetiva em até 3 linhas]
**Downstream afetado:** [ ] plan.md  [ ] tasks.md  [ ] AC/QA  [ ] ADR  [ ] golden queries
**Status RFC:** Aberto | Aprovado | Rejeitado
**Aprovado por:** [nome] | [data]
**Versão resultante:** [ex: 2.0]
```

### Numeração

Sequência **global do projeto** — não por módulo. Formato: `RFC-[AAAA]-[NNN]`.
Exemplos: `RFC-2026-001`, `RFC-2026-002`.
Mantida em `specs/rfc-index.md` com uma linha por RFC: número, módulo, data, status.

---

## 3. Trilha de aprovação — curta e proporcional

A trilha cascateia somente até onde a mudança alcança. Gates podem ser executados em paralelo quando os aprovadores não têm dependência entre si.

| Artefato alterado | Gates obrigatórios | Timebox total |
|---|---|---|
| `requirements.md` — funcional, sem impacto em AC | G1b (DM) + G1c (TL) | 1 dia útil |
| `requirements.md` — muda ou adiciona AC | G1a.1 (QA) + G1b (DM) + G1c (TL) | 2 dias úteis |
| `plan.md` | G2: TL + PS + **DM** + **QA** | 2 dias úteis |
| `tasks.md` | G3: TL + **QA** | 4h |

### Execução paralela

DM e TL podem revisar o mesmo RFC simultaneamente. O gate fecha quando **todos** os aprovadores do tipo assinaram. A assinatura é o commit de aprovação no `changelog.md` com o nome do aprovador e a data.

### Desempate em divergência

Se aprovadores de um mesmo gate divergem:

- Questão de **escopo ou prazo** → DM tem voto de minerva
- Questão **técnica** → TL tem voto de minerva
- Questão que cruza escopo e técnica → reunião de 30 minutos com DM + TL obrigatória antes de fechar o gate. Resultado documentado no RFC.

---

## 4. Cascata de impacto downstream

Ao preencher o RFC, o campo **Downstream afetado** é obrigatório. O solicitante mapeia o impacto antes de abrir a trilha — não depois.

| Artefato downstream | Ação obrigatória antes de retomar implementação |
|---|---|
| `plan.md` já existente | TL revisa e atualiza versão do plan. Novo G2 parcial (apenas itens afetados). |
| `tasks.md` já existente | Dev Sênior re-avalia tasks afetadas com Copilot. TL revalida (G3 parcial). QA confirma tasks de teste. |
| Acceptance criteria | QA atualiza AC em `requirements.md`, re-executa golden queries afetadas. |
| ADR existente | TL cria novo ADR ou abre revisão do ADR afetado **antes** de fechar o RFC. |
| `prompts/eval/golden-queries.json` | QA atualiza queries e re-roda avaliação. Resultado registrado no RFC. |

### Regra de parada

Se o Dev já iniciou execução de uma task afetada pela mudança: **a task é pausada imediatamente**. Nenhuma task avança com spec em revisão ativa. O Dev registra o ponto de parada no work item do Azure DevOps antes de aguardar a aprovação do RFC.

---

## 5. O que não pode acontecer

Violações de governança de specs — qualquer ocorrência deve ser registrada pelo DM no Exercício 2.1 como risco ativo (R1):

- Spec `Em Implementação` editada diretamente sem RFC aberto
- RFC aprovado sem campo "Downstream afetado" preenchido
- Mudança de contrato classificada como clarificação para evitar RFC
- Gate fechado sem todos os aprovadores do tipo terem assinado
- `aprovado-por` preenchido no cabeçalho antes do gate formal

---

## 6. Histórico das interações — Exercício 2.2

### Iteração 1 — Triagem inicial

**Perguntas de triagem feitas antes do rascunho:**
1. Granularidade do board: por módulo (5 linhas) ou por artefato (15 linhas)?
2. Versionamento: Git apenas ou com cabeçalho interno no arquivo?
3. Gatilho de change management: qualquer mudança, mudança de contrato ou classificação por impacto?

**Decisões tomadas:**
- Board por artefato (15 linhas) — preserva granularidade SDD onde cada transição é checkpoint independente
- Cabeçalho interno obrigatório — o cabeçalho é contexto operacional para agentes, não apenas documentação; Git puro seria opaco para o harness
- Mudança de contrato + registro obrigatório — mais preciso que "qualquer mudança" (cria fricção desnecessária) e mais seguro que "só Major" (subjetividade sem critério)

### Iteração 2 — Avaliação GitHub Projects

**Proposta:** GitHub Projects + Issues como board visual automatizado ("plus")

**Problema identificado:** Repositório é local nesta fase — sem remoto, sem GitHub, sem Actions. GitHub Projects exige 5 dependências antes de funcionar: remote → org → Projects → Actions → automação.

**Decisão:** Descartado para esta fase. Incluída nota de "evolução futura" possível quando projeto migrar para remote. Risco de fragmentação de contexto identificado: status no Projects não alimenta o harness (Copilot não enxerga).

### Iteração 3 — Gaps nos rascunhos (crítica via /especialista-ia-dgs e /par-tecnico-dm)

**Gaps identificados e corrigidos:**

1. **DM fora do G2 (plan.md):** DM precisa aprovar o plan.md — é onde as estimativas são geradas. DM que não vê o plan aprova prazos sem base. Corrigido: DM adicionado ao G2.

2. **QA só em requirements e test:** QA precisa validar testabilidade no plan.md (arquitetura testável?) e presença de tasks de teste no tasks.md. Corrigido: QA adicionado a G2 e G3 com foco explícito por nível.

3. **Gate vs. Dependência misturados no board:** "Aguarda requirements" não é um gate — é uma dependência técnica. Distinção explicitada: coluna Gate pendente para aprovação humana, "Dep:" para bloqueio de pré-requisito.

4. **RFC numerado por módulo:** criaria colisão (RFC-001 de dois módulos diferentes). Corrigido: numeração global `RFC-AAAA-NNN` com índice em `specs/rfc-index.md`.

5. **Sem conteúdo mínimo definido:** spec poderia ser marcada "Em Revisão" incompleta, gerando ciclo de recusa sem critério. Corrigido: tabela de conteúdo mínimo por artefato.

6. **Sem regra de desempate para gates paralelos:** dois aprovadores divergindo em um gate não tinha protocolo. Corrigido: DM tem voto de minerva em questões de escopo/prazo; TL em questões técnicas; reunião de 30 minutos se ambas as dimensões estiverem em conflito.

---

*Elaborado com apoio do Manager Assistant — DGS AI First Trail*
*[RASCUNHO — revisar antes de usar como entrega oficial]*



#### Exercício 2.3 — Participação na construção do AGENTS.md do projeto

**Projeto:** NovaTech Assistant — Assistente RAG de documentação interna
**Fase:** Cenário 2 — Estruturação pré-desenvolvimento
**Data:** 2026-06-10
**Elaborado por:** Delivery Manager (com apoio de Manager Assistant — DGS AI First Trail)

---

## Identificação do exercício

Este documento registra a contribuição do Delivery Manager para a seção `## Project Management Rules` do `AGENTS.md` do repositório `novatech-assistant`. O conteúdo abaixo está pronto para ser inserido diretamente no arquivo `AGENTS.md` pelo Tech Lead.

O `AGENTS.md` é a constituição do projeto — lida por agentes de IA (Copilot, Claude) ao gerar artefatos de gestão, tasks e documentação. As regras aqui são vinculantes para outputs gerados por agentes.

---

## Seção pronta para inserção no AGENTS.md

> Copiar o bloco abaixo e inserir no `AGENTS.md` na posição `## Project Management Rules`.

---

```markdown
## Project Management Rules

> **Delivery Manager:** Marlon Britto — marlon.britto@db1.com.br
> **Escopo:** Esta seção governa o comportamento de agentes ao gerar artefatos
> de gestão, tasks, documentação ou ADRs. Todas as regras aqui são vinculantes
> para outputs gerados por agentes.
>
> **Custódia:** O Tech Lead é o custódio técnico deste arquivo (commits,
> estrutura, conflitos de merge). Alterações no conteúdo desta seção requerem
> aprovação do Delivery Manager antes do commit.

---

### 1. Nomenclatura de tasks e issues

#### Entradas em tasks.md

Formato: `[SLUG-MÓDULO]-[NNN]: [verbo imperativo] [objeto]`

| Campo | Regra |
|---|---|
| SLUG-MÓDULO | `pipeline-ingestao` · `query-endpoint` · `feedback-api` · `teams-bot` · `painel-web` |
| NNN | Sequencial por módulo, com zero à esquerda: 001, 002, … |
| Verbo | Imperativo em inglês: Implement · Add · Fix · Create · Update · Remove · Validate |
| Idioma do título | Inglês |

Exemplo: `QUERY-ENDPOINT-003: Implement response-builder with source citation`

Regras:
- DEVE seguir o formato acima — títulos livres não são permitidos
- DEVE incluir ao menos um critério de aceite por entrada de task
- NÃO DEVE criar tasks que cubram mais de um componente ou função — cada
  task deve ser atômica: um componente, uma responsabilidade
- DEVE incluir ao menos uma task de teste para cada componente de negócio

#### Work items no Azure DevOps

- Título DEVE espelhar exatamente o título da entrada em tasks.md
- Area path DEVE seguir: `NovaTech Assistant / [slug-módulo]`
- Work items DEVEM ser criados a partir de tasks.md — nunca de forma independente
- A descrição DEVE referenciar o caminho do arquivo tasks.md e o ID da entrada

---

### 2. Documentação de decisões

Toda decisão arquitetural ou de escopo DEVE ser registrada como ADR em
`docs/adr/` antes do início da implementação. Sem exceção.

#### Quem cria ADRs

| Tipo de decisão | Quem cria | Quem revisa |
|---|---|---|
| Técnica / arquitetural | Tech Lead | Product Specialist |
| Escopo / entrega | Delivery Manager | Tech Lead |
| Ambas as dimensões | Tech Lead + DM (co-autores) | Product Specialist |

#### Nomenclatura e localização

- Local: `docs/adr/`
- Formato: `NNNN-titulo-em-kebab-case.md` — ex: `0005-estrategia-de-cache.md`
- Sequência: global, com zero à esquerda (0001–9999)

#### Campos obrigatórios no ADR

```
# ADR-NNNN — [Título]
## Status: Proposto | Aceito | Descontinuado | Substituído pelo ADR-NNNN
## Contexto
## Decisão
## Consequências
## Alternativas Consideradas
```

#### Critério para abertura de ADR

Abrir ADR se a decisão atender a **ao menos um** destes critérios:
- Afeta a interface entre dois ou mais componentes
- Introduz ou remove uma dependência externa (biblioteca, serviço, API)
- Altera o comportamento observável pelo usuário final
- Contradiz ou estende um ADR existente
- Afeta mais de um módulo em `specs/`

**Não abrir ADR para:** renomeações internas, refatorações sem mudança de
interface, correção de bug sem mudança de comportamento, ajustes de formatação.

#### Comportamento do agente em decisões

- DEVE criar um ADR antes de gerar plan.md quando a decisão atender a ao
  menos um dos critérios acima
- DEVE referenciar ADRs existentes nas specs quando eles restringem escolhas
  de design (citar o número e o título do ADR)
- NÃO DEVE implementar uma decisão que contradiga um ADR com status "Aceito"
  sem antes abrir um novo ADR
- DEVE sinalizar contradições com ADRs existentes como `[ADR-CONFLITO]` no
  output gerado e interromper até resolução

---

### 3. Validation Gates

> **Aviso:** Os gates abaixo são a versão simplificada usada no Exercício 2.3
> (formato autossuficiente). A definição completa — com múltiplos aprovadores
> por gate, checklists detalhados, timebox e protocolos de rejeição por
> categoria — está em:
> `2026-06-10_exercicio-2.1_workflow-ai-first-novatech.md`

#### Gate 1 — Spec → Plan

| Campo | Valor |
|---|---|
| Gatilho | `requirements.md` com status "Aprovada" |
| Aprovador | Product Specialist |
| Condição | requirements.md aprovado antes de o TL gerar plan.md |
| Como verificar | Ler o campo `status:` no cabeçalho YAML de `specs/[módulo]/requirements.md` |
| Comportamento do agente | NÃO DEVE gerar conteúdo de plan.md se `status` ≠ "Aprovada". Retornar: `[GATE-1-BLOQUEADO] requirements.md não aprovado — Gate 1 deve ser concluído antes da geração do plan.md.` |

#### Gate 2 — Tasks → Implement

| Campo | Valor |
|---|---|
| Gatilho | `tasks.md` com status "Aprovada" |
| Aprovador | Tech Lead |
| Condição | tasks.md aprovado antes de o Dev iniciar implementação |
| Como verificar | Ler o campo `status:` no cabeçalho YAML de `specs/[módulo]/tasks.md` |
| Comportamento do agente | NÃO DEVE gerar código de implementação se `status` ≠ "Aprovada". Retornar: `[GATE-2-BLOQUEADO] tasks.md não aprovado para [módulo] — Gate 2 deve ser concluído antes da implementação.` |

#### Gate 3 — Code → Merge

| Campo | Valor |
|---|---|
| Gatilho | Pull Request aberto |
| Aprovador | Tech Lead (1 approval obrigatório) |
| Condição | Code review concluído; 1 aprovação antes do merge |
| Como verificar | Status do PR no repositório Git |
| Comportamento do agente | DEVE incluir checklist na descrição do PR referenciando as seções de `skills/` e do AGENTS.md aplicáveis ao código alterado. NÃO DEVE sugerir auto-aprovação. |

#### Gate 4 — Tests → Deploy

| Campo | Valor |
|---|---|
| Gatilho | Todos os testes passando no CI |
| Aprovador | QA (cobertura + cenários) + Tech Lead (aprovação de deploy) |
| Condição | QA valida cobertura e cenários de aceite; TL aprova deploy |
| Como verificar | Status do CI pipeline + confirmação explícita de QA e TL |
| Comportamento do agente | NÃO DEVE gerar instruções de deploy ou alterações de infraestrutura antes das condições do Gate 4 serem atendidas. Sinalizar critério de aceite com falha como `[GATE-4-BLOQUEADO: ID-AC]`. |

---

### 4. Restrições de comunicação

#### Regras de idioma

| Artefato | Idioma | Observação |
|---|---|---|
| Código, comentários, commits | Inglês | Sempre — sem exceções |
| `specs/` (requirements, plan, tasks) | Português (pt-BR) | Contratos lidos pelo time e pelo cliente |
| `docs/adr/` | Português (pt-BR) | Decisões na língua operacional do projeto |
| `AGENTS.md` | Português (pt-BR), cabeçalhos em inglês | Conteúdo na língua do time; estrutura segue padrão do Tech Lead |
| Documentos para o cliente | Português (pt-BR), formal | Sempre marcados com `[RASCUNHO — revisar antes de enviar]` |
| Relatórios de status, atas | Português (pt-BR) | Língua interna do projeto |
| `prompts/system-prompt.md` | Português (pt-BR) | Assistente opera na língua do cliente |

#### Restrições para conteúdo gerado por agentes

- NÃO DEVE gerar conteúdo direcionado ao cliente sem o marcador:
  `[RASCUNHO — revisar antes de enviar]`
- NÃO DEVE incluir dados internos da DGS/DB1 (custo, margem, alocação de
  time) em qualquer artefato destinado ao cliente
- NÃO DEVE representar o projeto formalmente ao cliente — toda comunicação
  com o cliente requer revisão do DM antes do envio
- DEVE usar "colaborador", "time", "squad" — nunca "recurso", "headcount"
  ou "alocação"
- DEVE usar português (pt-BR) como padrão para qualquer artefato de gestão
  quando o idioma não estiver especificado

#### Manutenção do AGENTS.md

- O Tech Lead é o custódio técnico do AGENTS.md: faz commits, mantém
  estrutura e resolve conflitos de merge
- Alterações de conteúdo em cada seção requerem aprovação do papel dono:

| Seção | Aprovador de conteúdo |
|---|---|
| Coding Standards | Tech Lead |
| Product Rules & Guardrails | Product Specialist |
| Testing Standards | QA |
| Project Management Rules | Delivery Manager |
| Build & Deploy | Tech Lead |

- Se o agente identificar discrepância entre as regras do AGENTS.md e o
  estado atual do repositório (ex: novo módulo não listado, slug renomeado):
  sinalizar com `[AGENTS-DESATUALIZADO]`, descrever a discrepância e aguardar
  instrução do Tech Lead antes de prosseguir

#### Regra de escalada

Se o agente identificar uma solicitação que exigiria:
- Gerar artefato destinado ao cliente, OU
- Modificar qualquer um destes artefatos protegidos por gate sem RFC aprovado:
  `specs/[módulo]/requirements.md` (status Aprovada ou Em Implementação),
  `specs/[módulo]/plan.md` (status Aprovada ou Em Implementação),
  `specs/[módulo]/tasks.md` (status Aprovada ou Em Implementação)

Retornar `[REVISÃO-DM-NECESSÁRIA]`, descrever o que foi solicitado e
interromper. Não prosseguir sem instrução explícita do DM na sessão atual.
```

---

## Histórico das interações — Exercício 2.3

### Iteração 1 — Triagem inicial

**Perguntas de triagem:**
1. Gates: versão simplificada do exercício (G1–G4) ou definição completa do Exercício 2.1 (G1a–G6)?
2. Nomenclatura de tasks: só `tasks.md` ou também Azure DevOps?

**Decisões tomadas:**
- Gates simplificados (G1–G4) com disclaimer referenciando o Exercício 2.1
- Nomenclatura cobre `tasks.md` E Azure DevOps — work items devem espelhar tasks.md

### Iteração 2 — Decisão de idioma do AGENTS.md

**Problema identificado:** rascunho escrito em inglês sem questionamento. A seção de comunicação definia "AGENTS.md | English" de forma circular — escreveu em inglês e definiu que deveria ser em inglês.

**Análise via /especialista-ia-dgs (Bloco 1 e Bloco 3):**
Frontier models (GPT-4o, Copilot) processam português e inglês com qualidade equivalente. A única diferença técnica real é eficiência de tokens (~10-15% mais compacto em inglês) — marginal dado o budget de ~4K do ADR-0002. O fator determinante é manutenção pelo time, que opera em português.

**Decisão:** Conteúdo em português (pt-BR). Cabeçalhos de seção em inglês para seguir estrutura proposta pelo TL. Regra "AGENTS.md | English" removida da tabela de idiomas.

### Iteração 3 — Avaliação crítica via /especialista-ia-dgs

**Gaps identificados e resoluções:**

**Gap 1 — "Uma sessão de Copilot" não é critério verificável (Bloco 8 — Harness Engineering)**
Regras para agentes precisam ser mensuráveis. "Uma sessão" é subjetivo e interpretado de forma inconsistente.
Correção: substituído por "um componente, uma responsabilidade" — critério de escopo, não de tempo.

**Gap 2 — Gates sem ponteiro para verificação de status (Bloco 6 — AGENTS.md)**
O gate referenciava `requirements.md ≠ "Aprovada"` sem dizer onde o agente lê esse valor. Sem o ponteiro, o agente pode alucinar o status.
Correção: adicionado campo "Como verificar" em cada gate — leitura explícita do campo `status:` no cabeçalho YAML do arquivo.

**Gap 3 — Trigger de ADR vago para agente (Bloco 6 — Guardrails unívocos)**
"Quando uma decisão arquitetural for identificada" coloca ônus de classificação no agente. Agentes classificam situações ambíguas de forma inconsistente.
Correção: substituído por 5 critérios binários verificáveis + lista explícita do que não abre ADR.

**Gap 4 — Sem regra de AGENTS.md desatualizado (Bloco 3 — context rot)**
Se novo módulo é adicionado sem atualização do AGENTS.md, o agente usa regras defasadas sem sinalizar.
Correção: adicionada regra `[AGENTS-DESATUALIZADO]` com instrução de interrupção. TL definido como custódio técnico do arquivo.

**Gap 5 — Escalada sem lista de artefatos protegidos**
"Artefato protegido por gate" era abstrato — o agente não tinha como aplicar a regra sem ambiguidade.
Correção: listados explicitamente os três artefatos e os status que ativam a proteção.

### Iteração 4 — Custódia do AGENTS.md

**Proposta do DM:** TL como dono do AGENTS.md, podendo acionar outros atores.

**Análise:** TL como custódio técnico é a alocação correta. Risco identificado: se TL puder alterar `## Project Management Rules` sem consultar o DM, regras de gestão podem mudar silenciosamente.

**Decisão:** TL é custódio técnico (commits, estrutura, merge). Cada seção tem um aprovador de conteúdo: PS aprova Product Rules, QA aprova Testing Standards, DM aprova Project Management Rules, TL aprova Coding Standards e Build & Deploy.

---

*Elaborado com apoio do Manager Assistant — DGS AI First Trail*
*[RASCUNHO — revisar antes de usar como entrega oficial]*

# Histórico Completo — Cenário 2: Exercícios 2.1, 2.2 e 2.3
## DGS AI First Trilha — NovaTech Assistant

**Projeto:** NovaTech Assistant — Assistente RAG de documentação interna
**Data:** 2026-06-10
**Participantes:** Marlon Britto (Delivery Manager) + Manager Assistant (DGS AI First Trail)
**Exercícios cobertos:** 2.1 · 2.2 · 2.3

---

## Índice

1. [Contexto do Cenário 2](#contexto)
2. [Exercício 2.1 — Workflow AI First](#ex21)
3. [Exercício 2.2 — Governança de Specs SDD](#ex22)
4. [Exercício 2.3 — Seção PM Rules do AGENTS.md](#ex23)
5. [Artefatos gerados](#artefatos)
6. [Decisões consolidadas](#decisoes)

---

## 1. Contexto do Cenário 2 {#contexto}

### Situação de partida

O projeto NovaTech foi aprovado no Cenário 1. Discovery concluído com os seguintes artefatos produzidos:

- **ADR-0001:** Modelo LLM — Azure OpenAI (GPT-4o), janela de 128K tokens, integração com ecossistema Microsoft NovaTech
- **ADR-0002:** Estratégia de contexto — ~4K tokens para system prompt + ~8K para chunks (5 chunks de ~1.500 tokens) + pergunta + histórico limitado a 3 turnos
- **ADR-0003:** Documentos contraditórios — metadado de vigência no pipeline; prompt prioriza versão mais recente; documentos obsoletos marcados, não excluídos
- **ADR-0004:** Build vs Buy — pipeline RAG próprio com Azure AI Search; protótipo open-source (ChromaDB + sentence-transformers) validou a abordagem e identificou problema de chunking em tabelas
- **Base documental:** 847 documentos válidos (de ~1.250 brutas); 12 com contradições pendentes de resolução pelo Compliance NovaTech; 63 descartados por obsolescência; ~340 eliminados como duplicatas
- **Arquitetura:** 4 componentes — (1) pipeline de ingestão, (2) API do assistente (Azure Functions + Azure AI Search + Azure OpenAI), (3) interface Teams via Bot Framework, (4) painel web interno
- **Stack:** TypeScript (backend e bot), React (painel web), Bicep (IaC)
- **Time:** 1 Tech Lead, 2 Desenvolvedores (1 pleno, 1 sênior), 1 QA, 1 Product Specialist, 1 Delivery Manager
- **Repositório:** `novatech-assistant` — Git local, sem remoto nesta fase

### Arquivos de contexto fornecidos

- `cenario-2-context.md` — situação atual e definições da fase anterior
- `anexo-c-estrutura-repositorio.md` — estrutura completa do repositório `novatech-assistant`

### Estrutura do repositório (Anexo C — síntese)

```
novatech-assistant/
├── AGENTS.md                    # Constitution do projeto (a ser escrito)
├── .mcp/mcp.json                # MCP servers: filesystem, git, memory, everything
├── docs/adr/                    # ADR-0001 a ADR-0004
├── specs/                       # 5 módulos × 3 artefatos SDD
│   ├── pipeline-ingestao/
│   ├── query-endpoint/
│   ├── feedback-api/
│   ├── teams-bot/
│   └── painel-web/
├── skills/                      # Foundation → Domain → Artifact
├── prompts/                     # system-prompt.md + eval/golden-queries.json
├── src/                         # Código-fonte TypeScript
└── tests/                       # unit / integration / e2e / fixtures
```

### Desafios desta fase

Antes de escrever a primeira linha de código de produção:
1. Definir como agentes de IA serão usados no desenvolvimento — regras, limites, padrões
2. Recortar o domínio e especificar com SDD
3. Configurar MCP servers para os agentes
4. Criar skills reutilizáveis para geração consistente de código e artefatos

---

## 2. Exercício 2.1 — Definição do Workflow de Desenvolvimento AI First {#ex21}

**Entrega:** `2026-06-10_exercicio-2.1_workflow-ai-first-novatech.md`

---

### Prompt inicial do DM

> "Atue como um Delivery Manager Sênior e me ajude com as novas fases referente ao projeto da NovaTech. Estou enviando o cenario-2-context.md com a situação atual. Teremos 3 atividades para fazer. Para a Entrega 1 precisamos: definir como o time trabalha no modelo AI First — ferramentas por papel, workflow por fase, e validation gates (checkpoints onde um humano deve revisar e aprovar antes de avançar).
> Regras: (1) Não iremos fazer a entrega única já após esse prompt, vamos refinar juntos. (2) Você deve registrar nossas interações para gerarmos um arquivo MD com o histórico."

**Artefatos de entrada:** `cenario-2-context.md`, `anexo-c-estrutura-repositorio.md`

---

### Iteração 1 — Primeiro rascunho e problemas identificados

**Assistente produziu:** Tabela de ferramentas por papel e workflow por fase com gates.

**Problemas encontrados pelo DM:**

> "Claude Chat sendo usado para DM, PS e QA — não entendi bem o porquê. Tech Lead também aparece com Claude Chat e também não entendi."

**Análise:**
O rascunho usou Claude Chat para todos os papéis incorretamente. DM, PS e QA têm Claude Cowork — ferramenta com file system e workspace integrado, capacidade superior ao Claude Chat. TL usa GitHub Copilot com harness ativo no IDE.

**Correção aplicada:**
- DM, PS, QA → **Claude Cowork** em todas as fases
- TL → **GitHub Copilot + Harness** (não Claude Chat)
- Devs → **GitHub Copilot + Harness**

---

### Iteração 2 — Azure DevOps na tabela de IA

**DM:**
> "Podemos manter o Azure DevOps como disclaimer e como seria usado?"

**Problema identificado:** Azure DevOps estava aparecendo na tabela de ferramentas de IA como se fosse um agente.

**Decisão:** Azure DevOps é ferramenta de **processo** (boards, tracking de work items). Movido para nota de disclaimer. Não aparece como executor no workflow — aparece como destino de outputs (ex: tasks.md → work items).

---

### Iteração 3 — Claude Design para Product Specialist

**Contexto adicionado:** PS usa Claude Design para criar wireframes e protótipos na fase de Spec com handoff bundle para implementação pelo Copilot/Claude Code.

**Claude Design:** Produto Anthropic Labs (powered by Claude Opus) para wireframes e protótipos. O handoff bundle exportado é consumido diretamente pelo Copilot sem respecificação manual.

---

### Iteração 4 — Granularidade dos Validation Gates

**DM:**
> "Validation Gates: ou colocamos 1 responsável + quem apoia, ou quebramos mais. Eu acho que seria melhor quebrar mais."

**Skills acionadas:** `/especialista-ia-dgs` e `/par-tecnico-dm`

**Análise:**
Gates genéricos com múltiplos aprovadores sem critério individual são pontos de difusão de responsabilidade — ninguém reprova porque "alguém vai aprovar depois."

**Decisão:** Quebrar Gate Spec→Plan em 3 gates independentes com perspectivas distintas:

| Gate | Responsável | Perspectiva |
|---|---|---|
| G1a | Product Specialist | Completude de requirements |
| G1b | Delivery Manager | Alinhamento estratégico e riscos |
| G1c | Tech Lead | Viabilidade técnica com harness |

**Estrutura completa de gates definida:**
- G1a — PS: requirements.md completo
- G1a.1 — QA: acceptance criteria (adicionado posteriormente)
- G1b — DM: alinhamento estratégico
- G1c — TL: viabilidade técnica
- G2 — TL + PS + DM + QA: plan.md aprovado
- G3 — TL + QA: tasks.md aprovado
- G4 — TL: PR code review
- G5 — QA + PS: acceptance criteria passados
- G6 — DM: aprovação final de entrega

---

### Iteração 5 — Detalhamento de "O que verifica" e "Se reprovar"

**DM:**
> "Você ignorou o que falei sobre: vejo que podemos detalhar mais a parte 'O que verifica' e 'se reprovar' — deixar mais acionável e claro."

**Skills acionadas:** `/especialista-ia-dgs` e `/par-tecnico-dm`

**Correções aplicadas:**
- Cada gate recebeu checklist itemizado com critérios específicos
- "Se reprovar" ganhou formato de gap explícito:

```
GAP [nº]: [descrição]
Tipo: BLOQUEANTE | NÃO-BLOQUEANTE | GRANULARIDADE
Ação: [o que fazer] | Responsável: [nome] | Prazo: [data]
```

- Categorias de rejeição definidas: `BLOQUEANTE`, `NÃO-BLOQUEANTE`, `INVENTADO`, `SUBJETIVO`, `INCOMPLETO`, `CONTRADIZ_ADR`, `TECNICAMENTE_INVIÁVEL`, `SKILL_FALTANDO`
- Tags para PR review: `QUALITY`, `PATTERN`, `SECURITY`, `TEST`

---

### Iteração 6 — Harness como premissa central e impacto no TL

**DM:**
> "Vamos tomar como premissa que vamos ter um harness. Todos os artefatos, decisões, context, plan, rules e etc. Eles vão estar na IDE/Repo. Nesse cenário faria sentido usar Claude Chat ainda para o Tech Lead?"

**Artefato analisado:** `anexo-c-estrutura-repositorio.md` (lido nesta iteração)

**Análise do harness:**
O repositório contém `AGENTS.md`, `docs/adr/`, `specs/`, `skills/` (Foundation → Domain → Artifact), `prompts/`, `.mcp/mcp.json` com 4 MCP servers (filesystem, git, memory, everything). Todo o contexto do projeto está acessível ao Copilot via MCP no IDE.

**Problema com Claude Chat para TL:** Claude Chat para TL implica copiar contexto manualmente para fora do harness. Qualquer decisão tomada no Chat que não seja documentada de volta no repo cria divergência silenciosa — o harness fica desatualizado.

**Decisão:** TL sai do Claude Chat em **todas** as fases. Ferramenta principal: **GitHub Copilot com harness ativo via MCP**.

**Risco registrado:** R1 — harness desincronizado por uso de ferramentas externas sem atualização do repo.

---

### Iteração 7 — QA na fase de Spec

**DM:**
> "No processo do plano de implementação o QA já não deveria entrar para criar critérios de aceite?"

**Análise:**
AC escritos após plan.md são critérios que o Dev não viu ao estimar. Em RAG probabilístico, "funciona" não é critério. Os 12 documentos contraditórios precisam de AC explícito antes de qualquer código.

**Decisão:**
- QA entra na fase **Spec** em paralelo com PS
- Entregável: acceptance criteria em `requirements.md` — cenários pass/fail, edge cases, critério para 12 docs contraditórios, golden queries em `prompts/eval/golden-queries.json`
- Gate **G1a.1** adicionado: QA valida cobertura de AC
- G1c agora valida spec completa (requirements + AC)

---

### Iteração 8 — Risco de tooling QA e Copilot

**DM:**
> "Vamos incluir o risco do QA nesse sentido, pois é um risco e uma oportunidade, talvez de negociação de GitHub Copilot para ele também."

**Decisão:**
- **R3** registrado: QA sem Copilot = gap de ferramental para testes automatizados
- **O1** registrado: negociar licença Copilot para QA com NovaTech
- Fallback: Claude Cowork para geração de scripts de teste fora do IDE

---

### Premissas consolidadas — Exercício 2.1

| # | Premissa |
|---|---|
| P1 | Todo contexto do projeto vive no repo e é acessado via MCP |
| P2 | Copilot licenciado para TL, Dev Pleno, Dev Sênior |
| P3 | DM, PS e QA têm Claude Cowork |
| P4 | HITL inegociável: nenhum artefato avança sem gate humano |
| P5 | AC devem ser determinísticos e mensuráveis (RAG probabilístico) |
| P6 | 12 docs contraditórios exigem AC explícito antes de qualquer código |
| P7 | Azure DevOps = processo, não IA |
| P8 | Decisão não documentada no repo não existe para os agentes |

### Artefato gerado

**`2026-06-10_exercicio-2.1_workflow-ai-first-novatech.md`**
Conteúdo: 8 premissas, tabela de ferramentas por papel, workflow completo por fase (Spec→Review), 9 gates detalhados (G1a a G6) com checklist, formato de gap, protocolo de rejeição, 6 riscos, 4 oportunidades, histórico de 6 iterações.

---

## 3. Exercício 2.2 — Governança de Specs: Spec Driven Development {#ex22}

**Entrega:** `2026-06-10_exercicio-2.2_governanca-specs-novatech.md`

---

### Prompt inicial do DM

> "Foi definido que o time vai usar Spec Driven Development. Specs não são documentos passivos — são contratos executáveis. Precisamos: (1) definir um processo de governança de specs; (2) criar um board de tracking; (3) definir o que acontece quando uma spec precisa mudar depois de já estar em implementação (change management)."

**Módulos listados:**
1. Pipeline de ingestão de documentos
2. API de busca (query endpoint)
3. API de feedback
4. Bot do Teams
5. Painel web

---

### Iteração 1 — Triagem inicial (3 perguntas)

**Assistente perguntou:**

**Pergunta 1 — Granularidade do board:**
- Por módulo (5 linhas) ou por artefato (15 linhas: 5 módulos × 3 tipos)?

**Pergunta 2 — Versionamento:**
- Git apenas ou cabeçalho interno no arquivo também?

**Pergunta 3 — Gatilho de change management:**
- Qualquer mudança / mudança de contrato / classificação por impacto (Minor/Major)?

**Respostas do DM:**
1. Por artefato (15 linhas)
2. Cabeçalho interno — "isso pode ser usado como contexto em interações, usar apenas git pode ser problemático"
3. Mudança de contrato com registro obrigatório

**Alinhamento do assistente no ponto 3:**
Mudança de contrato + registro obrigatório é a combinação certa. Ressalva: sem critério explícito de "mudança de contrato", a zona cinzenta é onde mudanças informais entram.

**Critério proposto e aceito:**
> É mudança de contrato qualquer alteração que afete (a) o que o Dev precisa construir, (b) o que o QA precisa validar, ou (c) o que o cliente vai ver.

---

### Iteração 2 — GitHub Projects como "plus"

**DM:**
> "Estou pensando, considerando o uso do Git, seria que faria sentido como proposta usar o GitHub Project e criar um board visual (issues) que automaticamente mudasse. Como um plus? Seria possível e faria sentido?"

**Skills acionadas:** `/especialista-ia-dgs` e `/par-tecnico-dm`

**Problema crítico identificado:** GitHub Projects exige repositório remoto. O Anexo C é explícito: *"nesta fase não há remoto, push, GitHub nem Azure."*

**Análise /par-tecnico-dm:** Cadeia de 5 dependências antes de ter automação: local repo → remote → org GitHub → Projects → Actions. Propor como "plus" sem mapear cria expectativa não entregável.

**Análise /especialista-ia-dgs (Bloco 8 — Harness Engineering):** GitHub Issues criaria segundo lugar onde contexto vive — fora do repo. Status no Projects não alimenta o harness. Copilot não enxerga esse estado. Fragmentação de contexto.

**Decisão:** GitHub Projects descartado para esta fase. Mencionado como evolução futura possível quando projeto migrar para remote, com ressalva de fragmentação de contexto.

---

### Iteração 3 — Colunas do board

**DM:**
> "No board MD, seria que não deveria ter solicitante e quem aprovou?"

**Decisão:** Sim — sem esses campos o board é rastreável no tempo mas não em responsabilidade.

**Colunas finais do board:**

| Módulo | Artefato | Status | Responsável | Versão | Data | Gate pendente | Solicitante | Aprovado por | Última alteração |

**Observação:** Solicitante e Aprovado por ficam vazios em specs em Rascunho — esperado.

---

### Iteração 4 — Trilha curta de change management

**DM:**
> "Vamos pensar em uma trilha mais curta [para change management]."

**Decisão:** A trilha cascateia somente até onde a mudança alcança:

| Artefato alterado | Gates obrigatórios | Timebox |
|---|---|---|
| requirements.md — funcional, sem AC | G1b (DM) + G1c (TL) | 1 dia útil |
| requirements.md — muda AC | G1a.1 (QA) + G1b (DM) + G1c (TL) | 2 dias úteis |
| plan.md | G2: TL + PS + DM + QA | 2 dias úteis |
| tasks.md | G3: TL + QA | 4h |

---

### Iteração 5 — Rascunhos das 3 entregas

**Assistente apresentou rascunhos completos:**
- Entrega 1: Documento de governança (5 seções)
- Entrega 2: Board MD com 15 linhas
- Entrega 3: Change management com RFC e trilha curta

---

### Iteração 6 — Crítica via skills

**DM:**
> "O DM não deveria aprovar o plan.md? O QA não olha para níveis mais baixos também?"

**Skills acionadas:** `/especialista-ia-dgs` e `/par-tecnico-dm`

**Gap 1 — DM fora do G2 (plan.md):**
plan.md é onde as estimativas nascem. DM sem visão do plan aprova prazos sem base. DM adicionado ao G2.

**Gap 2 — QA só em requirements e test:**
QA precisa validar **testabilidade** no plan.md (arquitetura testável?) e **presença de tasks de teste** no tasks.md. QA adicionado a G2 e G3.

**O que QA verifica por nível:**

| Nível | Foco do QA |
|---|---|
| requirements.md | AC: cenários pass/fail, edge cases, golden queries |
| plan.md | Testabilidade: interfaces claras, sem acoplamento que inviabilize mocks |
| tasks.md | Tasks de teste presentes, sequenciadas, com esforço realista |

**Outros gaps corrigidos:**

| Gap | Correção |
|---|---|
| Gate vs. Dependência misturados | Distinção explícita: Gate = aprovação humana; Dep: = pré-requisito técnico |
| RFC numerado por módulo | Numeração global: RFC-AAAA-NNN com índice em specs/rfc-index.md |
| Sem conteúdo mínimo definido | Tabela de conteúdo mínimo por artefato para Rascunho → Em Revisão |
| Sem regra de desempate | DM: minerva em escopo/prazo; TL: minerva em técnica; ambos: reunião 30min |

---

### Estrutura final da Governança (Entrega 1)

1. Papéis e responsabilidades (com tabela de O que cada papel verifica por artefato)
2. Nomenclatura e localização (`specs/[módulo]/[tipo].md`, slugs imutáveis)
3. Cabeçalho de versionamento YAML obrigatório em toda spec
4. Ciclo de vida: Rascunho → Em Revisão → Aprovada → Em Implementação → Validada
5. Rastreabilidade (ADRs, AC, golden queries, changelog, Azure DevOps)

### Formato do cabeçalho definido

```yaml
---
módulo: [slug]
artefato: requirements | plan | tasks
versão: 1.0
status: Rascunho | Em Revisão | Aprovada | Em Implementação | Validada
autor: [nome]
data-criação: AAAA-MM-DD
última-alteração: AAAA-MM-DD
resumo-alteração: [uma linha]
aprovado-por: [nome] | [data]
---
```

Regra de versionamento: `+0.1` para clarificação; `+1.0` para mudança de contrato via RFC.

### Formato do RFC (Entrega 3)

```markdown
## RFC-[AAAA]-[NNN] — AAAA-MM-DD
Módulo: [slug]
Artefato alterado: requirements | plan | tasks
Tipo: mudança de contrato
Solicitante: [nome] | [papel]
Causa: descoberta técnica | pedido de cliente | erro de spec | mudança de negócio
O que muda: [até 3 linhas]
Downstream afetado: [ ] plan.md [ ] tasks.md [ ] AC/QA [ ] ADR [ ] golden queries
Status RFC: Aberto | Aprovado | Rejeitado
Aprovado por: [nome] | [data]
Versão resultante: [ex: 2.0]
```

### Artefato gerado

**`2026-06-10_exercicio-2.2_governanca-specs-novatech.md`**
Conteúdo: 3 entregas consolidadas — governança (ciclo de vida, cabeçalho, rastreabilidade), board de tracking com 15 linhas e 10 colunas, processo de change management (RFC, trilha curta, cascata downstream, violações).

---

## 4. Exercício 2.3 — Seção PM Rules do AGENTS.md {#ex23}

**Entrega:** `2026-06-10_exercicio-2.3_agents-md-pm-rules-novatech.md`

---

### Prompt inicial do DM

> "O Tech Lead está montando o AGENTS.md do repositório e pediu que cada papel contribua com a seção que lhe diz respeito. Nossa missão vai ser escrever a seção 'Project Management Rules' do AGENTS.md. Esta seção será lida por agentes de IA quando gerarem artefatos de gestão, tasks, ou documentação."

**Estrutura do AGENTS.md proposta pelo TL:**
```
# AGENTS.md — NovaTech Assistant
## Project Overview
## Tech Stack & Architecture
## Coding Standards (Tech Lead)
## Product Rules & Guardrails (Product Specialist)
## Testing Standards (QA)
## Project Management Rules (Delivery Manager)
## Build & Deploy
```

**Gates simplificados fornecidos para o exercício:**
- Gate 1 — Spec → Plan: PS aprova requirements.md antes do TL gerar o plan
- Gate 2 — Tasks → Implement: TL aprova tasks.md antes do Dev iniciar
- Gate 3 — Code → Merge: TL faz code review; PR precisa de 1 approval
- Gate 4 — Tests → Deploy: QA valida cobertura e cenários; TL aprova deploy

---

### Iteração 1 — Triagem inicial (2 perguntas)

**Pergunta 1 — Versão dos gates:**
- Opção A: gates simplificados G1–G4 do exercício (mais leve, autossuficiente)
- Opção B: definição completa do Exercício 2.1 G1a–G6 (mais fiel ao projeto real)

**Pergunta 2 — Escopo da nomenclatura:**
- Só `tasks.md` ou também Azure DevOps work items?

**Respostas do DM:**
1. Opção A — gates simplificados, com disclaimer referenciando o Exercício 2.1
2. Ambos — tasks.md E Azure DevOps espelhando o mesmo título

---

### Iteração 2 — Primeiro rascunho em inglês

**Assistente produziu:** Seção completa em inglês com MUST/MUST NOT.

**DM:**
> "Por que você fez em inglês?"

**Diagnóstico:** Erro do assistente — premissa circular. Seção de comunicações definia "AGENTS.md | English" e o conteúdo foi escrito em inglês. Sem questionamento crítico sobre a decisão.

**Análise técnica da questão de idioma (/especialista-ia-dgs — Bloco 1 e Bloco 3):**
- GPT-4o e Copilot processam português e inglês com qualidade equivalente
- Diferença técnica real: eficiência de tokens (~10-15% mais compacto em inglês) — marginal dado o budget de ~4K do ADR-0002
- Fator determinante: manutenibilidade pelo time, que opera em português
- Conclusão: **na prática, não muda nada para o agente**

**Decisão:** Conteúdo em português (pt-BR). Cabeçalho `## Project Management Rules` mantido em inglês para seguir estrutura do TL. Regra "AGENTS.md | English" removida da tabela de idiomas.

---

### Iteração 3 — Duas decisões pendentes

Após reescrita em português, assistente apresentou 2 perguntas:

**Pergunta 1 — Posição do disclaimer dos gates:**
Dentro da subseção de gates ou no topo da seção inteira?

**Pergunta 2 — Escalada:**
Agente para completamente e aguarda DM, ou gera com marker de aviso e deixa humano decidir?

**Respostas do DM:** Pode manter ambos como propostos (disclaimer dentro dos gates; agente para e aguarda).

---

### Iteração 4 — Avaliação crítica via /especialista-ia-dgs

**Skills acionadas:** `/especialista-ia-dgs`

**O que estava bem:**
- Marcadores `[GATE-N-BLOQUEADO]` — structured output com sinal de interrupção (Bloco 8 — Harness Engineering). Agente não improvisa, emite código rastreável e para.
- Tabela de idiomas e regra `[REVISÃO-DM-NECESSÁRIA]` seguem o princípio de Boundary do Bloco 6.

**5 gaps identificados:**

**Gap 1 — "Uma sessão de Copilot" não é critério verificável (Bloco 8)**
Regras para agentes precisam ser mensuráveis. Resposta do DM: fez sentido.
**Correção:** "NÃO DEVE criar tasks que cubram mais de um componente ou função — cada task deve ser atômica: um componente, uma responsabilidade."

**Gap 2 — Gates sem ponteiro para verificação de status (Bloco 6)**
O gate dizia `requirements.md ≠ "Aprovada"` sem indicar onde o agente lê esse valor. Sem ponteiro, o agente pode alucinar o status. Resposta do DM: excelente.
**Correção:** Adicionado campo "Como verificar" em cada gate — "Ler o campo `status:` no cabeçalho YAML de `specs/[módulo]/[artefato].md`."

**Gap 3 — Trigger de ADR vago (Bloco 6 — Guardrails unívocos)**
"Quando uma decisão arquitetural for identificada" coloca ônus de classificação no agente. DM perguntou qual seria o melhor caminho.
**Solução proposta e aceita:** 5 critérios binários verificáveis:
- Afeta a interface entre dois ou mais componentes
- Introduz ou remove uma dependência externa
- Altera o comportamento observável pelo usuário final
- Contradiz ou estende um ADR existente
- Afeta mais de um módulo em `specs/`

Exclusões explícitas: renomeações internas, refatorações sem mudança de interface, correção de bug sem mudança de comportamento, ajustes de formatação.

**Gap 4 — Sem regra de AGENTS.md desatualizado (Bloco 3 — context rot)**
Se novo módulo adicionado sem atualização do AGENTS.md, agente usa regras defasadas. DM propôs: TL como dono do AGENTS.md, podendo acionar outros atores.
**Análise:** Faz sentido com ressalva — cada seção tem um aprovador de conteúdo distinto.
**Decisão final:**

| Seção | Custódio técnico | Aprovador de conteúdo |
|---|---|---|
| Coding Standards | TL | TL |
| Product Rules & Guardrails | TL | PS |
| Testing Standards | TL | QA |
| Project Management Rules | TL | **DM** |
| Build & Deploy | TL | TL |

**Correção adicionada:** regra `[AGENTS-DESATUALIZADO]` — se agente identificar discrepância entre AGENTS.md e estado atual do repo, sinaliza e aguarda instrução do TL.

**Gap 5 — Escalada sem lista de artefatos protegidos**
"Artefato protegido por gate" era abstrato. DM confirmou: listar explicitamente. 
**Correção:** listados os 3 artefatos e status que ativam proteção: `requirements.md`, `plan.md`, `tasks.md` com status Aprovada ou Em Implementação.

---

### Estrutura final da seção PM Rules

```
## Project Management Rules
├── 1. Nomenclatura de tasks e issues
│   ├── tasks.md: formato [SLUG-MÓDULO]-[NNN]: [verbo] [objeto]
│   └── Azure DevOps: espelha tasks.md, area path NovaTech Assistant/[slug]
├── 2. Documentação de decisões
│   ├── Quem cria ADRs (matriz papel × tipo de decisão)
│   ├── Nomenclatura: NNNN-titulo-kebab-case.md
│   ├── Critérios binários para abertura de ADR (5 critérios + exclusões)
│   └── Comportamento do agente (DEVE/NÃO DEVE)
├── 3. Validation Gates (simplificados G1–G4 + disclaimer)
│   ├── Gate 1: Spec → Plan
│   ├── Gate 2: Tasks → Implement
│   ├── Gate 3: Code → Merge
│   └── Gate 4: Tests → Deploy
└── 4. Restrições de comunicação
    ├── Tabela de idiomas por artefato
    ├── Restrições para conteúdo gerado por agentes
    ├── Custódia do AGENTS.md (TL técnico, papéis aprovam suas seções)
    └── Regra de escalada [REVISÃO-DM-NECESSÁRIA]
```

**Markers definidos:**
- `[GATE-N-BLOQUEADO]` — gate não passou, agente interrompe
- `[ADR-CONFLITO]` — contradição com ADR existente detectada
- `[AGENTS-DESATUALIZADO]` — discrepância entre AGENTS.md e estado do repo
- `[REVISÃO-DM-NECESSÁRIA]` — solicitação requer aprovação do DM
- `[GATE-4-BLOQUEADO: ID-AC]` — critério de aceite específico com falha
- `[RASCUNHO — revisar antes de enviar]` — todo documento para cliente

### Artefato gerado

**`2026-06-10_exercicio-2.3_agents-md-pm-rules-novatech.md`**
Conteúdo: seção `## Project Management Rules` completa e pronta para inserção no AGENTS.md, com histórico de 4 iterações.

---

## 5. Artefatos gerados {#artefatos}

| # | Arquivo | Exercício | Conteúdo |
|---|---|---|---|
| 1 | `2026-06-10_exercicio-2.1_workflow-ai-first-novatech.md` | 2.1 | Ferramentas por papel, workflow por fase, 9 gates detalhados, 6 riscos, 4 oportunidades |
| 2 | `2026-06-10_exercicio-2.2_governanca-specs-novatech.md` | 2.2 | Governança de specs, board de tracking (15 linhas), processo de change management |
| 3 | `2026-06-10_exercicio-2.3_agents-md-pm-rules-novatech.md` | 2.3 | Seção PM Rules do AGENTS.md pronta para inserção |
| 4 | `2026-06-10_historico-completo-cenario-2.md` | Todos | Este arquivo |

**Artefatos de entrada utilizados:**
- `cenario-2-context.md` — contexto do projeto após discovery
- `anexo-c-estrutura-repositorio.md` — estrutura do repositório `novatech-assistant`

---

## 6. Decisões consolidadas {#decisoes}

### Ferramentas por papel

| Papel | Ferramenta | Justificativa |
|---|---|---|
| DM | Claude Cowork | File system, workspace integrado, análise de riscos |
| PS | Claude Cowork + Claude Design | Cowork para análise; Design para wireframes com handoff bundle |
| TL | GitHub Copilot + Harness | Todo contexto no IDE via MCP; Claude Chat viola P1 |
| Dev Pleno | GitHub Copilot + Harness | Agente nativo no IDE |
| Dev Sênior | GitHub Copilot + Harness | Agente nativo no IDE |
| QA | Claude Cowork (+ Copilot se licenciado) | Análise de cenários e geração de testes |

### Decisões sobre gates

- Gates quebrados por perspectiva, não agrupados por fase
- G1a (PS), G1a.1 (QA), G1b (DM), G1c (TL) — quatro perspectivas independentes para spec
- QA entra em G2 (testabilidade do plan) e G3 (tasks de teste presentes)
- DM entra em G2 (estimativas compatíveis com prazo)
- Gates podem ser executados em paralelo quando aprovadores são independentes

### Decisões sobre AGENTS.md

- Conteúdo em português (pt-BR) — mesma língua operacional de specs e ADRs
- Cabeçalhos de seção em inglês — estrutura definida pelo TL
- TL = custódio técnico do arquivo; cada seção tem aprovador de conteúdo próprio
- 6 markers padronizados para comportamento de agente em situações críticas

### Decisões sobre change management

- Gatilho: mudança de contrato (afeta o que Dev constrói, QA valida, ou cliente vê)
- RFC com numeração global RFC-AAAA-NNN
- Trilha proporcional: cascateia somente até onde a mudança alcança
- Desempate: DM para escopo/prazo; TL para técnica; reunião 30min quando ambos

### Premissas críticas do projeto

| Premissa | Impacto se quebrar |
|---|---|
| Harness = fonte única de verdade (P1/P8) | Agentes operam com contexto desatualizado |
| HITL inegociável (P4) | Responsabilidade difusa, qualidade não rastreável |
| AC determinísticos antes do código (P5/P6) | Comportamento de borda indefinido em RAG |
| Decisão não no repo não existe (P8) | Divergência silenciosa entre intenção e implementação |

---

## Skills utilizadas ao longo dos exercícios

| Skill | Exercício | Contexto de uso |
|---|---|---|
| `/especialista-ia-dgs` | 2.1 | Avaliação de ferramentas por papel, validação de abordagem HITL |
| `/par-tecnico-dm` | 2.1 | Crítica dos gates, avaliação de granularidade e responsabilidade |
| `/especialista-ia-dgs` | 2.2 | Avaliação do GitHub Projects (fragmentação de contexto), Bloco 8 |
| `/par-tecnico-dm` | 2.2 | DM fora do plan.md, QA em níveis mais baixos, RFC |
| `/especialista-ia-dgs` | 2.3 | Avaliação do rascunho do AGENTS.md, 5 gaps identificados, questão de idioma |

---

*Elaborado com apoio do Manager Assistant — DGS AI First Trail*
*2026-06-10 — Fim dos Exercícios 2.1, 2.2 e 2.3 do Cenário 2*