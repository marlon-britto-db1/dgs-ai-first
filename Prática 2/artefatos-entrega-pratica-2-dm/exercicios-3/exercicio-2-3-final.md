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