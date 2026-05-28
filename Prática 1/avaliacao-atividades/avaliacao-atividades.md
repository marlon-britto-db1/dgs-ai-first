# Avaliação — Cenário 1 | Papel: Delivery Manager | Marlon Britto

**Programa:** Trilha de Certificação AI First — DGS / DB1 Global Software
**Cenário:** 1 — Fase de Entendimento e Contexto
**Data da avaliação:** 2026-05-28
**Avaliador:** Sistema de Avaliação AI First (Claude + Skills Foundation + DM)

---

## Exercício 1.1 — Avaliação de viabilidade com fundamentos de IA

### Resumo
Entregável de alta qualidade técnica e de gestão. Os 6 riscos cobrem fundamentos de IA com precisão conceitual (distinção alucinação vs. retrieval falso positivo) e riscos operacionais específicos ao contexto NovaTech. O histórico de decisões documenta explicitamente 3 problemas identificados e corrigidos por crítica das skills — evidência de iteração real. As perguntas ao Tech Lead têm consequência direta de prazo.

### Scores por Dimensão

| Dimensão | Score | Justificativa |
|----------|-------|---------------|
| D1 — Domínio Conceitual | 3 | R02 distingue alucinação de retrieval falso positivo com mecanismo explicado. R03 nomeia chunking como problema específico de XLSX. R04 identifica o problema como operacional, não técnico — quem na NovaTech é dono do processo. Profundidade acima da superfície. |
| D2 — Uso de Ferramentas | 3 | Histórico documenta: rascunho inicial (5 riscos) → crítica das skills → R05 original (context window) identificado como mecanismo causador de R02, não risco independente → fundido + novo R05 (observabilidade) adicionado → 6 riscos finais. Ciclo gerar → avaliar → iterar com evidência rastreável. |
| D3 — Qualidade do Entregável | 3 | Documento completo: tabela de síntese, metadados, status de rascunho explícito, 3 perguntas com consequência de prazo nomeada. Acionável: cada risco tem responsável implícito. Outro DM do time usaria sem esclarecimento adicional. |
| D4 — Pensamento Crítico | 3 | DM adicionou R06 (gap de expectativa) antes da crítica das skills. DM estabeleceu regra de refinamento iterativo como restrição do processo antes de qualquer arquivo. A decisão de audiência dupla (Diretoria DB1 + NovaTech) foi do DM e impactou tom e profundidade técnica. |
| D5 — Aplicabilidade ao Projeto | 3 | Referencia SharePoint, Confluence e pasta de rede como fontes reais. Compliance como fonte autoritativa por domínio. Cronograma de 3 meses como restrição explícita. R03 referencia regras de frete e SLA em XLSX — conteúdo específico do setor logístico da NovaTech. |

**Score do exercício: 3.0**

### Verificação de Armadilhas
Nenhuma armadilha intencional. Avaliação pela profundidade — satisfeita.

### Pontos Fortes
- Decisão de fundir R05 original com R02 (context window como mecanismo causador) demonstra compreensão de causalidade, não só listagem de riscos
- R06 adicionado pelo DM antes da crítica da IA — pensamento próprio documentado
- Perguntas ao TL são de gestão real: questionam se curadoria está estimada no cronograma, o que é um risco de prazo não óbvio

### Pontos de Melhoria
- O descarte do risco de custo de inferência (192 chamados/dia — presente no rascunho inicial) não está justificado no histórico. Para um documento que vai à diretoria DB1, registrar o raciocínio de exclusão seria mais rigoroso
- R02 menciona threshold de confiança como ação mas não escala isso para uma pergunta ao TL — sendo uma decisão de arquitetura com impacto na UX, merecia estar nas 3 perguntas

### Classificação
**Aprovado com distinção (3.0)**

---

## Exercício 1.2 — Comunicação de expectativas com o cliente

### Resumo
Dois artefatos completos (e-mail + one-pager) com evidência de 6 problemas identificados e corrigidos por crítica cruzada das skills. O one-pager é o artefato mais forte do conjunto. O e-mail tem linguagem acessível, não cai na armadilha de "a IA sabe tudo" e propõe critérios mensuráveis com responsável explícito. O histórico documenta v1 → crítica → v2 com mudanças concretas e rastreáveis.

### Scores por Dimensão

| Dimensão | Score | Justificativa |
|----------|-------|---------------|
| D1 — Domínio Conceitual | 3 | One-pager explica RAG sem usar o termo: "localiza o trecho mais relevante em SharePoint, Confluence e planilhas indexadas". E-mail distingue LLM genérico (treinado na internet) de RAG (busca nos documentos internos em tempo real) — distinção correta e traduzida para executivo. |
| D2 — Uso de Ferramentas | 3 | Histórico documenta 6 problemas identificados na crítica: 3 no e-mail (explicação descrevia LLM genérico; garantia indevida "em vez de inventar"; KPIs sem dono) e 3 no one-pager ("sem fila" removido; pré-requisito de qualidade destacado; KPIs com responsável). v1 ≠ v2 com mudanças substantivas rastreadas. |
| D3 — Qualidade do Entregável | 3 | One-pager com critérios mensuráveis, baseline atual (12 min), meta (< 2 min), método de validação (amostragem conjunta) e responsável por critério. E-mail com seções claras, linguagem de negócio e próximo passo definido (kickoff). Executivo entende em 2 minutos. |
| D4 — Pensamento Crítico | 2 | O DM solicitou crítica cruzada com as skills antes de finalizar — isso é processo correto. Porém o histórico indica que os 6 problemas identificados foram encontrados pelas skills, não pelo DM antes da crítica. Para D4 = 3, a análise prévia do DM deveria ter capturado ao menos os problemas mais diretamente derivados do exercício anterior (R03 ausente nos artefatos, sendo R03 risco de Alta probabilidade mapeado no 1.1). |
| D5 — Aplicabilidade ao Projeto | 3 | Baseline de 12 min e meta de < 2 min são dados do contexto NovaTech (192 chamados/dia implícito). Menção explícita a SharePoint, Confluence e planilhas. One-pager referencia curadoria compartilhada NovaTech + DB1 — conectado ao R01 do exercício anterior. |

**Score do exercício: 2.8**

### Verificação de Armadilhas
Armadilha implícita: RAG descrito como "o assistente aprende" ou "sabe tudo" — não ocorreu. E-mail e one-pager são explícitos sobre limitações. Satisfeita.

### Pontos Fortes
- Processo de crítica cruzada (skills técnicas revisando artefatos de comunicação) antes de finalizar é o comportamento correto e está documentado
- One-pager com bloco "Pré-requisito de qualidade" em destaque — resultado direto da crítica, mas a decisão de destacar (não enterrar) foi do DM
- E-mail não pessimista: valida entusiasmo do CEO, redireciona expectativa sem desanimar

### Pontos de Melhoria
- R03 (XLSX/extração semântica) está ausente em ambos os artefatos — para a NovaTech, com regras de frete e SLA em planilhas, esse é o gap de maior impacto operacional visível ao cliente. Deveria aparecer pelo menos no e-mail como limitação conhecida
- D4 limitado a 2 porque a detecção dos 6 problemas veio integralmente das skills. Hábito a desenvolver: revisar artefatos de comunicação contra os riscos já mapeados no exercício anterior antes de pedir crítica externa

### Classificação
**Aprovado com distinção (2.8)**

---

## Exercício 1.3 — Planejamento de discovery com IA

### Resumo
O artefato mais complexo e mais forte do conjunto. O plano de discovery com Intent Phase + gates humanos + PERT + confiança condicional por cenário demonstra domínio real do modelo AI First DGS. O histórico documenta 3 iterações com skills distintas, cada uma contribuindo com camada diferente. A análise de confiança condicional (60% → 82% → 85%) é rara em entregáveis desse nível e é exatamente o que uma diretoria precisa para tomar decisão.

### Scores por Dimensão

| Dimensão | Score | Justificativa |
|----------|-------|---------------|
| D1 — Domínio Conceitual | 3 | Separação agente vs. humano é precisa e justificada: "agentes mapeiam o que está documentado — não o que as pessoas sabem". Cada agente tem output tipado, limitação explícita e critério de gate. Princípio HITL (Harness Engineering) aplicado corretamente: nenhum output de agente avança sem gate humano. |
| D2 — Uso de Ferramentas | 3 | Três iterações documentadas com skills distintas: `/especialista-ia-dgs` (Bloco 8) para outputs tipados e limitações dos agentes; `/par-tecnico-dm` para caminho crítico e dependências externas; `/gestao-riscos-maquina-de-gestao` para Matriz DB1 e scores de risco. Cada skill contribuiu camada diferente — não é redundância. |
| D3 — Qualidade do Entregável | 3 | Cronograma com: PERT por atividade (O/M/P/DP), caminho crítico identificado, pré-discovery com prazos D-3, 4 riscos com score DB1, confiança condicional com 5 cenários e sensibilidade. Utilizável diretamente por um DM real sem ajuste. |
| D4 — Pensamento Crítico | 3 | Histórico documenta que o DM questionou gates humanos intermediários antes de a IA propor ("mesmo sendo agentes não delegamos totalmente, vejo que temos gates humanos intermediários correto?"). Pediu disclaimer de confiança condicional em vez de aceitar número único. Solicitou contingência explícita para premissas abertas. Movimentos de gestão, não de seguidor de output. |
| D5 — Aplicabilidade ao Projeto | 3 | Referencia as 3 fontes reais (SharePoint, Confluence, XLSX), as 4 áreas da NovaTech (Operações, Compliance, Comercial, Atendimento), Azure AI Services como dependência crítica, e o time DGS de 4 pessoas × 8h/dia como restrição de capacidade. PERT do caminho crítico (82h) vs. capacidade (80h) é cálculo específico do projeto. |

**Score do exercício: 3.0**

### Verificação de Armadilhas
Agentes fazendo tudo sem papel humano claro — não ocorreu. 5 gates humanos explícitos com responsável, PERT e critério de aprovação. Cronograma inflado (40+ atividades) — não ocorreu. 21 atividades com PERT dimensionado dentro da capacidade disponível. Satisfeitas.

### Pontos Fortes
- Confiança condicional por cenário é o diferencial do entregável — apresentar 60%/70%/82%/85% com condição para cada salto é gestão de risco real, não "acho que vai dar certo"
- Questionamento ativo sobre gates humanos veio do DM antes da IA propor — evidência de pensamento de processo independente
- Cada agente tem limitação explícita documentada ("Não distingue documento correto de documento errado"; "Gera falsos positivos") — DM sabe onde o modelo falha

### Pontos de Melhoria
- Gate 2 (conflitos críticos) não tem critério de saída quantitativo: qual o número máximo de conflitos não resolvidos que ainda permite avançar para as entrevistas? Sem threshold, o gate fica subjetivo e pode gerar discussão no dia
- RD01 (Azure não provisionado) está mapeado com score 16 mas o plano não tem atividade de contingência — o que o DM faz na manhã do Dia 1 se o Azure não estiver pronto? Plano B ausente

### Classificação
**Aprovado com distinção (3.0)**

---

## Síntese Geral

| Exercício | Score | Classificação |
|-----------|-------|---------------|
| 1.1 — Avaliação de viabilidade | 3.0 | Aprovado com distinção |
| 1.2 — Comunicação com cliente | 2.8 | Aprovado com distinção |
| 1.3 — Planejamento de discovery | 3.0 | Aprovado com distinção |
| **Média do Cenário 1** | **2.93** | **Aprovado com distinção** |

**Gap único e consistente:** D4 no exercício 1.2 — os 6 problemas corrigidos foram encontrados integralmente pelas skills, não pelo DM previamente. Nos exercícios 1.1 e 1.3, o DM demonstrou pensamento crítico ativo antes da crítica externa (adicionou R06, questionou gates, pediu confiança condicional). No 1.2, o loop funcionou — mas foi reativo, não proativo. O hábito a desenvolver é cruzar os artefatos de comunicação contra os riscos já mapeados no exercício anterior antes de acionar revisão externa.

**Tópicos para reforço:** Nenhum tópico conceitual com lacuna — performance consistente acima de 2.5 em todas as dimensões de domínio. O único gap é de processo (cross-referência entre entregáveis), não de conhecimento.