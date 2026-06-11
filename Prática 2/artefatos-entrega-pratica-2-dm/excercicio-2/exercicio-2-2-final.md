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

