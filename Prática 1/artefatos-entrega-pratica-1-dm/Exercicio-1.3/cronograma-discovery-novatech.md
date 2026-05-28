# Cronograma de Discovery — NovaTech
**Modelo AI First · 2 semanas · 4 pessoas DGS · 8h/dia**  
**Data:** 2026-05-28 | **Autor:** DM Marlon Britto / DGS  
**Status:** Rascunho — sujeito a confirmação dos pré-requisitos

---

## Pré-Discovery — Concluir até D-3 (antes do Dia 1)

| Pré-requisito | Responsável | Risco |
|---|---|---|
| Azure AI Services provisionado | NovaTech TI | 🔴 RD01 — bloqueia Intent Phase |
| Acesso às 3 fontes (SharePoint, Confluence, XLSX) | NovaTech TI | 🟡 RD04 — cobertura parcial |
| Agenda de entrevistas confirmada (4 áreas) | DM DGS + NovaTech | 🔴 RD02 — bloqueia entrevistas |
| Pontos focais por área designados | Liderança NovaTech | — |

---

## Semana 1

### Dias 1–2 | Intent Phase — Agentes de IA (paralelo)

| Atividade | Tipo | Responsável | O | M | P | PERT | DP |
|---|---|---|---|---|---|---|---|
| Setup e configuração dos agentes | Setup | Tech Lead | 4h | 8h | 16h | **8,7h** | 2,0 |
| A1: Inventário e mapa de cobertura | Agente IA | Agente IA | 4h | 8h | 16h | **8,7h** | 2,0 |
| A2: Conflitos e contradições ⚡ | Agente IA | Agente IA | 6h | 12h | 24h | **13,0h** | 3,0 |
| A3: Análise estrutural XLSX | Agente IA | Agente IA | 3h | 6h | 12h | **6,5h** | 1,5 |
| A4: Mapa de gaps por domínio | Agente IA | Agente IA | 4h | 8h | 16h | **8,7h** | 2,0 |

> ⚡ A2 é o agente mais lento (PERT 13h) — determina o fim da Intent Phase.
> A1, A2, A3 e A4 rodam em paralelo após o setup.

---

### Dias 2–3 | Gates Humanos (paralelo, 4 pessoas)

| Atividade | Tipo | Responsável | O | M | P | PERT | DP |
|---|---|---|---|---|---|---|---|
| Gate 1: Revisão matriz de cobertura | Gate | DM + TL | 2h | 4h | 8h | **4,3h** | 1,0 |
| Gate 2: Revisão conflitos ⚡ (crítico) | Gate | DM + Analista | 3h | 6h | 12h | **6,5h** | 1,5 |
| Gate 3: Revisão técnica XLSX | Gate | Tech Lead | 2h | 4h | 8h | **4,3h** | 1,0 |
| Gate 4: Revisão mapa de gaps | Gate | DM + Analista | 2h | 4h | 8h | **4,3h** | 1,0 |
| Gate Síntese pré-entrevistas | Gate | DM + TL | 1h | 2h | 4h | **2,2h** | 0,5 |
| Preparação roteiros de entrevista | Prep | DM + UX/PO | 2h | 4h | 8h | **4,3h** | 1,0 |

> ⚡ Gate 2 é o gate mais crítico — não deve ser comprimido. É onde conflitos reais são separados de falsos positivos.
> Gates 1, 3 e 4 rodam em paralelo com 4 pessoas. Gate Síntese ocorre após todos os outros.

---

### Dias 3–5 | Entrevistas com Stakeholders NovaTech (2 tracks paralelos)

| Atividade | Responsável DGS | Foco | O | M | P | PERT | DP |
|---|---|---|---|---|---|---|---|
| Entrevista: Operações | DM + UX/PO | Procedimentos, regras logísticas, conhecimento tácito | 4h | 6h | 12h | **6,7h** | 1,3 |
| Entrevista: Compliance | DM + Analista | Políticas, fonte verdade, gaps regulatórios | 3h | 5h | 10h | **5,5h** | 1,2 |
| Entrevista: Comercial | DM + TL | Regras de frete (XLSX), SLAs, conflitos identificados | 3h | 5h | 10h | **5,5h** | 1,2 |
| Entrevista: Atendimento (usuários) | UX/PO + Analista | Dores reais, fluxo atual, validação meta 2 min | 4h | 8h | 14h | **8,0h** | 1,7 |

> Entrevistas dependem de confirmação de agenda (RD02). Compliance + Comercial podem rodar em paralelo no D4.

---

## Semana 2

### Dias 6–7 | Validação

| Atividade | Responsável | O | M | P | PERT | DP |
|---|---|---|---|---|---|---|
| Validação conflitos c/ donos dos documentos | DM + Analista + NovaTech | 4h | 8h | 16h | **8,7h** | 2,0 |
| Definição de fontes autoritativas por domínio | DM + TL + NovaTech | 3h | 6h | 12h | **6,5h** | 1,5 |

---

### Dias 7–8 | Discovery Técnico

| Atividade | Responsável | O | M | P | PERT | DP |
|---|---|---|---|---|---|---|
| Sessão: Arquitetura RAG + estratégia chunking | Tech Lead | 4h | 8h | 16h | **8,7h** | 2,0 |
| Requisitos pipeline de re-indexação | TL + Analista | 3h | 6h | 12h | **6,5h** | 1,5 |

---

### Dias 9–10 | Consolidação

| Atividade | Responsável | O | M | P | PERT | DP |
|---|---|---|---|---|---|---|
| Síntese do discovery — documento consolidado | DM + Analista | 6h | 12h | 20h | **12,0h** | 2,3 |
| Backlog Sprint 1 + critérios de aceite validados | DM + TL + UX/PO | 4h | 8h | 16h | **8,7h** | 2,0 |

---

## Análise de Confiança — Conclusão em 2 Semanas

**Caminho crítico:** Setup → A2 → Gate 2 → Gate Síntese → Entrevista Atendimento → Validação Conflitos → Arquitetura RAG → Síntese

**PERT do caminho crítico:** ~82h | **Capacidade disponível:** 80h (10 dias × 8h/dia)

| Cenário | Condição | Confiança |
|---|---|---|
| Atual | RD01 (Azure) e RD02 (agenda) em aberto | **~60%** |
| Azure confirmado | RD01 resolvido | ~70% |
| Agenda confirmada | RD02 resolvido | ~72% |
| **Ambos confirmados** | Premissas principais fechadas | **~82%** |
| Ambos + acesso fontes | RD01 + RD02 + RD04 fechados | **~85%** |

---

## Riscos do Discovery (Matriz DB1)

| ID | Risco | Prob. | Impacto | Score | Resposta |
|---|---|---|---|---|---|
| RD01 | Azure não provisionado no início | 4 — High | 4 — High | **16 🔴** | Confirmar D-3 |
| RD02 | Disponibilidade stakeholders incerta | 4 — High | 4 — High | **16 🔴** | Confirmar D-3 |
| RD03 | Alto índice de falsos positivos agentes | 3 — Moderate | 3 — Moderate | **9 🟡** | Tempo adequado no Gate 2 |
| RD04 | Acesso às fontes bloqueado ou parcial | 3 — Moderate | 3 — Moderate | **9 🟡** | Solicitar acesso D-3 |

---

*PERT = (O + 4M + P) / 6 | DP = (P - O) / 6*  
*Documento gerado com suporte do Manager Assistant — DGS AI First*  
*[RASCUNHO — revisar antes de apresentar ao cliente ou à diretoria]*