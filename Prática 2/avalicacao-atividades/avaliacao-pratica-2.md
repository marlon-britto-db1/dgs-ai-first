# Avaliação — Cenário 2 | Delivery Manager
**Participante:** Marlon Britto
**Data:** 2026-06-10
**Programa:** Trilha de Certificação AI First — DGS / DB1 Global Software

---

## Resumo Geral

Entregável de altíssimo nível. Os três exercícios formam um sistema coerente — as decisões de 2.1 alimentam 2.2, que alimentam 2.3. O processo iterativo está documentado com profundidade real: perguntas de triagem, gaps identificados, correções aplicadas com justificativa. O AGENTS.md produzido no 2.3 é genuinamente prescritivo e machine-readable. Único ponto de atenção estrutural: evidência de uso do Claude Cowork é descritiva (histórico narrado), não uma saída verificável da ferramenta — isso limita D2 nos três exercícios.

---

## Exercício 2.1 — Workflow de desenvolvimento AI First

### Resumo
Workflow completo com 9 gates detalhados, ferramentas corretamente diferenciadas por papel e harness documentado com MCP servers específicos ao projeto. Processo iterativo com 5 rodadas de refinamento rastreáveis. Limitação em D2 por ausência de export verificável do Cowork.

### Scores por Dimensão

| Dimensão | Score | Justificativa |
|----------|-------|---------------|
| D1 — Domínio Conceitual | 3 | Distinção correta entre Copilot (IDE/harness) e Cowork (gestão/arquivo). Conceito de harness com MCP servers é preciso e específico ao projeto. Premissas P1 e P8 demonstram entendimento de que agentes operam no contexto do repositório — não abstrato. |
| D2 — Uso de Ferramentas | 2 | Histórico de iterações documentado com evidência de processo real (5 iterações com decisões rastreáveis). Gap: a entrega descreve o que o Cowork produziu, mas não apresenta export ou captura do workspace — sem artefato verificável do Cowork para os checklists de gates. |
| D3 — Qualidade do Entregável | 3 | 9 gates detalhados (G1a, G1a.1, G1b, G1c, G2, G3, G4, G5, G6), cada um com: responsável, timebox, pré-condição, checklist itemizado e protocolo de rejeição com categorias explícitas. Qualquer membro do time executa sem esclarecimentos. |
| D4 — Pensamento Crítico | 3 | Identificou difusão de responsabilidade no gate genérico e decompôs em perspectivas independentes. Questionou papel do Azure DevOps e do Claude Chat. Incluiu premissas com impacto explícito se quebradas — postura de DM que antecipa desvios, não apenas descreve o processo ideal. |
| D5 — Aplicabilidade ao Projeto | 3 | Gates referenciam ADR-0001 a ADR-0004, context budget de ~12K (ADR-0002), problema de chunking de tabelas (ADR-0004), os 12 documentos contraditórios. Não é workflow genérico — é específico ao NovaTech e ao cenário 1. |

**Score do exercício: 2.8**

### Verificação de Artefatos Machine-Readable
Exercício não exige AGENTS.md, mas os checklists de gates são prescritivos e acionáveis. O formato de gap (`GAP [nº]: BLOQUEANTE | NÃO-BLOQUEANTE`) é consistente o suficiente para ser seguido sem ambiguidade.

### Pontos Fortes
- Decomposição dos gates por perspectiva (não por fase) resolve o problema clássico de "multi-aprovador sem critério" — raciocínio de DM, não de exercício acadêmico.
- Premissas explícitas com impacto se quebradas (P1–P8) são incomuns e diretamente úteis para onboarding e renegociação de contrato.
- G6 com DM validando ADRs atualizados e AGENTS.md sincronizado fecha o loop de governança.

### Pontos de Melhoria
- D2 ficaria em 3 com export do workspace do Cowork ou print da sessão com os checklists gerados — o processo aconteceu, mas a evidência da ferramenta ficou dentro do histórico narrativo.
- G2 lista "TL + PS + DM + QA" como aprovadores, mas poderia ter uma linha de "timebox consolidado de gate paralelo" para deixar o DM com visibilidade do tempo total de aprovação do plan.

### Classificação
**Aprovado com distinção**

---

## Exercício 2.2 — Governança de specs no modelo SDD

### Resumo
Governança completa com ciclo de vida de spec, RFC com numeração global, board funcional por artefato e processo de change management com cascata de impacto downstream. 6 iterações documentadas com decisões rastreáveis. Mesmo limite de D2 por ausência de export do Cowork.

### Scores por Dimensão

| Dimensão | Score | Justificativa |
|----------|-------|---------------|
| D1 — Domínio Conceitual | 3 | Entende SDD como sistema de contratos vivos, não documentos. Cabeçalho YAML como "contrato de máquina" (não apenas documentação) é a nuance certa. Distinção entre Gate (aprovação humana deliberada) e Dep: (dependência técnica) demonstra clareza conceitual que a maioria ignora. |
| D2 — Uso de Ferramentas | 2 | 6 iterações documentadas com decisões rastreáveis e identificação de GitHub Projects como incompatível com repo local. Evidência da ferramenta Cowork é descritiva, sem export. |
| D3 — Qualidade do Entregável | 3 | Board com 15 linhas (por artefato, não por módulo), cabeçalho YAML padronizado, ciclo de vida com condições de entrada e saída, RFC com numeração global, tabela de conteúdo mínimo por artefato e cascata de impacto downstream. Completo, específico ao NovaTech, pronto para uso. |
| D4 — Pensamento Crítico | 3 | Recusou GitHub Projects com argumento técnico preciso (5 dependências antes de funcionar, repo sem remoto). Identificou que DM fora do G2 era cego para estimativas — e corrigiu. Regra de parada (task pausada imediatamente com spec em RFC ativo) é o tipo de detalhe que elimina ambiguidade operacional em equipes reais. |
| D5 — Aplicabilidade ao Projeto | 3 | Estrutura de diretórios alinhada ao Anexo C, slugs dos 5 módulos corretos, referências a `prompts/eval/golden-queries.json`, ADR-0002 e ADR-0004 no contexto de rastreabilidade. |

**Score do exercício: 2.8**

### Verificação de Artefatos Machine-Readable
Board é Markdown estático — correto para esta fase (repo local, sem remoto). Cabeçalho YAML é legível por agentes via MCP filesystem, conforme declarado explicitamente. RFC em `changelog.md` com append é processável por agentes. Nota sobre evolução futura para GitHub Projects é apropriada e não é desconto — é julgamento correto de escopo.

### Pontos Fortes
- Cabeçalho YAML projetado como dado operacional para agentes, não apenas metadado humano — diferença de mentalidade.
- RFC com numeração global (`RFC-AAAA-NNN`) e `rfc-index.md` resolve o problema de colisão entre módulos — foi corrigido iterativamente, não estava no rascunho inicial.
- Critérios de desempate (DM para escopo, TL para técnica, reunião de 30min para ambos) eliminam zona cinzenta sem criar burocracia excessiva.

### Pontos de Melhoria
- O board não tem coluna de "Data do gate" (quando o gate foi passado) — com múltiplos gates paralelos por artefato, rastrear a sequência temporal fica difícil em retrospectiva.
- "DM verifica consistência com os cabeçalhos de spec na weekly" é um processo correto, mas o board não tem mecanismo que sinalize automaticamente divergência — fica dependente de disciplina manual. Para entrega final, documentar como isso poderia ser automatizado (mesmo que não implementado agora) reforçaria D4.

### Classificação
**Aprovado com distinção**

---

## Exercício 2.3 — Seção "Project Management Rules" do AGENTS.md

### Resumo
Seção genuinamente prescritiva e machine-readable, com markers padronizados, gates verificáveis por leitura de campo YAML, critérios binários para abertura de ADR e custódia de conteúdo separada da custódia técnica. 4 iterações com gaps concretos identificados e resolvidos. Mesmo limite de D2 por ausência de export da sessão Claude.

### Scores por Dimensão

| Dimensão | Score | Justificativa |
|----------|-------|---------------|
| D1 — Domínio Conceitual | 3 | Entende a diferença entre AGENTS.md narrativo e prescritivo. A seção "Como verificar" em cada gate (leitura do campo `status:` no YAML) é precisamente o que separa uma regra que um agente pode seguir de uma regra que ele vai interpretar criativamente. |
| D2 — Uso de Ferramentas | 2 | 4 iterações documentadas com gaps concretos identificados e resolvidos. Sem evidência de export ou captura da sessão Claude. |
| D3 — Qualidade do Entregável | 3 | Artefato prescritivo: DEVE/NÃO DEVE com condições verificáveis, markers padronizados com formato exato (`[GATE-1-BLOQUEADO]`, `[ADR-CONFLITO]`, etc.), tabela de idioma por artefato, lista de artefatos protegidos com status que ativam proteção. Um agente consegue seguir sem interpretação. |
| D4 — Pensamento Crítico | 3 | Gap 2 (gate sem ponteiro para verificação de status) é a crítica mais sofisticada do entregável — a maioria dos participantes não percebe que o agente pode "alucinar" o status de um arquivo se a regra não diz onde ler. Gap 3 (trigger de ADR vago) com resolução em 5 critérios binários é exatamente o tipo de reformulação que torna AGENTS.md útil. |
| D5 — Aplicabilidade ao Projeto | 3 | Slugs dos módulos NovaTech listados explicitamente na tabela de nomenclatura. `docs/adr/` referenciado com caminho correto. Disclaimer que aponta para o arquivo do exercício 2.1 mantém rastreabilidade entre artefatos do cenário. |

**Score do exercício: 2.8**

### Verificação de Artefatos Machine-Readable

O artefato é genuinamente prescritivo. Exemplos do que está bom:

- `NÃO DEVE gerar conteúdo de plan.md se status ≠ "Aprovada". Retornar: [GATE-1-BLOQUEADO]...` — ação + condição + output esperado. Agente segue sem ambiguidade.
- `DEVE criar um ADR antes de gerar plan.md quando a decisão atender a ao menos um dos critérios acima` — com 5 critérios binários explícitos.
- `[AGENTS-DESATUALIZADO]: descrever a discrepância e aguardar instrução do Tech Lead` — comportamento de fallback explícito.

Único trecho com risco narrativo: a frase de abertura do bloco 2 usa "decisão arquitetural ou de escopo" como qualificador antes de apresentar os 5 critérios binários. Correto em intenção, mas um agente pode aplicar a frase de abertura de forma inconsistente sem ler o restante do bloco. Os critérios binários resolvem, mas a sequência poderia ser invertida.

### Pontos Fortes
- "Como verificar" em cada gate é o detalhe que mais diferencia este AGENTS.md de entregáveis genéricos — evidência de que o participante entende como agentes processam regras.
- 6 markers padronizados com formato exato evitam que agentes inventem variações do token de sinalização.
- Custódia técnica separada de aprovação de conteúdo por seção resolve um problema de governança real (TL não pode reescrever regras do DM silenciosamente).

### Pontos de Melhoria
- Frase de abertura do bloco 2 poderia apontar diretamente para os critérios binários em vez de usar "decisão arquitetural ou de escopo" como qualificador — consistência com o restante do bloco.
- O disclaimer nos gates aponta para um arquivo externo pelo nome de data (`2026-06-10_exercicio-2.1_...md`). Para produção no repo, o caminho correto seria um path interno (`docs/process/workflow-ai-first.md` ou similar) — arquivo externo ao repo quebra a rastreabilidade do harness.

### Classificação
**Aprovado com distinção**

---

## Score Consolidado

| Exercício | Score | Classificação |
|-----------|-------|---------------|
| 2.1 — Workflow AI First | 2.8 | Aprovado com distinção |
| 2.2 — Governança de Specs | 2.8 | Aprovado com distinção |
| 2.3 — PM Rules AGENTS.md | 2.8 | Aprovado com distinção |
| **Média do Cenário 2** | **2.8** | **Aprovado com distinção** |

---

## Observação Transversal — D2

O único padrão consistente que impediu D2 = 3 nos três exercícios é a ausência de evidência verificável das ferramentas (Cowork, Claude). O processo iterativo está documentado com qualidade — mas "documentar que iterou" e "apresentar o output da iteração como artefato separado" são coisas diferentes para um avaliador.

**Para o Cenário 3:** se houver exercícios com Cowork ou Claude, apresente o export do workspace ou print da sessão como anexo, não apenas o histórico narrativo. É a única mudança necessária para D2 = 3 nos três exercícios.

---

*Avaliado por: Claude (avaliador da Trilha AI First DGS) — 2026-06-11*