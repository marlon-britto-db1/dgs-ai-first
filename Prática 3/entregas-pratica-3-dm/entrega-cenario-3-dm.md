#### Exercício 3.1 — Critérios de go-live com harness de governança

**Projeto:** NovaTech Assistant — Assistente RAG de documentação interna
**Fase:** Cenário 3 — Harness de governança e go-live
**Data:** 2026-06-27
**Demo para diretoria NovaTech:** 2026-07-11 (D+14)
**Elaborado por:** Delivery Manager (com apoio de Manager Assistant — DGS AI First Trail)

---

## Premissas

| # | Premissa |
|---|---|
| P1 | **Demo ≠ Go-live:** A demo para a diretoria em D+14 é um gate de aprovação, não o evento de go-live. Critérios BLOQUEANTES devem estar verdes antes da demo. Critérios com data-alvo "go-live" têm prazo a definir após aprovação da diretoria. |
| P2 | **HITL via supervisor NovaTech (confiança baixa):** O ponto de human-in-the-loop para respostas com `confidence_score < 0,50` depende de NovaTech indicar um supervisor responsável e do canal de notificação via Teams estar operacional. Esta é uma dependência externa — aparece no dashboard com responsável "NovaTech" e data a confirmar. |
| P3 | **HITL via supervisor NovaTech (tópico crítico):** A mensagem de fallback "Não consigo responder sobre este tópico no momento. Um especialista entrará em contato." pressupõe que a NovaTech possui um processo ativo de retorno ao atendente. Sem esse processo, a mensagem gera expectativa sem entrega — o atendente fica aguardando um contato que não vem. **Risco registrado:** a existência desse processo precisa ser confirmada pela NovaTech antes do go-live. Enquanto não confirmado, o fallback de tópicos críticos retorna "Não consigo responder sobre este tópico. Consulte a documentação oficial ou o ramal responsável." |
| P4 | **Oncall fora do horário comercial:** O TL é o único responsável por alertas P1 fora do horário comercial. Não há rotação com Dev Sênior. Isso aumenta o risco de tempo de resposta degradado em fins de semana e feriados — registrado como risco operacional para o período pós go-live. |

---

## Framework de classificação: Bloqueante vs Desejável

Um critério é **BLOQUEANTE** se atender a pelo menos UMA destas condições:

| Código | Condição | Exemplo no projeto |
|---|---|---|
| **B1** | Sua ausência pode causar dano direto ao atendente ou ao cliente final (informação incorreta sem aviso, exposição de dados sensíveis) | Alucinação sem structured output; logging de PII no módulo de feedback |
| **B2** | Sua ausência impede o sistema de cumprir sua função principal | Bot Teams offline; query endpoint sem retorno |
| **B3** | Sua ausência contradiz ADR aceito, guardrail do AGENTS.md ou compromisso contratual com NovaTech | ADR-0003 não implementado; system prompt sem guardrails do cenário 2 |
| **B4** | Sua ausência impede detectar ou diagnosticar falhas em produção | Sem logs estruturados não há como investigar erros |

Um critério é **DESEJÁVEL** se sua ausência não ativa nenhuma condição acima — reduz qualidade, velocidade ou visibilidade, mas o sistema opera com segurança e pode ser implementado após go-live sem risco.

---

## Taxonomia de tópicos críticos

Tópicos que ativam HITL obrigatório **independente do confidence_score**. Definidos a partir da base documental real da NovaTech.

| Código | Categoria | Exemplos de query | Base documental | Motivo da criticidade |
|---|---|---|---|---|
| T-01 | **Cargas perigosas** | "posso devolver explosivos?", "carga ANTT classe 2", "frete expresso perigosa" | POL-001-B, FAQ-32 | Regulatório (ANTT). Resposta errada = risco real à segurança + violação legal |
| T-02 | **SLA contratual e penalidades** | "qual meu SLA?", "segunda violação de SLA", "incidente crítico Gold" | SLA-2024-C, SLA-2024-E | Compromisso contratual com impacto financeiro direto. Crédito 5–10% sobre o frete |
| T-03 | **Incidente crítico** | "carga de R$ 200k sumiu", "rastreamento parado 7h", "risco de segurança" | SLA-2024-D | Critério formal do documento — qualquer dessas situações tem SLA de 30min (Gold) |
| T-04 | **Frete especial — documentos contraditórios** | "multiplicador para Nordeste", "fator de peso 2000kg", "prazo frete especial" | PROC-042 vs PROC-042-v2 | Dois documentos com valores diferentes — modelo pode mixar v1 e v2 na mesma resposta |
| T-05 | **Reembolso e responsabilidade financeira** | "quem paga o frete reverso?", "prazo expirado ainda posso devolver?", "cálculo de crédito" | POL-001-D, SLA-2024-E | Impacto financeiro direto no cliente — erro gera conflito contratual |
| T-06 | **Fonte exclusivamente FAQ informal** | qualquer resposta onde o único chunk recuperado seja FAQ-38 (carga danificada) ou FAQ-32 (frete expresso perigosa) | FAQ-Atendimento | Documento marcado "NÃO validado por Compliance". Alta confiança aparente + fonte não confiável = pior cenário |

> **Nota sobre T-06:** É um sinalizador de qualidade da fonte, não um tópico de negócio. O modelo pode responder com `confidence_score = 0,85` porque encontrou chunk relevante, mas a fonte é informal. T-06 e T-01 a T-05 são sinais independentes — cada um ativa HITL sozinho.

---

## Entrega 1 — Critérios de go-live por camada do harness

### Camada 1 — Tool Orchestration

*Coordenação de ferramentas e agentes que compõem o sistema.*

| # | Critério | Classificação | Base | Status | Responsável | Data-alvo |
|---|---|---|---|---|---|---|
| T1 | Pipeline de ingestão processa os 847 documentos sem erro e indexa no Azure AI Search | BLOQUEANTE | B2 | 🟢 | TL | — |
| T2 | Query endpoint POST retorna HTTP 200 com JSON válido contendo os campos obrigatórios do structured output | BLOQUEANTE | B2 | 🟡 | TL | D+7 |
| T3 | Bot do Teams envia e recebe mensagens no canal correto em staging (5 atendentes-piloto) | BLOQUEANTE | B2 | 🟢 | TL | — |
| T4 | Feedback API operacional e em conformidade com AGENTS.md: Zod validation ativo, sem logging de dados sensíveis | BLOQUEANTE | B1 + B3 | 🔴 | Dev Sênior | D+5 |
| T5 | Timeout handling: se Azure AI Search não responder em 5s, sistema retorna mensagem de indisponibilidade em vez de erro genérico | DESEJÁVEL | — | 🔴 | Dev Pleno | Go-live |

**Situação atual:** 2 de 4 critérios BLOQUEANTES verdes. T4 é o item mais crítico — violação de AGENTS.md confirmada (sem Zod, logging de dados sensíveis do atendente).

---

### Camada 2 — Verification Loops

*Verificação automática de outputs antes de chegarem ao usuário.*

| # | Critério | Classificação | Base | Status | Responsável | Data-alvo |
|---|---|---|---|---|---|---|
| V1 | Structured output implementado: resposta DEVE conter `answer`, `source_document`, `confidence_score`, `last_updated` | BLOQUEANTE | B1 | 🔴 | TL + Dev Sênior | D+7 |
| V2 | `response_validator.ts` rejeita programaticamente respostas sem `source_document` preenchido | BLOQUEANTE | B1 | 🔴 | Dev Sênior | D+7 |
| V3 | Faixas de confiança ativas: ≥ 0,80 → resposta normal; 0,50–0,79 → resposta com aviso de confiança; < 0,50 → HITL ou "não encontrei" | BLOQUEANTE | B1 | 🔴 | TL | D+9 |
| V4 | Taxa de alucinação (respostas sem `source_document` verificável) = 0% após implementação do structured output | BLOQUEANTE | B1 | 🔴 | TL | D+10 |
| V5 | Golden queries com ≥ 80% de accuracy — conforme meta do one-pager contratual | BLOQUEANTE | B3 | 🟡 | QA | D+10 |
| V6 | `last_updated` do documento exposto em todas as respostas (metadado de vigência — ADR-0003) | BLOQUEANTE | B1 + B3 | 🟡 | Dev Sênior | D+7 |
| V7 | **Classificador de intenção ativo:** antes do RAG, classifica a query contra a taxonomia T-01 a T-06 e inclui `is_critical: true` no payload quando há match. Pré-requisito do G2b. | BLOQUEANTE | B1 | 🔴 | TL | D+9 |

**Situação atual:** 0 de 7 critérios verdes. V7 é novo — habilita o HITL por criticidade de tópico. Encadeamento: V1 → V2 → V3 → V4. V7 pode ser desenvolvido em paralelo com V1.

**Tratamento das 12% de respostas incorretas:**

| Tipo de falha | Tratamento | Critério que resolve |
|---|---|---|
| Alucinação (inventa informação) | Structured output rejeita resposta sem `source_document` | V1, V2 |
| Documento desatualizado | `last_updated` exposto; faixa de confiança sinaliza incerteza | V3, V6 |
| Chunk incorreto recuperado | Faixa de confiança sinaliza baixa relevância | V3, V5 |
| Tópico crítico (qualquer confiança) | Classificador de intenção + HITL obrigatório | V7, G2 |
| Fonte exclusivamente FAQ informal | Classificador identifica T-06 + HITL obrigatório | V7, G2 |

---

### Camada 3 — Context & Memory

*Manutenção de contexto e memória entre interações.*

| # | Critério | Classificação | Base | Status | Responsável | Data-alvo |
|---|---|---|---|---|---|---|
| C1 | Histórico de 3 turnos funcional sem perda de contexto (ADR-0002) | BLOQUEANTE | B3 | 🟢 | — | — |
| C2 | 12 documentos contraditórios marcados com metadado de vigência; prompt prioriza versão mais recente (ADR-0003) | BLOQUEANTE | B3 | 🟢 | — | — |
| C3 | System prompt atualizado com guardrails do cenário 2: DEVE / NÃO DEVE / QUANDO EM DÚVIDA formalizados | BLOQUEANTE | B3 | 🟡 | PS + TL | D+9 |
| C4 | Context budget monitorado ativamente: alertar se interação ultrapassar ~12K tokens (ADR-0002) | DESEJÁVEL | — | 🟡 | TL | Go-live |

**Situação atual:** 2 de 3 critérios BLOQUEANTES verdes. C3 em andamento — system prompt ainda na versão básica do cenário 1.

---

### Camada 4 — Guardrails

*Limites que o sistema não pode ultrapassar, incluindo pontos de human-in-the-loop.*

| # | Critério | Classificação | Base | Status | Responsável | Data-alvo |
|---|---|---|---|---|---|---|
| G1 | Módulo de feedback revisado e em conformidade com AGENTS.md: Zod validation ativo, sem logging de dados sensíveis do atendente | BLOQUEANTE | B1 + B3 | 🔴 | Dev Sênior + TL | D+5 |
| G2a | **[HITL — confiança]** Respostas com `confidence_score < 0,50` enfileiradas para revisão de supervisor NovaTech antes de chegar ao atendente. Notificação via Teams. SLA: 2h em horário comercial. Se não revisado em 2h → retorna "Não encontrei resposta com confiança suficiente." | BLOQUEANTE | B1 | 🔴 | TL + **NovaTech** | A confirmar |
| G2b | **[HITL — criticidade]** Respostas com `is_critical: true` (T-01 a T-06) enfileiradas para revisão de supervisor NovaTech **independente do confidence_score**. SLA: 30min em horário comercial. Fallback: "Não consigo responder sobre este tópico. Consulte a documentação oficial ou o ramal responsável." (ver P3) | BLOQUEANTE | B1 | 🔴 | TL + **NovaTech** | A confirmar |
| G3 | Resposta padrão "não encontrei" garantida quando nenhum chunk relevante é recuperado — programaticamente impedido de inventar | BLOQUEANTE | B1 | 🟡 | TL | D+7 |
| G4 | Auditoria de conformidade com AGENTS.md em todos os módulos gerados com Copilot (não apenas feedback) — revisar Zod, logging, error handling | BLOQUEANTE | B1 + B3 | 🔴 | TL + QA | D+8 |
| G5 | Rate limiting por usuário no query endpoint | DESEJÁVEL | — | 🔴 | Dev Pleno | Go-live |

**Situação atual:** 0 de 5 critérios BLOQUEANTES verdes. G2a e G2b têm dependência externa (NovaTech). G2b exige V7 como pré-requisito técnico.

---

### Camada 5 — Observability

*Visibilidade do que acontece em produção.*

| # | Critério | Classificação | Base | Status | Responsável | Data-alvo |
|---|---|---|---|---|---|---|
| O1 | Logs estruturados por query: `query_input`, `source_document`, `confidence_score`, `is_critical`, `response_time_ms`, `timestamp`, `user_id` (anonimizado) | BLOQUEANTE | B4 | 🟡 | Dev Sênior | D+9 |
| O2 | Health check endpoint `/health` retornando status dos componentes: Azure AI Search, Azure OpenAI, bot | BLOQUEANTE | B4 | 🟢 | — | — |
| O3 | **[NOVO — BLOQUEANTE]** Alerta básico configurado: webhook para canal Teams (DM, TL, QA) quando error_rate > 15% em janela de 10 min ou health check DOWN. Implementação: Azure Monitor + webhook nativo Teams (sem Kibana/ELK). | BLOQUEANTE | B4 | 🔴 | TL | D+9 |
| O4 | Dashboard de métricas: response_time P95, error_rate, confidence_score médio, top queries, taxa de HITL ativado | DESEJÁVEL | — | 🔴 | Dev Pleno | Go-live |
| O5 | Mecanismo de feedback do atendente (thumbs up/down) logado e consultável pelo time | DESEJÁVEL | — | 🔴 | Dev Sênior | Go-live |

> **Decisão de arquitetura — Observabilidade:** Azure Monitor + webhook nativo Teams foi escolhido sobre Kibana/ELK stack. Motivo: zero infraestrutura adicional no stack Azure existente (Azure AI Search, Azure OpenAI, Azure Functions). Kibana introduziria segunda stack de observabilidade sem ganho proporcional para o volume inicial. O3 (alerta básico) é BLOQUEANTE para demo — voar cego durante a apresentação à diretoria é risco inaceitável.

---

## Resumo executivo de readiness

| Camada | BLOQUEANTES | 🟢 | 🟡 | 🔴 | DESEJÁVEIS |
|---|---|---|---|---|---|
| Tool Orchestration | 4 | 2 | 1 | 1 | 1 |
| Verification Loops | 7 | 0 | 2 | 5 | 0 |
| Context & Memory | 3 | 2 | 1 | 0 | 1 |
| Guardrails | 5 | 0 | 1 | 4 | 1 |
| Observability | 3 | 1 | 1 | 1 | 2 |
| **TOTAL** | **22** | **5** | **6** | **11** | **5** |

> ⚠️ **Caminho crítico principal:** V1 (structured output) → V2 → V3 → V4. Todos na Verification Loops. TL deve priorizar V1 como primeira entrega da sprint atual.
>
> ⚠️ **Dependência externa bloqueante:** G2a e G2b dependem de NovaTech indicar supervisor e confirmar processo de retorno ao atendente (P3). DM deve acionar NovaTech esta semana — sem confirmação até D+7, os itens de HITL crítico não têm data-alvo realizável.
>
> ⚠️ **Risco oncall (P4):** TL é único responsável por alertas P1 fora do horário comercial. Fins de semana e feriados têm cobertura degradada — sem backup definido.

---

## Entrega 2 — Dashboard de Readiness (MD)

> Versão operacional para atualização manual pelo time. Versão HTML disponível em `2026-06-27_exercicio-3.1_dashboard-readiness.html`.

| Camada | # | Critério | Class. | Status | Responsável | Data-alvo | Observação |
|---|---|---|---|---|---|---|---|
| Tool Orchestration | T1 | Pipeline 847 docs sem erro | BLOQUEANTE | 🟢 | TL | — | Funcional |
| Tool Orchestration | T2 | Query endpoint JSON válido | BLOQUEANTE | 🟡 | TL | 2026-07-04 | Aguarda structured output |
| Tool Orchestration | T3 | Bot Teams staging funcional | BLOQUEANTE | 🟢 | TL | — | 5 atendentes-piloto |
| Tool Orchestration | T4 | Feedback API conforme AGENTS.md | BLOQUEANTE | 🔴 | Dev Sênior | 2026-07-02 | Violação confirmada |
| Tool Orchestration | T5 | Timeout handling 5s | DESEJÁVEL | 🔴 | Dev Pleno | Go-live | — |
| Verification Loops | V1 | Structured output implementado | BLOQUEANTE | 🔴 | TL + Dev Sênior | 2026-07-04 | 🔗 Pré-req: V2, V3, V4 |
| Verification Loops | V2 | response_validator.ts ativo | BLOQUEANTE | 🔴 | Dev Sênior | 2026-07-04 | Dep: V1 |
| Verification Loops | V3 | Faixas de confiança (3 níveis) | BLOQUEANTE | 🔴 | TL | 2026-07-06 | Dep: V1 |
| Verification Loops | V4 | Taxa alucinação = 0% | BLOQUEANTE | 🔴 | TL | 2026-07-07 | Dep: V1, V2 |
| Verification Loops | V5 | Golden queries ≥ 80% | BLOQUEANTE | 🟡 | QA | 2026-07-07 | 88% mas inclui alucinações |
| Verification Loops | V6 | last_updated exposto em respostas | BLOQUEANTE | 🟡 | Dev Sênior | 2026-07-04 | Dado existe, não exposto |
| Verification Loops | V7 | Classificador de intenção (T-01 a T-06) | BLOQUEANTE | 🔴 | TL | 2026-07-06 | Pré-req: G2b. Paralelo a V1 |
| Context & Memory | C1 | Histórico 3 turnos funcional | BLOQUEANTE | 🟢 | — | — | ADR-0002 implementado |
| Context & Memory | C2 | 12 docs contraditórios marcados | BLOQUEANTE | 🟢 | — | — | ADR-0003 implementado |
| Context & Memory | C3 | System prompt com guardrails cenário 2 | BLOQUEANTE | 🟡 | PS + TL | 2026-07-06 | Versão básica do cenário 1 |
| Context & Memory | C4 | Context budget monitorado | DESEJÁVEL | 🟡 | TL | Go-live | ADR implementado; monitor é observabilidade |
| Guardrails | G1 | Módulo feedback revisado (Zod + sem PII) | BLOQUEANTE | 🔴 | Dev Sênior + TL | 2026-07-02 | Gap crítico confirmado |
| Guardrails | G2a | HITL confiança < 0,50 — SLA 2h | BLOQUEANTE | 🔴 | TL + NovaTech | A confirmar | Dep. externa: NovaTech |
| Guardrails | G2b | HITL tópico crítico (T-01–T-06) — SLA 30min | BLOQUEANTE | 🔴 | TL + NovaTech | A confirmar | Dep: V7. Dep. externa: NovaTech |
| Guardrails | G3 | Resposta "não encontrei" garantida | BLOQUEANTE | 🟡 | TL | 2026-07-04 | Dep: V1 |
| Guardrails | G4 | Auditoria Copilot todos os módulos | BLOQUEANTE | 🔴 | TL + QA | 2026-07-05 | Escopo real desconhecido |
| Guardrails | G5 | Rate limiting por usuário | DESEJÁVEL | 🔴 | Dev Pleno | Go-live | — |
| Observability | O1 | Logs estruturados por query (+ is_critical) | BLOQUEANTE | 🟡 | Dev Sênior | 2026-07-06 | Logs básicos existem |
| Observability | O2 | Health check endpoint | BLOQUEANTE | 🟢 | — | — | Funcional |
| Observability | O3 | Alertas Azure Monitor → Teams (DM, TL, QA) | BLOQUEANTE | 🔴 | TL | 2026-07-06 | Azure Monitor + webhook nativo |
| Observability | O4 | Dashboard de métricas (P95, error_rate, HITL rate) | DESEJÁVEL | 🔴 | Dev Pleno | Go-live | — |
| Observability | O5 | Feedback atendente consultável | DESEJÁVEL | 🔴 | Dev Sênior | Go-live | Dep: T4 resolvido |

---

## Entrega 3 — Plano de Rollback

### SLA de resposta a alertas de produção

| Tipo | Contexto | SLA resposta | SLA resolução | Fallback se não atendido |
|---|---|---|---|---|
| **P1** — health check DOWN ou error_rate > 20% | Demo (D+14) | 5 min | 15 min | L3 automático |
| **P1** | Pós go-live, horário comercial (08h–18h) | 15 min | 1h | L3 automático |
| **P1** | Pós go-live, **fora do horário comercial** | TL oncall — 30 min | 2h | L3 automático |
| **P2** — degradação (confidence médio baixo, error_rate 10–20%) | Demo | 5 min | 30 min | L2 automático |
| **P2** | Pós go-live, horário comercial | 30 min | 2h | L2 automático |
| **HITL — tópico crítico** (T-01 a T-06, `is_critical: true`) | Demo e pós go-live | 30 min | 30 min | Fallback P3: mensagem de redirecionamento |
| **HITL — baixa confiança** (`confidence_score < 0,50`) | Demo e pós go-live | 2h | 2h | Retorna "não encontrei" |

> **Nota P4:** Fora do horário comercial, o TL é o único oncall. Fins de semana e feriados têm cobertura degradada. Risco aceito pelo DM na ausência de rotação com Dev Sênior.

### Sinais de alerta — quando o protocolo é acionado

Basta **um** sinal atingir o threshold para o protocolo ser acionado:

| Sinal | Threshold | Janela | Criticidade |
|---|---|---|---|
| Error rate no query endpoint | > 20% das requests | 10 min contínuos | Alta |
| `confidence_score` médio das respostas | < 0,50 | 15 min contínuos | Alta |
| Reportes de resposta incorreta por atendentes | ≥ 3 reportes | 30 min | Alta |
| Response time P95 | > 8 segundos | 5 min contínuos | Média |
| Falha no health check em qualquer componente | Qualquer DOWN | Imediato | Alta |
| Taxa de HITL crítico ativado | > 30% das queries | 15 min | Média — indica problema no classificador |

### Quem decide e em quanto tempo

| Papel | Responsabilidade | SLA |
|---|---|---|
| **DM** | Decisor primário — autoriza o nível de ação | < 10 min após sinal (< 5 min durante a demo) |
| **TL** | Executor técnico — implementa a ação determinada pelo DM | < 2 min após decisão do DM |
| **QA** | Valida retorno ao estado seguro antes da reativação | Conforme nível de ação |

### Níveis de ação

**L1 — Alerta (monitoramento intensificado)**

- **Gatilho:** sinal detectado mas ainda abaixo do threshold crítico, ou threshold atingido há menos de 2 min
- **Ação:** TL notificado automaticamente pelo Azure Monitor via canal Teams. Monitoramento a cada 2 min. DM em standby.
- **Sistema:** continua operando
- **Prazo para reavaliação:** 5 min. Se sinal persistir → L2.

**L2 — Degradação controlada**

- **Gatilho:** sinal persistindo após 5 min de L1 **OU** ≥ 3 reportes de atendente em 30 min
- **Ação:** TL desabilita o canal do bot no Teams. Atendentes retornam ao processo manual. DM envia mensagem padrão aos supervisores NovaTech: *"Assistente temporariamente indisponível. Equipe técnica em diagnóstico. Previsão de retorno: [X]."*
- **Tempo de execução:** < 2 min
- **Sistema:** query endpoint continua ativo para diagnóstico interno. Bot offline para usuários.

**L3 — Shutdown completo**

- **Gatilho:** error_rate > 20% persistente por mais de 10 min **OU** falha crítica de segurança confirmada (ex: log de dados sensíveis detectado em produção)
- **Ação:** TL desabilita o query endpoint. Sistema completamente offline. DM comunica NovaTech formalmente com previsão de investigação.
- **Tempo de execução:** < 5 min
- **Sistema:** offline. Health check retorna status de manutenção.

### Protocolo de reativação

Após L2 ou L3, a reativação **nunca é automática**:

1. TL identifica e corrige a causa raiz
2. Fix validado em staging com golden queries (critério V5)
3. QA confirma que os critérios BLOQUEANTES afetados estão verdes
4. **DM autoriza explicitamente a reativação** — registrado com data e hora

---

## Histórico das interações — Exercício 3.1

### Iteração 1 — Leitura do cenário e triagem

**Artefato lido:** `cenario-3-dm.md`

**Situação encontrada:**
- Pipeline RAG funcional, bot staging com 5 atendentes-piloto
- 12% de respostas incorretas em testes internos (alucinação, doc desatualizado, chunk incorreto)
- Respostas em texto livre — sem structured output garantindo campos obrigatórios
- Módulo de feedback gerado pelo Copilot com violações de AGENTS.md (sem Zod, logging de PII)
- Demo para diretoria NovaTech em 2 semanas

**Triagem feita antes do rascunho:**
1. Dashboard formato: MD ou HTML? → Ambos
2. Demo = go-live ou eventos separados? → **Opção B:** demo é gate de aprovação; go-live após aprovação da diretoria → registrado como **Premissa P1**

### Iteração 2 — Tratamento das falhas por tipo e modelo de confiança

**Proposta do assistente:** tratamento diferenciado das 12% de falhas com três faixas de confidence_score:
- `≥ 0,80` → resposta normal com fonte + `last_updated`
- `0,50–0,79` → resposta com aviso "Confiança [X]% — verifique a fonte"
- `< 0,50` → HITL ou "Não encontrei resposta com confiança suficiente"

**Premissa P2 registrada:** HITL depende de NovaTech indicar supervisor e canal Teams operacional.

### Iteração 3 — Critérios de avaliação do exercício

**DM compartilhou os critérios de avaliação:**
- Critérios organizados pelas 5 camadas do harness
- Distinção bloqueante vs desejável demonstra pragmatismo
- Ao menos um ponto de HITL concreto
- Plano de rollback com trigger, responsável e ação

### Iteração 4 — Framework de classificação bloqueante vs desejável (B1–B4)

**Framework B1–B4 definido** como critério explícito aplicável por qualquer membro do time.

**Reclassificações resultantes:**
- Context budget monitorado: BLOQUEANTE → DESEJÁVEL
- System prompt atualizado: DESEJÁVEL → BLOQUEANTE (B3)

### Iteração 5 — Criticidade da informação como segundo eixo do HITL

**Proposta do DM:** a confiança do modelo não é suficiente como único gatilho de HITL. Informação sobre carga perigosa com `confidence_score = 0,85` passa direto — e deveria ser revisada.

**Solução acordada:** modelo 2×2 (confiança × criticidade). Dois sinais independentes, cada um capaz de ativar HITL sozinho.

**Opção de classificação escolhida:** taxonomia de tópicos (via intent classifier antes do RAG) — mais sustentável que metadado de documento para time pequeno.

**Artefatos lidos para definição da taxonomia:** Anexo A (documentação NovaTech), Anexo B (chunks RAG), Anexo C (estrutura do repositório).

**Taxonomia definida:** T-01 a T-06, com destaque para T-06 (fonte exclusivamente FAQ informal) como sinalizador de qualidade da fonte, não tópico de negócio.

**Observabilidade:** modelo separando BLOQUEANTE (alerta básico via Azure Monitor → Teams) de DESEJÁVEL (dashboard rico). Kibana descartado — introduziria segunda stack de observabilidade sem ganho proporcional no stack Azure-native.

**Premissas adicionadas:**
- **P3:** Fallback HITL crítico registrado como risco operacional — pressupõe processo ativo de retorno da NovaTech ao atendente
- **P4:** TL é único oncall fora do horário comercial — risco aceito pelo DM

**Novos critérios adicionados:**
- V7: Classificador de intenção (BLOQUEANTE)
- G2 separado em G2a (confiança) e G2b (criticidade)
- O3 promovido a BLOQUEANTE (alerta Azure Monitor → Teams)
- O4 rebaixado de BLOQUEANTE para DESEJÁVEL (dashboard rico)

**SLA de alertas definido:** P1 demo = 5 min resposta; P1 pós go-live = 15 min (horário comercial), 30 min (fora); HITL crítico = 30 min; HITL baixa confiança = 2h.

---

*Elaborado com apoio do Manager Assistant — DGS AI First Trail*
*[RASCUNHO — revisar antes de usar como entrega oficial]*


#### Exercício 3.2 — Plano de Observabilidade e Melhoria Contínua

**Projeto:** NovaTech Assistant — Assistente RAG de documentação interna
**Fase:** Cenário 3 — Harness de governança e go-live
**Data:** 2026-06-27
**Elaborado por:** Delivery Manager (com apoio de Manager Assistant — DGS AI First Trail)

---

## Premissas

| # | Premissa |
|---|---|
| P1 | **Feedback loop completo depende de O5:** O ciclo visível ao atendente (confirmação automática de recebimento + notificação de fechamento) depende do critério O5 (feedback consultável) estar implementado. O5 é DESEJÁVEL pós go-live. Até lá, a coleta de feedbacks negativos opera em modo manual — DM consolida via canal Teams dedicado. A sprint quinzenal de melhoria não é bloqueada, mas a automação do ciclo visível só entra após O5. |
| P2 | **Relatório estratégico quinzenal, não semanal, reflete entregas:** O relatório vai para a NovaTech toda semana, mas melhorias são entregues a cada 2 semanas (sprint quinzenal). Na semana "entre sprints", o relatório estratégico mostra itens em andamento. Isso precisa ser comunicado à NovaTech no onboarding do processo para não gerar expectativa de correção semana a semana. |
| P3 | **"Cobertura da base" é métrica de corresponsabilidade NovaTech:** Quando M10 (RAG gap) estiver alto, o ponto de atenção no relatório estratégico nomeia explicitamente que a ação corretiva é da NovaTech (atualizar ou incluir documentação). A DGS não pode melhorar cobertura sozinha. |
| P4 | **Escopo de alertas expandido:** O brief original definia 2–3 alertas. O plano conta com 6 (A1–A6) após análise — M2, M5 e M11 são indicadores de adoção e processo cujos desvios não devem aguardar o relatório semanal para visibilidade. |

---

## Entrega 1 — Plano de Observabilidade

### Seção 1 — Catálogo de métricas

| # | Métrica | Dimensão | Como medir | Ferramenta | Alerta? |
|---|---|---|---|---|---|
| M1 | Queries por dia | Uso | Contagem de requests no query endpoint | Azure Monitor | Não |
| M2 | Tempo médio de resposta (end-to-end) | Uso | Média do campo `response_time_ms` nos logs estruturados | Azure Monitor | ✅ A4 |
| M3 | % de feedback negativo | Qualidade | `thumbs_down` / total feedbacks recebidos | O5 (manual até lá) | ✅ A1 |
| M4 | % de escalações HITL (total) | Qualidade | queries com HITL ativado (G2a + G2b) / total queries | Logs estruturados O1 | ✅ A2 |
| M4a | — HITL por confiança baixa (G2a) | Qualidade | `confidence_score < 0,50` / total queries | Logs O1 | — |
| M4b | — HITL por tópico crítico (G2b) | Qualidade | `is_critical: true` / total queries | Logs O1 | — |
| M5 | Accuracy golden queries | Qualidade | % queries corretas no batch semanal (vitest) | QA | ✅ A5 |
| M6 | Latência P95 | Técnica | Percentil 95 do `response_time_ms` | Azure Monitor | Sim (O3 — rollback) |
| M7 | Taxa de erro HTTP | Técnica | respostas 5xx / total requests | Azure Monitor | Sim (O3 — rollback) |
| M8 | Taxa de rejeição pelo validator | Técnica | respostas rejeitadas pelo `response_validator.ts` / total | Logs O1 | Não |
| M9 | Documentos mais consultados | Conteúdo | Top 5 `source_document` por semana | Logs O1 | Não |
| M10 | Queries sem chunk relevante (RAG gap) | Conteúdo | respostas "não encontrei" por ausência de chunk / total queries | Logs O1 | ✅ A3 |
| M11 | Queries HITL não respondidas no SLA | Conteúdo | tickets HITL sem resposta do supervisor dentro do SLA / total HITL | Controle manual DM | ✅ A6 |
| M12 | Tópicos críticos mais acionados | Conteúdo | ranking T-01 a T-06 por frequência semanal | Logs O1 | Não |

---

### Seção 2 — Regras de alerta

> **Nota:** os alertas A1–A4 e A6 são implementados via Azure Monitor + webhook Teams (mesmo mecanismo do O3 do Exercício 3.1). O alerta A5 é acionado manualmente pelo QA após o batch semanal de golden queries.

**A1 — Satisfação degradada**

| Campo | Valor |
|---|---|
| Métrica | M3 — % feedback negativo |
| Condição | > 15% |
| Janela | 24 horas |
| Canal | Teams canal de produção (DM, TL, QA) |
| Ação | DM convoca triagem de emergência no mesmo dia. QA roda golden queries para isolar se é problema de retrieval, prompt ou documento. |

**A2 — HITL rate elevado**

| Campo | Valor |
|---|---|
| Métrica | M4 — % escalações HITL |
| Condição | > 25% das queries |
| Janela | 1 hora |
| Canal | Teams canal de produção (DM, TL) |
| Ação | TL verifica se classificador V7 está gerando falso-positivo em massa (threshold mal calibrado) ou se há pico real de tópicos críticos. Se falso-positivo confirmado → TL recalibra e abre RFC. |

**A3 — RAG gap elevado**

| Campo | Valor |
|---|---|
| Métrica | M10 — queries sem chunk relevante |
| Condição | > 20% das queries |
| Janela | 24 horas |
| Canal | Teams canal de produção (DM, TL) + DM comunica NovaTech |
| Ação | DM identifica padrão de perguntas sem cobertura e aciona NovaTech para inclusão de documentos. TL avalia se é gap documental ou problema de chunking. |

**A4 — Tempo de resposta degradado**

| Campo | Valor |
|---|---|
| Métrica | M2 — tempo médio de resposta |
| Condição | avg > 3.000ms |
| Janela | 1 hora |
| Canal | Teams canal de produção (TL) |
| Ação | TL investiga causa de degradação (Azure AI Search, Azure OpenAI ou rede). Alerta antecipado — acionado antes de atingir o threshold P95 > 8s do plano de rollback do Exercício 3.1. |

**A5 — Accuracy das golden queries abaixo do mínimo**

| Campo | Valor |
|---|---|
| Métrica | M5 — accuracy golden queries |
| Condição | < 75% no resultado do batch semanal |
| Janela | Pós-execução do batch (QA aciona manualmente via Teams) |
| Canal | Teams canal de produção (DM, TL, QA) |
| Ação | DM convoca análise urgente. QA classifica falhas por tipo (retrieval, prompt, documento). Item entra como P0 na sprint seguinte. Threshold: 5 pontos abaixo da meta contratual de 80% — margem de segurança antes de violação de SLA. |

**A6 — HITL próximo de violar SLA**

| Campo | Valor |
|---|---|
| Métrica | M11 — HITL não respondido no SLA |
| Condição | Ticket atinge 80% do SLA sem resposta do supervisor NovaTech |
| Janela | Por ticket (verificação em tempo real) |
| Canal | Teams canal de produção (DM) + mensagem direta ao supervisor NovaTech |
| Ação | DM escala diretamente para supervisor NovaTech. Se não respondido até 100% do SLA → fallback automático ativado (G2a/G2b). |

**Thresholds de A6 por tipo de HITL:**

| Tipo | SLA total | Alerta em | Fallback em |
|---|---|---|---|
| Tópico crítico (G2b) | 30 min | 24 min | 30 min |
| Confiança baixa (G2a) | 2h | 96 min | 2h |

---

### Seção 3 — Feedback loop (ciclo visível)

```
[1] COLETA
Atendente dá thumbs down na resposta do assistente
    ↓
Sistema registra automaticamente:
  feedback_id, timestamp, user_id (anonimizado),
  query_input, source_document, confidence_score, is_critical
    ↓
Atendente recebe via Teams (automático, imediato):
  "Feedback #ID-XXXXX registrado.
   Obrigado — sua avaliação ajuda a melhorar o assistente."

[2] TRIAGEM SEMANAL
Toda segunda-feira | DM + TL | ~30 minutos
Cada feedback negativo classificado em uma das 4 categorias:

  DOC    → documento desatualizado ou ausente na base
             Responsável da correção: NovaTech
             Prazo: DM aciona NovaTech na mesma semana (não espera sprint)

  CHUNK  → chunk incorreto recuperado pelo retrieval
             Responsável: TL
             Prazo: sprint quinzenal

  PROMPT → instrução do system prompt insuficiente ou conflitante
             Responsável: PS + TL
             Prazo: sprint quinzenal

  THRESH → threshold de confiança mal calibrado
             Responsável: TL
             Prazo: sprint quinzenal. Se mudança estrutural → abre RFC antes

[3] SPRINT QUINZENAL
Itens CHUNK / PROMPT / THRESH priorizados por frequência
entram no backlog da sprint quinzenal
    ↓
TL implementa correção(ões)
QA valida com batch de golden queries (M5)

[4] FECHAMENTO — CICLO VISÍVEL
Após fix validado, DM fecha o ticket de feedback
    ↓
Atendente recebe via Teams (automático):
  "A consulta que você avaliou em [DD/MM] foi revisada.
   Caso queira, você pode testá-la novamente.
   Obrigado pelo feedback — ele melhorou o assistente."
```

**SLAs do loop:**

| Etapa | SLA |
|---|---|
| Confirmação ao atendente (etapa 1) | Imediato (automático) |
| Triagem do feedback | Até 7 dias (próxima segunda-feira) |
| DOC → acionamento NovaTech | Na mesma semana da triagem |
| CHUNK / PROMPT / THRESH → entrada no backlog | Até 14 dias (próxima sprint) |
| Fix implementado + notificação ao atendente | Até 15 dias (fim da sprint quinzenal) |

---

## Entrega 2a — Template de Relatório Estratégico

> **Público:** Diretoria NovaTech
> **Frequência:** Semanal
> **Formato:** 1 página — linguagem de negócio, sem jargão técnico
> **Responsável:** Delivery Manager (DGS)

---

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ASSISTENTE NOVATECH — RELATÓRIO SEMANAL
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Período:      [DD/MM] a [DD/MM/AAAA]
Responsável:  [Nome DM] — [email]
Enviado em:   [DD/MM/AAAA]

STATUS GERAL:  🟢 No caminho  /  🟡 Atenção necessária  /  🔴 Intervenção necessária
[Uma frase explicando o status — ex: "Sistema estável, mas cobertura
da base documental exige atualização pela NovaTech."]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INDICADORES PRINCIPAIS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Indicador               Esta semana   Semana anterior   Tendência   Meta
  ─────────────────────── ─────────── ─────────────────  ─────────── ──────
  Satisfação dos          [X%]         [X%]               ↑ / ↓ / →  > 85%
  atendentes

  Volume de uso           [X]/dia      [X]/dia            ↑ / ↓ / →  > [X]
  (consultas ao dia)

  Cobertura da base       [X%]         [X%]               ↑ / ↓ / →  > 80%
  (perguntas respondidas)

  Disponibilidade         [X%]         [X%]               ↑ / ↓ / →  > 99%
  do sistema

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
O QUE MUDOU ESTA SEMANA
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

✅ Melhorias:
[1–2 frases sobre o que melhorou ou foi entregue nesta semana.
 Ex: "Taxa de respostas com baixa confiança reduziu 4 pontos
 após ajuste no sistema de busca."]

⚠️ Pontos de atenção:
[1–2 frases sobre o que está fora da meta ou exige ação.
 Quando aplicável, indicar se a ação é da DGS ou da NovaTech.
 Ex: "12% das perguntas sobre frete especial não encontram
 resposta na base. A NovaTech precisa revisar a documentação
 PROC-042 para aumentar a cobertura."]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
AÇÕES PLANEJADAS PARA A PRÓXIMA QUINZENA
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Ação                          Responsável       Prazo
  ───────────────────────────── ───────────────── ──────────
  [Descrição da ação 1]         DGS / NovaTech    [DD/MM]
  [Descrição da ação 2]         DGS / NovaTech    [DD/MM]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Dúvidas ou solicitações: [email DM]
Próximo relatório: [DD/MM/AAAA]
[RASCUNHO — revisar antes de enviar]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Entrega 2b — Template de Relatório Tático

> **Público:** Time DGS + Operações NovaTech
> **Frequência:** Semanal (referência para a sprint quinzenal)
> **Formato:** Detalhado — métricas, alertas, feedback loop, backlog
> **Responsável:** Delivery Manager (DGS) com apoio do TL

---

```
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
ASSISTENTE NOVATECH — RELATÓRIO TÁTICO SEMANAL
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Período:       [DD/MM] a [DD/MM/AAAA]
Sprint atual:  Sprint [N] (encerra [DD/MM])
Próxima sprint:[DD/MM] a [DD/MM]
DM:            [Nome]     TL: [Nome]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. MÉTRICAS POR DIMENSÃO
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

USO
  Consultas por dia (média)        [X]
  Tempo médio de resposta          [X ms]      🟢 / 🟡 A4 ativo / 🔴

QUALIDADE
  Feedback positivo                [X%]        Meta > 85%    🟢 / 🔴 A1 ativo
  HITL rate total                  [X%]        Meta < 25%    🟢 / 🔴 A2 ativo
    — por confiança baixa (G2a)    [X%]
    — por tópico crítico (G2b)     [X%]
  Accuracy golden queries          [X%]        Meta ≥ 80%    🟢 / 🔴 A5 ativo

TÉCNICA
  Latência P95                     [X ms]      Meta < 3.000  🟢 / 🟡 A4 / 🔴 Rollback
  Taxa de erro HTTP                [X%]        Meta < 2%     🟢 / 🔴 O3 ativo
  Respostas rejeitadas (validator) [X%]        Meta = 0%

CONTEÚDO
  Queries sem chunk (RAG gap)      [X%]        Meta < 20%    🟢 / 🔴 A3 ativo
  HITL não respondidos no SLA      [X tickets] Meta = 0      🟢 / 🔴 A6 ativo
  Top 3 documentos consultados     1. [doc]  2. [doc]  3. [doc]
  Tópico crítico mais acionado     T-0[X]: [nome] ([X] acionamentos)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

2. STATUS DOS ALERTAS NA SEMANA
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Alerta   Disparou?   Quando          Ação tomada
  ──────── ─────────── ─────────────── ─────────────────────────────
  A1       Sim / Não   [data/hora]     [ação tomada ou "—"]
  A2       Sim / Não   [data/hora]     [ação tomada ou "—"]
  A3       Sim / Não   [data/hora]     [ação tomada ou "—"]
  A4       Sim / Não   [data/hora]     [ação tomada ou "—"]
  A5       Sim / Não   [data/hora]     [ação tomada ou "—"]
  A6       Sim / Não   [data/hora]     [ação tomada ou "—"]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

3. FEEDBACK LOOP — PAINEL DA SEMANA
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  #         Data    Tipo              Classificação   Status          Atendente notificado?
  ───────── ─────── ───────────────── ─────────────── ─────────────── ─────────────────────
  #ID-001   [DD/MM] thumbs down       DOC             Fechado         Sim
  #ID-002   [DD/MM] G2b (crítico)     PROMPT          Em sprint       Não
  #ID-003   [DD/MM] thumbs down       CHUNK           Triado          Não

  Resumo: [X] recebidos · [X] triados · [X] em sprint · [X] fechados esta semana

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

4. ANÁLISE DE CAUSA RAIZ — DESVIOS RELEVANTES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[Preencher somente quando algum alerta disparou ou métrica ficou
 fora da meta. Texto livre — DM descreve desvio, causa provável
 e ação definida. Omitir seção se nada a reportar.]

Ex: "Accuracy caiu de 84% para 76% após inclusão de 3 novos
documentos PROC na base. Causa provável: novos chunks com
sobreposição de conteúdo com PROC-042. Ação: TL reindexar os
3 documentos com parâmetro de overlap reduzido até DD/MM."

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

5. BACKLOG DA PRÓXIMA SPRINT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  #   Item                          Tipo     Origem          Responsável   Prioridade
  ─── ───────────────────────────── ──────── ─────────────── ───────────── ──────────
  1   [descrição do item]           CHUNK    Feedback #ID    TL            Alta
  2   [descrição do item]           PROMPT   Alerta A1       PS + TL       Alta
  3   [descrição do item]           DOC      A3 (RAG gap)    NovaTech      Média
  4   [descrição do item]           THRESH   Alerta A2       TL            Média

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
[RASCUNHO — revisar antes de usar como entrega oficial]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

---

## Histórico das interações — Exercício 3.2

### Iteração 1 — Triagem inicial

**Perguntas de triagem antes de qualquer rascunho:**
1. Público do relatório semanal — diretoria ou operações?
2. Feedback loop — atendente recebe retorno visível ou coleta silenciosa?
3. Cadência do ciclo de melhoria — semanal ou quinzenal?

**Decisões tomadas:**
1. Dois templates: estratégico (diretoria NovaTech) e tático (time DGS + operações NovaTech)
2. Ciclo visível — atendente recebe confirmação de recebimento e notificação de fechamento
3. Sprint quinzenal — relatório semanal para NovaTech, melhorias entregues a cada 2 semanas

**Implicações registradas:**
- O relatório estratégico da semana "entre sprints" mostra itens em andamento, não concluídos — precisa ser comunicado à NovaTech no onboarding do processo
- O ciclo visível exige rastreamento de feedback com ID, triagem, backlog e notificação de fechamento via Teams

### Iteração 2 — Estrutura das entregas validada

**Estrutura proposta e aprovada:**
- Entrega 1: catálogo de métricas (4 dimensões) + 2–3 alertas + feedback loop
- Entrega 2a: template estratégico (1 página, KPIs executivos, tendência, ações)
- Entrega 2b: template tático (métricas detalhadas, alertas, feedback loop, backlog, causa raiz livre)

**Dois pontos levantados antes da escrita:**
1. Dependência O5: feedback loop automático requer O5 (DESEJÁVEL pós go-live) → registrado como Premissa P1
2. "Perguntas sem resposta" separada em M10 (RAG gap — cobertura documental) e M11 (HITL não respondido no SLA — processo) porque as ações corretivas são diferentes → aprovado pelo DM

### Iteração 3 — Rascunho da Entrega 1

**Catálogo de métricas:** 12 métricas (M1–M12) cobrindo as 4 dimensões com ferramentas e indicação de alerta.

**Alertas iniciais (3):** A1 (feedback negativo > 15% / 24h), A2 (HITL rate > 25% / 1h), A3 (RAG gap > 20% / 24h).

**Feedback loop definido:** 4 etapas (coleta → triagem semanal → sprint quinzenal → fechamento visível) com classificação DOC / CHUNK / PROMPT / THRESH e SLAs por etapa.

**Pontos levantados:**
1. A3 implica corresponsabilidade NovaTech na cobertura da base → aprovado para constar no relatório estratégico como Premissa P3
2. M11 (HITL não respondido no SLA) → métrica explícita no relatório tático (confirmado)

### Iteração 4 — Expansão para 6 alertas

**Observação do DM:** M2 (tempo médio de resposta), M5 (accuracy golden queries) e M11 (HITL não respondido no SLA) deveriam ter alertas — são garantidores de adoção e processo correto.

**Análise:** correto. M2 detecta degradação de performance antes do abandono pelo atendente. M5 detecta queda de qualidade antes de violação contratual (meta 80%). M11 detecta quebra do processo HITL antes de acúmulo de tickets sem resposta.

**Alertas adicionados:**
- A4: avg response time > 3.000ms / 1h → TL (alerta antecipado antes do P95 > 8s do rollback)
- A5: accuracy < 75% após batch semanal → DM + TL + QA (5 pontos abaixo da meta contratual de 80%)
- A6: HITL ticket atinge 80% do SLA sem resposta → DM escala para supervisor NovaTech (24 min para G2b / 96 min para G2a)

**Premissa P4 registrada:** escopo expandido de 2–3 para 6 alertas, com justificativa.

### Iteração 5 — Templates validados e aprovados

**Template estratégico:** 4 KPIs executivos (satisfação, uso, cobertura, disponibilidade), status geral com semáforo, bloco "o que mudou" com melhorias e pontos de atenção, ações planejadas com responsável e prazo.

**Template tático:** métricas por dimensão com semáforos, status dos 6 alertas, painel de feedback loop, análise de causa raiz em texto livre (cargo do DM — sem estrutura rígida), backlog da próxima sprint.

**Decisões finais:**
1. "Cobertura da base" no estratégico com corresponsabilidade NovaTech explícita → confirmado
2. Causa raiz em texto livre no tático → confirmado (fica a cargo do DM, sem estrutura forçada)

---

*Elaborado com apoio do Manager Assistant — DGS AI First Trail*
*[RASCUNHO — revisar antes de usar como entrega oficial]*