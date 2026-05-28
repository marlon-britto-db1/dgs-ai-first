# Plano de Discovery — NovaTech
**Projeto:** Assistente de Documentação Interna  
**Cliente:** NovaTech | **Setor:** Logística  
**Contratante:** DB1 Global Software (DGS)  
**Data:** 2026-05-28 | **Autor:** DM Marlon Britto  
**Modelo:** AI First — Intent Phase + Human Discovery  
**Status:** Aprovado para execução

---

## Visão Geral

O discovery segue o modelo AI First da DGS, onde agentes especializados analisam a documentação existente **antes** das entrevistas com stakeholders. Isso transforma as entrevistas: em vez de o stakeholder explicar o que existe, ele valida e prioriza o que os agentes já mapearam.

O discovery está estruturado em três camadas sequenciais com dependências explícitas:

1. **Intent Phase (Agentes)** — análise automatizada das 3 fontes de conhecimento
2. **Human Discovery** — entrevistas e validações informadas pelo output dos agentes
3. **Consolidação** — síntese, decisões de arquitetura e entrada para o Sprint 1

**Princípio fundamental:** Agentes produzem inputs tipados e rastreáveis para decisão humana. Cada agente entrega um output estruturado com fonte citável. Nenhum output de agente avança para a próxima fase sem gate humano de validação.

---

## Fase 0 — Pré-Discovery

Atividades que precisam estar concluídas **antes do Dia 1**. Se não estiverem, o cronograma de 2 semanas não é viável conforme planejado.

| Pré-requisito | Responsável | Prazo | Risco se não cumprido |
|---|---|---|---|
| Azure AI Services provisionado e acessível | NovaTech (TI) | D-3 | Intent Phase não inicia — RD01 🔴 |
| Acesso de leitura às 3 fontes (SharePoint, Confluence, pasta de rede) | NovaTech (TI) | D-3 | Cobertura parcial dos agentes — RD04 🟡 |
| Agenda de entrevistas confirmada (4 áreas) | DM (DGS) + NovaTech | D-3 | Entrevistas não ocorrem na janela planejada — RD02 🔴 |
| Ponto focal por área designado (Operações, Compliance, Comercial, Atendimento) | NovaTech | Kickoff | Entrevistas sem interlocutor validado |
| Lista de documentos críticos por área (se existir) | NovaTech | Dia 1 | Agentes priorizam sem contexto de negócio |

---

## Semana 1 — Intent Phase + Preparação Humana

### Dias 1–2 | Agentes de IA (Intent Phase)

Os 4 agentes rodam em paralelo após o setup inicial. A janela de execução é de 1,5 a 2 dias considerando volume de 1.250 documentos/páginas.

---

#### Setup e Configuração dos Agentes
**Responsável:** Tech Lead | **Dependência:** Azure provisionado + acesso às fontes

Configuração das conexões com SharePoint, Confluence e pasta de rede. Validação de permissões de leitura. Definição dos parâmetros de análise (domínios esperados, tipos de conteúdo, critérios de conflito).

> Esta é a única atividade sequencial antes dos agentes — se o setup travar, toda a Intent Phase atrasa.

---

#### Agente A1 — Inventário e Mapa de Cobertura
**Responsável:** Agente de IA | **Input:** Acesso às 3 fontes | **Roda em paralelo com A2, A3, A4**

Cataloga todos os documentos acessíveis. Extrai metadados: título, fonte, área responsável, data de última atualização, formato, tamanho. Classifica por domínio de negócio (procedimentos, compliance, SLA, frete, segurança, devoluções, reclamações).

**Output:** Matriz de cobertura — `domínio × fonte × qtd docs × última atualização × flag de qualidade`

**Limitação:** Distingue "documento existe" de "documento ausente". Não distingue "documento correto" de "documento errado".

---

#### Agente A2 — Detecção de Conflitos e Contradições
**Responsável:** Agente de IA | **Input:** Corpus documental do A1 | **Roda em paralelo**

Cruza documentos que cobrem o mesmo tema entre fontes distintas. Detecta contradições semânticas — não apenas diferenças de palavras. Sinaliza pares de documentos com versões divergentes sobre a mesma regra de negócio.

**Output:** Registro de conflitos — `par de documentos, tópico, trechos contraditórios, severidade estimada`

**Limitação:** Gera falsos positivos. Dois documentos podem soar contraditórios mas se aplicar a contextos distintos. A taxa de falso positivo tende a ser alta em bases desorganizadas.

---

#### Agente A3 — Análise Estrutural dos XLSX
**Responsável:** Agente de IA | **Input:** Arquivos XLSX da pasta de rede | **Roda em paralelo**

Analisa cada planilha: identifica estrutura de tabela, linhas de cabeçalho, células mescladas, dependências entre abas, referências cruzadas. Produz score de viabilidade de extração por arquivo.

**Output:** Avaliação técnica por arquivo — `estrutura (simples/complexa/fórmula-dependente/referência-cruzada), abordagem recomendada, flags de revisão manual`

**Limitação:** Não interpreta lógica de negócio em fórmulas. Não valida se valores numéricos estão corretos conforme regras da NovaTech.

---

#### Agente A4 — Mapa de Gaps por Domínio
**Responsável:** Agente de IA | **Input:** Matriz de cobertura (A1) + domínios esperados | **Roda em paralelo**

Cruza o que existe contra o que deveria existir. Gera lista priorizada de lacunas por impacto de negócio.

**Output:** Relatório de gaps — `domínio, conteúdo ausente, severidade estimada, área provável responsável`

**Limitação:** Detecta gaps apenas em relação ao modelo de referência. Não detecta gaps de qualidade — conteúdo que existe mas está errado ou incompleto.

---

### Dias 2–3 | Gates Humanos de Validação

Gates rodam em paralelo com 4 pessoas disponíveis. O Gate 2 é o mais crítico e mais demorado — não deve ser comprimido para ganhar tempo.

---

#### 🚦 Gate 1 — Revisão da Matriz de Cobertura
**Responsável:** DM + Tech Lead | **Input:** Output A1

Perguntas obrigatórias: O escopo está completo? Há fontes que não conseguimos acessar? As classificações por domínio fazem sentido? Há categorias obviamente ausentes?

**Critério de aprovação:** DM confirma que a matriz representa adequadamente o universo documental do projeto.

---

#### 🚦 Gate 2 — Revisão do Registro de Conflitos
**Responsável:** DM + Analista | **Input:** Output A2

Perguntas obrigatórias: Quais conflitos são reais vs. falsos positivos? Quais têm impacto operacional alto? Qual área é responsável por cada conflito real?

**Critério de aprovação:** Lista de conflitos reais, priorizada por impacto, pronta para confrontar nas entrevistas. Esta lista é um dos inputs mais valiosos das entrevistas.

---

#### 🚦 Gate 3 — Revisão Técnica dos XLSX
**Responsável:** Tech Lead | **Input:** Output A3

Perguntas obrigatórias: Quais arquivos podem ser processados automaticamente? Quais precisam de chunking manual? Algum precisa de transformação estrutural antes da ingestão?

**Critério de aprovação:** TL classifica cada arquivo com decisão técnica de tratamento. Arquivos de alto risco são priorizados para entrevista com área Comercial.

---

#### 🚦 Gate 4 — Revisão do Mapa de Gaps
**Responsável:** DM + Analista | **Input:** Output A4

Perguntas obrigatórias: Os gaps fazem sentido operacionalmente? Há gaps implícitos que o agente não viu? Qual o gap mais crítico para o time de atendimento?

**Critério de aprovação:** Lista de gaps validada, pronta para informar os roteiros de entrevista.

---

#### 🚦 Gate Síntese — Pré-Entrevistas
**Responsável:** DM + Tech Lead | **Input:** Outputs dos Gates 1–4

Sessão interna de 2h: consolidação dos 4 gates. Saída: as 5 perguntas obrigatórias por área que as entrevistas precisam responder. Sem este gate, as entrevistas correm o risco de ser genéricas.

---

#### Preparação dos Roteiros de Entrevista
**Responsável:** DM + UX/PO | **Input:** Gate Síntese

Roteiro específico por área (Operações, Compliance, Comercial, Atendimento), baseado nos gaps e conflitos validados pelos agentes.

---

### Dias 3–5 | Entrevistas com Stakeholders

Entrevistas rodam em paralelo com 4 pessoas disponíveis (2 tracks simultâneos). Dependem da confirmação de agenda como pré-requisito.

| Entrevista | Responsável DGS | Objetivo principal |
|---|---|---|
| Operações | DM + UX/PO | Procedimentos, regras logísticas, conhecimento tácito |
| Compliance | DM + Analista | Políticas regulatórias, quem é a fonte verdade |
| Comercial | DM + TL | Regras de frete (XLSX), tabelas de SLA, conflitos detectados |
| Atendimento (usuários finais) | UX/PO + Analista | Dores reais, fluxo de busca atual, validação da meta de 2 min |

---

## Semana 2 — Validação + Arquitetura + Consolidação

### Dias 6–7 | Validação com Stakeholders

**Validação de conflitos com donos dos documentos**
Responsável: DM + Analista + representantes NovaTech

Confronta os conflitos reais identificados no Gate 2 com os responsáveis por cada documento. Objetivo: resolver quem tem razão e documentar a decisão. Esta atividade produz o insumo para a ação de mitigação do R01.

**Definição de fontes autoritativas por tipo de conteúdo**
Responsável: DM + TL + NovaTech

Para cada domínio de conteúdo (compliance, SLA, frete, procedimentos), define qual fonte é a verdade oficial. Decisão documentada e assinada pelos responsáveis de área. Sem isso, o pipeline de ingestão não tem como desempatar conflitos.

---

### Dias 7–8 | Discovery Técnico

**Sessão de arquitetura RAG e estratégia de chunking**
Responsável: Tech Lead

Define as decisões técnicas de arquitetura baseadas no que foi descoberto: estratégia de chunking por tipo de documento (PDF/DOCX vs. HTML/Wiki vs. XLSX), modelo de embedding, configuração do vector store, abordagem de retrieval.

**Requisitos do pipeline de re-indexação**
Responsável: TL + Analista

Define os requisitos do pipeline automático: frequência por fonte (semanal para Confluence, mensal para SharePoint e pasta de rede), gatilhos, monitoramento de falhas, responsável operacional na NovaTech.

---

### Dias 9–10 | Consolidação

**Síntese do discovery**
Responsável: DM + Analista

Documento consolidado com todos os achados: mapa de cobertura final, conflitos resolvidos, fontes autoritativas definidas, gaps priorizados, decisões técnicas registradas, premissas validadas.

**Backlog Sprint 1 + critérios de aceite validados**
Responsável: DM + TL + UX/PO

Backlog priorizado para o primeiro sprint de desenvolvimento. Critérios de aceite para o go-live validados com NovaTech (os 3 KPIs do one-pager mais quaisquer adições identificadas no discovery).

---

## Tabela PERT Completa

| # | Atividade | Responsável | O (h) | M (h) | P (h) | PERT (h) | DP | Var |
|---|---|---|---|---|---|---|---|---|
| 01 | Setup e config agentes | TL | 4 | 8 | 16 | 8,7 | 2,0 | 4,0 |
| 02 | A1: Inventário e cobertura | Agente IA | 4 | 8 | 16 | 8,7 | 2,0 | 4,0 |
| 03 | A2: Conflitos e contradições | Agente IA | 6 | 12 | 24 | 13,0 | 3,0 | 9,0 |
| 04 | A3: Análise XLSX | Agente IA | 3 | 6 | 12 | 6,5 | 1,5 | 2,3 |
| 05 | A4: Gaps por domínio | Agente IA | 4 | 8 | 16 | 8,7 | 2,0 | 4,0 |
| 06 | Gate 1: Revisão cobertura | DM + TL | 2 | 4 | 8 | 4,3 | 1,0 | 1,0 |
| 07 | Gate 2: Revisão conflitos | DM + Analista | 3 | 6 | 12 | 6,5 | 1,5 | 2,3 |
| 08 | Gate 3: Revisão XLSX técnica | TL | 2 | 4 | 8 | 4,3 | 1,0 | 1,0 |
| 09 | Gate 4: Revisão gaps | DM + Analista | 2 | 4 | 8 | 4,3 | 1,0 | 1,0 |
| 10 | Gate Síntese pré-entrevistas | DM + TL | 1 | 2 | 4 | 2,2 | 0,5 | 0,3 |
| 11 | Preparação roteiros | DM + UX/PO | 2 | 4 | 8 | 4,3 | 1,0 | 1,0 |
| 12 | Entrevista: Operações | DM + UX/PO | 4 | 6 | 12 | 6,7 | 1,3 | 1,7 |
| 13 | Entrevista: Compliance | DM + Analista | 3 | 5 | 10 | 5,5 | 1,2 | 1,4 |
| 14 | Entrevista: Comercial | DM + TL | 3 | 5 | 10 | 5,5 | 1,2 | 1,4 |
| 15 | Entrevista: Atendimento | UX/PO + Analista | 4 | 8 | 14 | 8,0 | 1,7 | 2,9 |
| 16 | Validação conflitos c/ donos | DM + Analista | 4 | 8 | 16 | 8,7 | 2,0 | 4,0 |
| 17 | Definição fontes autoritativas | DM + TL + NovaTech | 3 | 6 | 12 | 6,5 | 1,5 | 2,3 |
| 18 | Sessão arquitetura RAG | TL | 4 | 8 | 16 | 8,7 | 2,0 | 4,0 |
| 19 | Requisitos pipeline re-indexação | TL + Analista | 3 | 6 | 12 | 6,5 | 1,5 | 2,3 |
| 20 | Síntese do discovery | DM + Analista | 6 | 12 | 20 | 12,0 | 2,3 | 5,3 |
| 21 | Backlog Sprint 1 + critérios | DM + TL + UX/PO | 4 | 8 | 16 | 8,7 | 2,0 | 4,0 |

**PERT = (O + 4M + P) / 6 | DP = (P - O) / 6 | Variância = DP²**

---

## Análise de Confiança para Conclusão em 2 Semanas

**Caminho crítico:** Setup → A2 (agente mais lento) → Gate 2 (gate mais demorado) → Gate Síntese → Entrevistas (Atendimento como maior bloco) → Validação → Arquitetura RAG → Síntese

**PERT do caminho crítico:** ~82h | **Capacidade disponível:** 80h (10 dias × 8h)

O cronograma de 2 semanas é tecnicamente viável — o esforço cabe na janela. O risco está nas **dependências externas**, não no volume de trabalho.

| Cenário | Condição | Confiança |
|---|---|---|
| **Atual** | RD01 (Azure) e RD02 (agenda) em aberto | **~60%** |
| Azure confirmado (RD01 resolvido) | +10pp | ~70% |
| Agenda confirmada (RD02 resolvido) | +12pp | ~72% |
| **Ambos confirmados** | Premissas principais fechadas | **~82%** |
| Ambos + acesso às fontes confirmado (RD04) | Três premissas fechadas | **~85%** |

> **Para comunicar à diretoria:** A confiança de 60% não é um sinal de cronograma mal dimensionado — é o reflexo de dois pré-requisitos ainda abertos. Confirmando Azure e agenda até D-3, a confiança sobe para 82%, nível adequado para comprometer o prazo.

---

## Riscos do Discovery

| ID | Risco | Prob. | Impacto | Score DB1 | Resposta |
|---|---|---|---|---|---|
| RD01 | Azure não provisionado no início | High (4) | High (4) | 16 🔴 | Mitigate — confirmar D-3 |
| RD02 | Disponibilidade stakeholders incerta | High (4) | High (4) | 16 🔴 | Mitigate — confirmar D-3 |
| RD03 | Alto índice de falsos positivos nos agentes | Moderate (3) | Moderate (3) | 9 🟡 | Mitigate — tempo adequado no Gate 2 |
| RD04 | Acesso às fontes bloqueado ou parcial | Moderate (3) | Moderate (3) | 9 🟡 | Mitigate — solicitar acesso D-3 |

---

## O que a NovaTech Precisa Fornecer

| Entregável | Responsável NovaTech | Prazo | Impacto se atrasado |
|---|---|---|---|
| Azure AI Services provisionado | TI | D-3 antes do início | Intent Phase não inicia |
| Acesso de leitura: SharePoint | TI | D-3 | Cobertura incompleta do A1 e A2 |
| Acesso de leitura: Confluence | TI | D-3 | Cobertura incompleta do A1 e A2 |
| Acesso de leitura: pasta de rede (XLSX) | TI | D-3 | A3 não executa |
| Agenda de entrevistas confirmada | Ponto focal NovaTech + DM DGS | D-3 | Entrevistas saem da janela de 2 semanas |
| Ponto focal por área (4 áreas) | Liderança NovaTech | Kickoff | Entrevistas sem interlocutor qualificado |
| Lista de documentos críticos por área | Responsáveis de área | Dia 1 (opcional) | Agentes priorizam sem contexto de negócio |
| Disponibilidade para sessões de validação (Dias 6–7) | Donos dos documentos | Confirmado na entrevista | Fontes autoritativas não definidas no prazo |

---

*Documento gerado com suporte do Manager Assistant — DGS AI First*  
*[RASCUNHO — revisar antes de apresentar ao cliente ou à diretoria]*