# Avaliação — Cenário 3 | Delivery Manager
**Programa:** Trilha de Certificação AI First — DGS / DB1 Global Software
**Participante:** Marlon Britto
**Data:** 2026-06-27

---

## Exercício 3.1 — Critérios de go-live com harness de governança

### Resumo
Entregável excepcionalmente acima do esperado para o nível do cenário 3. O participante não apenas cumpriu os critérios do exercício — criou um framework B1–B4 para justificar classificações, expandiu o HITL de um único gatilho (confiança) para um modelo 2×2 (confiança × criticidade com taxonomia T-01 a T-06), e produziu um plano de rollback com 3 níveis de ação, SLAs diferenciados por contexto e protocolo de reativação. O histórico de iterações documenta pensamento crítico genuíno — o DM questionou premissas do assistente e forçou refinamentos não solicitados.

### Scores por Dimensão

| Dimensão | Score | Justificativa |
|----------|-------|---------------|
| D1 — Domínio Conceitual | 3 | Structured output entendido como mecanismo de rejeição programática (V2: `response_validator.ts` rejeita resposta sem `source_document`), não apenas como formato. HITL entendido em duas dimensões independentes — confiança e criticidade — com impacto de segurança e legal explicitado (T-01: ANTT, risco real à segurança + violação legal). Framework B1–B4 demonstra domínio de governança, não apenas execução. |
| D2 — Uso de Ferramentas | 3 | Claude usado com múltiplas iterações documentadas (5 iterações com refinamentos substantivos). Claude Cowork evidenciado pelo artefato HTML entregue. O que eleva a nota: o participante não aceitou o output acriticamente — na Iteração 5, questionou a proposta inicial de HITL e forçou a criação do modelo 2×2 e da taxonomia T-01–T-06. |
| D3 — Qualidade do Entregável | 3 | 22 critérios BLOQUEANTES organizados por camada, todos com classificação base (B1–B4), responsável e data-alvo. Dashboard HTML entregue com status visual. Plano de rollback com 3 níveis (L1/L2/L3), 6 sinais de alerta com thresholds, cadeia de decisão DM→TL→QA e protocolo de reativação explícito. Tudo acionável — nenhum "avaliar a situação". |
| D4 — Pensamento Crítico | 3 | Identificou 4 armadilhas que o exercício não explicitou: (1) demo ≠ go-live como premissa de gestão (P1); (2) HITL de confiança é insuficiente — confiança alta com fonte não confiável é o pior cenário (T-06 e Iteração 5); (3) dependência externa NovaTech para HITL pode inviabilizar a data (P2 + P3, registrada como risco com fallback); (4) oncall único TL fora do horário comercial é risco operacional aceito, não ignorado (P4). |
| D5 — Aplicabilidade ao Projeto | 3 | ADR-0002 (histórico 3 turnos) e ADR-0003 (metadado de vigência, 12 documentos contraditórios) referenciados e mapeados para critérios específicos (C1, C2, V6). Guardrails do cenário 2 (DEVE/NÃO DEVE/QUANDO EM DÚVIDA) referenciados como critério bloqueante (C3). Violação de AGENTS.md pelo módulo Copilot mapeada para dois critérios (T4 e G1). Auditoria estendida a todos os módulos Copilot (G4) — não apenas o feedback, ampliando o escopo do problema original. |

**Score do exercício: 3.0**

### Verificação de Armadilhas
O exercício 3.1 não lista armadilhas formais no enunciado, mas o participante identificou proativamente situações que a maioria ignoraria: HITL com alta confiança em fonte não confiável (T-06), dependência externa NovaTech como bloqueante não técnico, e o risco de o fallback de tópico crítico gerar expectativa sem entrega (P3). Nenhuma omissão identificada.

### Pontos Fortes
1. **Taxonomia T-01–T-06:** Sair do HITL genérico e criar critérios específicos baseados nos documentos reais da NovaTech (POL-001-B, SLA-2024-C, PROC-042 vs PROC-042-v2) demonstra que o participante leu e integrou os anexos — não trabalhou no vácuo.
2. **Plano de rollback com 3 níveis graduados:** L1 (alerta) → L2 (degradação controlada, bot offline, query endpoint ativo para diagnóstico) → L3 (shutdown completo) com SLAs diferenciados por contexto (demo vs pós go-live) é operacionalmente superior ao típico "desligar e investigar".
3. **Premissas explícitas e rastreáveis:** Registrar P1–P4 como dependências externas e riscos aceitos, em vez de silenciar incertezas, demonstra maturidade de gestão — o entregável é honesto sobre o que não está resolvido.

### Pontos de Melhoria
1. **V4 como critério binário:** "Taxa de alucinação = 0% após implementação do structured output" é conceitualmente correto, mas irrealista como critério de go-live. Structured output elimina respostas sem `source_document`, não alucinação em sentido amplo. Um threshold (ex: < 2% de respostas com `source_document` não verificável nos golden queries) seria mais defensável e rastreável.
2. **G2a e G2b sem critério de gate:** Estão marcados como "A confirmar" com dependência NovaTech. O entregável registra o risco mas não define o que acontece se NovaTech não confirmar supervisor até D+7 — a decisão de aceitar ir ao ar sem HITL crítico, ou de bloquear o go-live, precisa ser explícita antes da demo.

### Classificação
**Aprovado com distinção** (3.0)

---

## Exercício 3.2 — Plano de observabilidade e melhoria contínua

### Resumo
Entregável estruturalmente completo e operacionalmente maduro. O participante cobriu todas as 4 dimensões de métricas, expandiu para 6 alertas com justificativa, e criou um feedback loop com 4 etapas, classificação por tipo de causa (DOC/CHUNK/PROMPT/THRESH) e SLAs por etapa. Destaque para a decisão de produzir dois templates (estratégico e tático) com públicos distintos — não pedido explicitamente, mas acionado pela triagem antes de escrever.

### Scores por Dimensão

| Dimensão | Score | Justificativa |
|----------|-------|---------------|
| D1 — Domínio Conceitual | 3 | "Revisão crítica aplicada a monitoramento" entendida como ciclo completo: coleta → triagem com causa raiz → correção no sistema → confirmação ao atendente. A separação de M10 (RAG gap = problema documental) e M11 (HITL não respondido = problema de processo) demonstra que o participante entende que as mesmas métricas têm ações corretivas em domínios diferentes. |
| D2 — Uso de Ferramentas | 3 | 5 iterações documentadas com decisões rastreáveis. Claude Cowork evidenciado pelos dois artefatos HTML entregues (estratégico e tático). O participante forçou triagem antes do rascunho (Iteração 1) — público, cadência e ciclo visível foram definidos antes de qualquer escrita, não após. |
| D3 — Qualidade do Entregável | 3 | Catálogo com 12 métricas cobrindo as 4 dimensões, 6 alertas com thresholds numéricos e janelas de tempo, feedback loop com classificação de causa e SLAs por etapa, dois templates HTML prontos para uso. O template tático inclui backlog da próxima sprint com tipo de origem do item (feedback, alerta, RAG gap) — conecta monitoramento a ação. |
| D4 — Pensamento Crítico | 3 | Identificou que o feedback loop automático depende de O5 (DESEJÁVEL pós go-live) e definiu operação manual até lá, sem silenciar a dependência (P1). Identificou que "cobertura da base" é métrica de corresponsabilidade — a DGS não pode melhorar sozinha (P3, com implicação explícita no relatório estratégico). Expandiu de 3 para 6 alertas com justificativa para cada adição (Iteração 4). |
| D5 — Aplicabilidade ao Projeto | 3 | M5 (accuracy golden queries) referencia a meta contratual de 80% mencionada no cenário. O1 (logs estruturados) do Exercício 3.1 usado como fonte das métricas técnicas e de conteúdo — os exercícios estão integrados. Alertas Azure Monitor → Teams herdados do rollback e expandidos para o plano de observabilidade. A6 referencia os SLAs de G2a e G2b definidos no 3.1 (30 min e 2h) para os thresholds de alerta. |

**Score do exercício: 3.0**

### Verificação de Armadilhas
O exercício 3.2 não lista armadilhas formais. O participante identificou a armadilha implícita de criar feedback loop sem definir o que acontece quando O5 não está disponível — operação manual documentada em P1 em vez de assumir infraestrutura inexistente.

### Pontos Fortes
1. **Dois templates com públicos distintos:** A triagem inicial evitou o erro padrão de criar um único relatório denso ou um único relatório superficial. O executivo NovaTech recebe 4 KPIs e semáforo; o time DGS recebe métricas por dimensão, status de alertas, painel de feedback e backlog da sprint.
2. **A6 como alerta proativo de processo:** Alertar quando o ticket HITL atinge 80% do SLA — antes de vencê-lo — é uma decisão operacionalmente correta que a maioria dos participantes não alcançaria. Integra o plano de observabilidade com a governança HITL do 3.1.
3. **Classificação DOC/CHUNK/PROMPT/THRESH no feedback loop:** Triagem por causa raiz antes de entrar no backlog evita que problemas documentais (responsabilidade NovaTech) entrem na sprint técnica (responsabilidade DGS) — separação de ownership operacional correta.

### Pontos de Melhoria
1. **M8 sem alerta:** Se o `response_validator.ts` começa a rejeitar volume alto de respostas, indica degradação do modelo ou alteração de schema. "Meta = 0%" está correto, mas sem threshold de alerta o desvio só aparece no relatório semanal. Um A7 simples (validator rejection rate > 5% em 1h) fecharia o ciclo.
2. **Cadência de golden queries não especificada no catálogo:** A5 dispara "após batch semanal", mas M5 não especifica quando o batch roda. Para o template tático ser acionável, a cadência precisa estar explícita (ex: toda sexta-feira, QA roda o batch antes do fechamento do relatório).

### Classificação
**Aprovado com distinção** (3.0)

---

## Score Final do Cenário 3

| Exercício | Score |
|-----------|-------|
| 3.1 — Critérios de go-live com harness de governança | 3.0 |
| 3.2 — Plano de observabilidade e melhoria contínua | 3.0 |
| **Score do cenário** | **3.0** |

**Classificação final: Aprovado com distinção**

O diferencial foi consistente nos dois exercícios: triagem antes de rascunho, pensamento crítico aplicado às próprias premissas (não apenas ao problema dado), e integração genuína com artefatos dos cenários anteriores. Os únicos gaps são pontuais e não impactariam a operação — V4 com threshold mais realista e M8 com alerta são melhorias incrementais, não correções necessárias.