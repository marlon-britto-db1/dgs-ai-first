# DGS AI First — Trilha de Exercícios Práticos
## Projeto Aplicado: Assistente de Documentação Interna NovaTech

**Cliente:** NovaTech | **Setor:** Logística  
**Contratante:** DB1 Global Software (DGS)  
**Delivery Manager:** Marlon Britto  
**Data:** 2026-05-28  
**Versão:** 2.0 — Formato Trilha AI First  
**Status:** Rascunho — revisar antes de apresentar ao cliente ou à diretoria

---

## Identificação do Projeto

| Campo | Valor |
|---|---|
| Projeto | Assistente de Documentação Interna NovaTech |
| Cliente | NovaTech — Setor Logístico |
| Contratante | DB1 Global Software (DGS) |
| Horizonte | 3 meses — Discovery + Desenvolvimento + Go-live |
| Delivery Manager | Marlon Britto |
| Modelo de entrega | AI First DGS |

**Objetivo:** Construir um assistente RAG corporativo que permita à equipe de atendimento da NovaTech consultar a documentação interna em linguagem natural, recebendo respostas com indicação de fonte. Meta de negócio: reduzir o tempo médio de busca de 12 minutos para menos de 2 minutos por chamado (~192 chamados/dia com consulta à documentação).

---

#### Exercício 1.1 — Avaliação de viabilidade com fundamentos de IA

**Data:** 2026-05-28 | **Horizonte avaliado:** Discovery + Desenvolvimento + Go-live (3 meses)  
**Autor:** DM Marlon Britto / DGS  
**Status:** Rascunho — para revisão interna antes de apresentar ao cliente

---

**Objetivo**

Avaliar os riscos técnicos relacionados ao uso de IA Generativa no projeto NovaTech, com foco nos pontos que podem impactar prazo, custo e qualidade da entrega. Este documento subsidia a decisão da diretoria DB1 sobre viabilidade do projeto e serve de base para o alinhamento com o cliente no kickoff.

A solução esperada é um **assistente RAG corporativo** — o modelo responde a perguntas em linguagem natural com base exclusivamente nos documentos internos indexados, com indicação de fonte. Não é um sistema de IA irrestrito.

---

**Riscos Identificados**

**R01 — Conflito de versões na base de conhecimento**

| Atributo | Valor |
|----------|-------|
| Probabilidade | **Alta** |
| Impacto | **Qualidade / Prazo** |

A base de conhecimento da NovaTech já possui contradições documentadas entre áreas (Operações, Compliance, Comercial), sem processo de reconciliação. Um pipeline de ingestão que absorve esses conflitos sem tratamento prévio faz com que o assistente retorne respostas divergentes para a mesma pergunta — dependendo de qual documento foi recuperado.

**Risco adicional:** Se a curadoria dos conflitos ficar por conta da DGS, o esforço não está estimado no cronograma atual. Pode ser um bloqueador de prazo.

**Ação:** Definir no kickoff o responsável pela curadoria da base em cada fonte (SharePoint, Confluence, pasta de rede) na NovaTech. Criar critério de fonte autoritativa por tipo de conteúdo (ex: compliance → Compliance é a fonte verdade) antes de iniciar a ingestão.

---

**R02 — Respostas incorretas com aparência de confiança**

| Atributo | Valor |
|----------|-------|
| Probabilidade | **Média-Alta** |
| Impacto | **Qualidade / Confiança** |

Dois mecanismos distintos podem gerar respostas erradas sem que o usuário perceba:

- **Alucinação:** o modelo gera conteúdo que não está presente na base de documentos
- **Retrieval falso positivo:** o modelo recupera um documento semanticamente próximo mas contextualmente errado e responde com confiança, citando a fonte incorreta

Em conteúdos de alto impacto operacional — políticas de SLA, regras de frete, normas de compliance — uma resposta errada com aparência de confiança tem consequência direta no cliente final da NovaTech.

**Ações:**
- Implementar RAG estrito: respostas ancoradas exclusivamente no contexto recuperado, sem geração livre
- Definir limiar de confiança — abaixo do threshold, o assistente declara que não encontrou resposta adequada em vez de inferir
- Separar testes de qualidade por tipo de conteúdo (compliance, frete, SLA) antes do go-live

---

**R03 — Extração semântica pobre em planilhas XLSX**

| Atributo | Valor |
|----------|-------|
| Probabilidade | **Alta** |
| Impacto | **Qualidade / Prazo** |

As regras de cálculo de frete e tabelas de SLA estão armazenadas em XLSX — formato tabular que um pipeline de ingestão padrão fragmenta sem preservar o contexto linha/coluna. O valor numérico perde referência ao campo ao qual pertence. Resultado: respostas numericamente erradas em conteúdo de alta sensibilidade, sem que o modelo sinalize o erro.

**Ações:**
- Tratar XLSX como tipo de dado distinto no pipeline de ingestão, com estratégia de chunking específica para tabelas
- Validar manualmente os resultados de recuperação para esse tipo de conteúdo antes do go-live
- Estimar o esforço de forma separada — não está embutido no pipeline RAG genérico

---

**R04 — Degradação silenciosa por desatualização da base**

| Atributo | Valor |
|----------|-------|
| Probabilidade | **Média** |
| Impacto | **Qualidade / Confiança pós go-live** |

O Confluence é atualizado semanalmente. Sem pipeline de re-indexação automático, o assistente serve informação defasada sem sinalizar ao usuário. O risco real não é técnico — é operacional: quem na NovaTech será responsável por esse processo após o go-live?

**Ações:**
- Definir SLA de re-indexação por fonte como requisito de projeto (semanal para Confluence; mensal para SharePoint e pasta de rede)
- Mapear no kickoff o responsável interno na NovaTech para cada fonte de conhecimento
- Incluir timestamp de última atualização na resposta ao usuário como transparência

---

**R05 — Ausência de observabilidade em produção**

| Atributo | Valor |
|----------|-------|
| Probabilidade | **Alta** |
| Impacto | **Qualidade / Sustentação pós go-live** |

Sem mecanismo de feedback em produção — avaliação de respostas pelo usuário, log de confiança, detecção de padrões de erro — não há como saber quando o assistente começa a errar. Em projetos RAG corporativos, degradação de qualidade é esperada ao longo do tempo; o que diferencia é ter instrumentação para detectar e corrigir.

**Ação:** Incluir no escopo do projeto ao menos um mecanismo básico de feedback (ex: rating de resposta pelo usuário, log de feedbacks negativos, dashboard de uso). Sem isso, não há critério objetivo de "o assistente está funcionando bem".

---

**R06 — Gap de expectativa: o que a IA entrega vs. o que o cliente espera**

| Atributo | Valor |
|----------|-------|
| Probabilidade | **Alta** |
| Impacto | **Prazo / Relacionamento** |

A NovaTech não tem histórico com IA Generativa (projeto greenfield). A percepção inicial de clientes nessa situação tende a ser: "vai responder qualquer coisa, como o ChatGPT". O assistente RAG corporativo responde bem dentro do que foi indexado e configurado — não é irrestrito, não improvisa e não raciocina sobre o que não está na base. Expectativa desalinhada gera pedidos de scope change no meio do projeto.

**Ações:**
- Conduzir sessão de alinhamento de expectativas no kickoff com demonstração das capacidades **e das limitações** do modelo
- Documentar formalmente o escopo do assistente no termo de abertura ou contrato
- Apresentar exemplos reais de perguntas que o assistente responde bem e perguntas que estão fora do escopo

---

**Síntese de Riscos**

| # | Risco | Prob. | Impacto Principal |
|---|-------|-------|-------------------|
| R01 | Conflito de versões na base | Alta | Qualidade / Prazo |
| R02 | Respostas incorretas com aparência de confiança | Média-Alta | Qualidade / Confiança |
| R03 | Extração semântica pobre em XLSX | Alta | Qualidade / Prazo |
| R04 | Degradação por desatualização da base | Média | Qualidade pós go-live |
| R05 | Ausência de observabilidade em produção | Alta | Sustentação pós go-live |
| R06 | Gap de expectativa IA vs. realidade | Alta | Prazo / Relacionamento |

---

**Perguntas para o Tech Lead — antes de confirmar o cronograma de 3 meses**

**1. Curadoria da base — escopo ou premissa?**
Quem vai resolver os conflitos de versão entre documentos antes da ingestão — a DGS ou a NovaTech? Se for a DGS, esse esforço está estimado no cronograma atual? Sem resposta clara, o prazo de 3 meses tem uma incógnita não dimensionada.

**2. Pipeline de re-indexação — está dentro ou fora do escopo?**
O cronograma de 3 meses inclui o desenvolvimento, teste e entrega do pipeline automático de re-indexação (com frequência semanal para Confluence)? Ou isso está tratado como fase 2? Essa definição impacta diretamente o que o cliente recebe no go-live.

**3. Critério de aceite para go-live — quem define e como mede?**
Qual a taxa mínima de respostas corretas para considerar o assistente pronto para produção? Quem vai fazer essa avaliação, com qual metodologia e em qual sprint do cronograma? Sem critério definido e acordado, o projeto não tem saída objetiva.

---

#### Exercício 1.2 — Comunicação de expectativas com o cliente

---

**One-Pager — Como Funciona o Assistente de Documentação NovaTech**

*Proposta DB1 Global Software — 2026-05-28*

**Como funciona — em 3 passos**

```
[Atendente pergunta]  →  [Assistente interpreta]  →  [Resposta com fonte]
em linguagem natural     e localiza o trecho          baseada no conteúdo
como faria a um colega   mais relevante em            real dos documentos,
                         SharePoint, Confluence       com indicação de origem
                         e planilhas indexadas
```

**O que o assistente faz bem**

- Responde perguntas sobre procedimentos, SLAs e políticas internas
- Cita o documento de origem em cada resposta
- Disponível para toda a equipe simultaneamente — sem depender de um colega específico
- Reduz o tempo de busca de 12 minutos para menos de 2 minutos por chamado
- Sinaliza quando não encontrou resposta adequada na base — reduzindo o risco de respostas inventadas

**O que o assistente não faz**

- Não responde sobre o que não está nos documentos indexados
- Não substitui o julgamento humano em situações ambíguas ou inéditas
- Não é um ChatGPT irrestrito — trabalha dentro do acervo da NovaTech

> ⚠️ **Pré-requisito de qualidade:** O assistente é tão bom quanto a documentação que o alimenta. Documentos desatualizados, contraditórios entre áreas ou com versões conflitantes geram respostas inconsistentes. A curadoria da base antes do go-live é responsabilidade compartilhada entre NovaTech e DB1.

**Critérios de sucesso — como vamos medir**

| Critério | Meta | Quem valida |
|----------|------|-------------|
| Tempo médio de busca por chamado | < 2 min (baseline: 12 min) | Equipe de atendimento NovaTech |
| Respostas com fonte correta e identificável | 80% ou mais | Amostragem conjunta NovaTech + DB1 |
| Adoção do time após 30 dias do go-live | 70% ou mais | NovaTech (dados de uso) |

> **Monitoramento contínuo:** Os critérios de sucesso serão acompanhados após o go-live. A qualidade do assistente pode variar ao longo do tempo conforme a base de documentos é atualizada — por isso, definimos um responsável interno na NovaTech para cada fonte de conhecimento.

---

**E-mail de Resposta — Diretor de Operações NovaTech**

**[RASCUNHO — revisar antes de enviar]**

**Para:** Diretor de Operações — NovaTech  
**De:** Marlon Britto — Delivery Manager, DB1 Global Software  
**Assunto:** Re: Projeto Assistente de Documentação — Alinhamento de Expectativas e Próximos Passos

---

Olá [Nome],

Fico feliz com o entusiasmo da equipe e do CEO. A demo do Copilot que vocês viram é um ótimo ponto de referência — e é exatamente nessa direção que estamos indo.

Quero aproveitar este momento, antes do kickoff, para alinhar um ponto importante. Isso vai garantir que o projeto entregue valor real — e não gere frustração no meio do caminho.

**O assistente trabalha com o que está nos seus documentos — não além deles**

Ferramentas como o Copilot e o ChatGPT foram treinadas em bilhões de páginas da internet e respondem com base nesse treinamento — por isso parecem "saber tudo". O problema é que elas não têm acesso à documentação interna da NovaTech e, quando não sabem algo, podem gerar uma resposta plausível que não é verdadeira.

O assistente que vamos construir funciona de forma diferente e mais segura para o seu contexto: ele não "sabe" coisas por treinamento — ele **busca a resposta nos documentos internos de vocês em tempo real** e a apresenta com a indicação de qual documento foi consultado. Pense em um colaborador que leu toda a documentação da empresa e consegue apontar, em segundos, exatamente onde está a resposta — citando a fonte.

Isso também significa que ele **não improvisa**. Quando a informação não está na base, ele sinaliza isso ao invés de gerar uma resposta inventada. Esse comportamento reduz drasticamente o risco de respostas incorretas — embora não o elimine completamente, especialmente se a documentação de origem tiver inconsistências ou conflitos entre versões.

Isso tem uma implicação direta: **a qualidade das respostas depende da qualidade da documentação**. Um assistente excelente com documentos desatualizados ou contraditórios vai entregar respostas inconsistentes. Por isso, antes de iniciar o desenvolvimento, precisamos alinhar com a NovaTech quem será o responsável pela curadoria e validação de cada fonte de conhecimento — SharePoint, Confluence e planilhas. Esse ponto será um dos primeiros itens do nosso kickoff.

**O que o time de atendimento vai ganhar de fato**

Em vez de 12 minutos procurando a resposta em três sistemas diferentes, o atendente faz uma pergunta em linguagem natural e recebe a resposta em menos de 2 minutos — com a fonte para confirmar se quiser. Não elimina o julgamento humano em situações complexas, mas elimina o tempo perdido na busca.

**Como vamos medir se o projeto foi bem-sucedido**

Proponho três critérios objetivos para avaliarmos juntos no go-live:

1. **Tempo médio de busca abaixo de 2 minutos** — partindo da baseline atual de 12 minutos por chamado com consulta à documentação
2. **80% ou mais das respostas com fonte identificável e correta** — validado por amostragem conjunta: a DB1 define a metodologia, a equipe de atendimento da NovaTech realiza a validação de conteúdo, pois é quem conhece a documentação. Esse processo precisa estar agendado antes do go-live.
3. **70% ou mais do time usando o assistente após 30 dias do go-live** — indicador de que a ferramenta resolveu um problema real, não só funcionou em demo

Esses critérios garantem que o sucesso do projeto seja medido por resultado de negócio — não por impressão subjetiva. Para que funcionem, precisamos acordar no kickoff quem é o ponto focal da NovaTech para cada um deles.

Sugiro que validemos esses pontos no kickoff. Prepararemos também uma demonstração mostrando exemplos reais do que o assistente responde bem e onde ele tem limitações — para que o CEO e a liderança tenham uma visão clara e realista do que está sendo entregue.

Qualquer dúvida antes do kickoff, estou à disposição.

Abraço,  
**Marlon Britto**  
Delivery Manager — DB1 Global Software  
marlon.britto@db1.com.br

*Anexo: one-pager "Como funciona o Assistente de Documentação NovaTech"*

---

#### Exercício 1.3 — Planejamento de discovery com IA

**Modelo:** AI First DGS — Intent Phase + Human Discovery  
**Duração planejada:** 2 semanas | **Time DGS:** DM + TL + Analista + UX/PO  
**Data:** 2026-05-28 | **Autor:** DM Marlon Britto  
**Status:** Aprovado para execução

---

**Visão Geral**

O discovery segue o modelo AI First da DGS, onde agentes especializados analisam a documentação existente **antes** das entrevistas com stakeholders. Isso transforma as entrevistas: em vez de o stakeholder explicar o que existe, ele valida e prioriza o que os agentes já mapearam.

O discovery está estruturado em três camadas sequenciais:

1. **Intent Phase (Agentes)** — análise automatizada das 3 fontes de conhecimento
2. **Human Discovery** — entrevistas e validações informadas pelo output dos agentes
3. **Consolidação** — síntese, decisões de arquitetura e entrada para o Sprint 1

**Princípio fundamental:** Agentes produzem inputs tipados e rastreáveis para decisão humana. Cada agente entrega um output estruturado com fonte citável. Nenhum output de agente avança para a próxima fase sem gate humano de validação.

---

**Fase 0 — Pré-Discovery (antes do Dia 1)**

| Pré-requisito | Responsável | Prazo | Risco se não cumprido |
|---|---|---|---|
| Azure AI Services provisionado e acessível | NovaTech (TI) | D-3 | Intent Phase não inicia — RD01 🔴 |
| Acesso de leitura às 3 fontes (SharePoint, Confluence, pasta de rede) | NovaTech (TI) | D-3 | Cobertura parcial dos agentes — RD04 🟡 |
| Agenda de entrevistas confirmada (4 áreas) | DM (DGS) + NovaTech | D-3 | Entrevistas não ocorrem na janela planejada — RD02 🔴 |
| Ponto focal por área designado | NovaTech | Kickoff | Entrevistas sem interlocutor validado |
| Lista de documentos críticos por área | NovaTech | Dia 1 | Agentes priorizam sem contexto de negócio |

---

**Semana 1 — Intent Phase + Preparação Humana**

**Dias 1–2 | Agentes de IA (paralelo)**

*Setup e Configuração dos Agentes*
**Responsável:** Tech Lead | **Dependência:** Azure provisionado + acesso às fontes
Configuração das conexões com SharePoint, Confluence e pasta de rede. Validação de permissões de leitura. Definição dos parâmetros de análise.
> Esta é a única atividade sequencial antes dos agentes — se o setup travar, toda a Intent Phase atrasa.

*Agente A1 — Inventário e Mapa de Cobertura*
**Responsável:** Agente de IA | **Roda em paralelo com A2, A3, A4**
Cataloga todos os documentos acessíveis. Classifica por domínio de negócio (procedimentos, compliance, SLA, frete, segurança, devoluções).
**Output:** Matriz de cobertura — `domínio × fonte × qtd docs × última atualização × flag de qualidade`
**Limitação:** Distingue "documento existe" de "documento ausente". Não distingue "documento correto" de "documento errado".

*Agente A2 — Detecção de Conflitos e Contradições ⚡*
**Responsável:** Agente de IA | **Agente mais lento — determina fim da Intent Phase**
Cruza documentos que cobrem o mesmo tema entre fontes distintas. Detecta contradições semânticas.
**Output:** Registro de conflitos — `par de documentos, tópico, trechos contraditórios, severidade estimada`
**Limitação:** Gera falsos positivos. Dois documentos podem soar contraditórios mas se aplicar a contextos distintos.

*Agente A3 — Análise Estrutural dos XLSX*
**Responsável:** Agente de IA
Analisa cada planilha: estrutura, células mescladas, dependências entre abas. Produz score de viabilidade de extração por arquivo.
**Output:** Avaliação técnica por arquivo — `estrutura, abordagem recomendada, flags de revisão manual`
**Limitação:** Não interpreta lógica de negócio em fórmulas. Não valida se valores numéricos estão corretos.

*Agente A4 — Mapa de Gaps por Domínio*
**Responsável:** Agente de IA
Cruza o que existe contra o que deveria existir. Gera lista priorizada de lacunas por impacto de negócio.
**Output:** Relatório de gaps — `domínio, conteúdo ausente, severidade estimada, área provável responsável`
**Limitação:** Detecta gaps apenas em relação ao modelo de referência. Não detecta gaps de qualidade.

---

**Dias 2–3 | Gates Humanos de Validação (paralelo)**

🚦 **Gate 1 — Revisão da Matriz de Cobertura**
**Responsável:** DM + TL | **Input:** Output A1
Critério: DM confirma que a matriz representa adequadamente o universo documental do projeto.

🚦 **Gate 2 — Revisão do Registro de Conflitos** *(crítico — não comprimir)*
**Responsável:** DM + Analista | **Input:** Output A2
Critério: Lista de conflitos reais, priorizada por impacto, pronta para confrontar nas entrevistas.

🚦 **Gate 3 — Revisão Técnica dos XLSX**
**Responsável:** Tech Lead | **Input:** Output A3
Critério: TL classifica cada arquivo com decisão técnica de tratamento.

🚦 **Gate 4 — Revisão do Mapa de Gaps**
**Responsável:** DM + Analista | **Input:** Output A4
Critério: Lista de gaps validada, pronta para informar os roteiros de entrevista.

🚦 **Gate Síntese — Pré-Entrevistas**
**Responsável:** DM + TL | **Input:** Outputs dos Gates 1–4
Consolidação dos 4 gates. Saída: as 5 perguntas obrigatórias por área para as entrevistas.

**Preparação dos Roteiros de Entrevista** *(DM + UX/PO · PERT: 4,3h)*
Roteiro específico por área, baseado nos gaps e conflitos validados.

---

**Dias 3–5 | Entrevistas com Stakeholders NovaTech**

| Entrevista | Responsável DGS | PERT | Foco |
|---|---|---|---|
| Operações | DM + UX/PO | 6,7h | Procedimentos, regras logísticas, conhecimento tácito |
| Compliance | DM + Analista | 5,5h | Políticas regulatórias, fonte verdade |
| Comercial | DM + TL | 5,5h | Regras de frete (XLSX), tabelas de SLA, conflitos |
| Atendimento (usuários finais) | UX/PO + Analista | 8,0h | Dores reais, fluxo atual, validação da meta de 2 min |

---

**Semana 2 — Validação + Arquitetura + Consolidação**

**Dias 6–7 | Validação com Stakeholders**

| Atividade | Responsável | PERT |
|---|---|---|
| Validação conflitos c/ donos dos documentos | DM + Analista + NovaTech | 8,7h |
| Definição de fontes autoritativas por domínio | DM + TL + NovaTech | 6,5h |

**Dias 7–8 | Discovery Técnico**

| Atividade | Responsável | PERT |
|---|---|---|
| Arquitetura RAG + estratégia de chunking | TL | 8,7h |
| Requisitos pipeline de re-indexação | TL + Analista | 6,5h |

**Dias 9–10 | Consolidação**

| Atividade | Responsável | PERT |
|---|---|---|
| Síntese do discovery | DM + Analista | 12,0h |
| Backlog Sprint 1 + critérios de aceite | DM + TL + UX/PO | 8,7h |

---

**Tabela PERT Completa**

| # | Atividade | Resp. | O | M | P | PERT | DP |
|---|---|---|---|---|---|---|---|
| 01 | Setup agentes | TL | 4h | 8h | 16h | 8,7h | 2,0 |
| 02 | A1: Inventário/cobertura | IA | 4h | 8h | 16h | 8,7h | 2,0 |
| 03 | A2: Conflitos ⚡ | IA | 6h | 12h | 24h | 13,0h | 3,0 |
| 04 | A3: XLSX | IA | 3h | 6h | 12h | 6,5h | 1,5 |
| 05 | A4: Gaps | IA | 4h | 8h | 16h | 8,7h | 2,0 |
| 06 | Gate 1: cobertura | DM+TL | 2h | 4h | 8h | 4,3h | 1,0 |
| 07 | Gate 2: conflitos ⚡ | DM+An | 3h | 6h | 12h | 6,5h | 1,5 |
| 08 | Gate 3: XLSX | TL | 2h | 4h | 8h | 4,3h | 1,0 |
| 09 | Gate 4: gaps | DM+An | 2h | 4h | 8h | 4,3h | 1,0 |
| 10 | Gate síntese | DM+TL | 1h | 2h | 4h | 2,2h | 0,5 |
| 11 | Prep roteiros | DM+UX | 2h | 4h | 8h | 4,3h | 1,0 |
| 12 | Entrevista: Operações | DM+UX | 4h | 6h | 12h | 6,7h | 1,3 |
| 13 | Entrevista: Compliance | DM+An | 3h | 5h | 10h | 5,5h | 1,2 |
| 14 | Entrevista: Comercial | DM+TL | 3h | 5h | 10h | 5,5h | 1,2 |
| 15 | Entrevista: Atendimento | UX+An | 4h | 8h | 14h | 8,0h | 1,7 |
| 16 | Validação conflitos | DM+An | 4h | 8h | 16h | 8,7h | 2,0 |
| 17 | Fontes autoritativas | DM+TL | 3h | 6h | 12h | 6,5h | 1,5 |
| 18 | Arquitetura RAG | TL | 4h | 8h | 16h | 8,7h | 2,0 |
| 19 | Pipeline re-indexação | TL+An | 3h | 6h | 12h | 6,5h | 1,5 |
| 20 | Síntese discovery | DM+An | 6h | 12h | 20h | 12,0h | 2,3 |
| 21 | Backlog Sprint 1 | DM+TL | 4h | 8h | 16h | 8,7h | 2,0 |

*PERT = (O + 4M + P) / 6 | DP = (P - O) / 6*

---

**Análise de Confiança para Conclusão em 2 Semanas**

**Caminho crítico:** Setup → A2 → Gate 2 → Gate Síntese → Entrevista Atendimento → Validação Conflitos → Arquitetura RAG → Síntese

**PERT do caminho crítico:** ~82h | **Capacidade disponível:** 80h (10 dias × 8h)

| Cenário | Condição | Confiança |
|---|---|---|
| **Atual** | RD01 (Azure) e RD02 (agenda) em aberto | **~60%** |
| Azure confirmado | RD01 resolvido | ~70% |
| Agenda confirmada | RD02 resolvido | ~72% |
| **Ambos confirmados** | Premissas principais fechadas | **~82%** |
| Ambos + acesso às fontes | Três premissas fechadas | **~85%** |

> A confiança de 60% não é sinal de cronograma mal dimensionado — é o reflexo de dois pré-requisitos ainda abertos. Confirmando Azure e agenda até D-3, a confiança sobe para 82%, nível adequado para comprometer o prazo com a diretoria.

---

**Riscos do Discovery (Matriz DB1)**

| ID | Risco | Prob. | Impacto | Score DB1 | Resposta |
|---|---|---|---|---|---|
| RD01 | Azure não provisionado no início | High (4) | High (4) | 16 🔴 | Mitigate — confirmar D-3 |
| RD02 | Disponibilidade stakeholders incerta | High (4) | High (4) | 16 🔴 | Mitigate — confirmar D-3 |
| RD03 | Alto índice de falsos positivos nos agentes | Moderate (3) | Moderate (3) | 9 🟡 | Mitigate — tempo adequado no Gate 2 |
| RD04 | Acesso às fontes bloqueado ou parcial | Moderate (3) | Moderate (3) | 9 🟡 | Mitigate — solicitar acesso D-3 |

---

**Cronograma por Fase**

**Pré-Discovery — Concluir até D-3**

| Pré-requisito | Responsável | Risco |
|---|---|---|
| Azure AI Services provisionado | NovaTech TI | 🔴 RD01 |
| Acesso às 3 fontes (SharePoint, Confluence, XLSX) | NovaTech TI | 🟡 RD04 |
| Agenda de entrevistas confirmada (4 áreas) | DM DGS + NovaTech | 🔴 RD02 |
| Pontos focais por área designados | Liderança NovaTech | — |

**Semana 1**

| Fase | Dias | Atividades | PERT referência |
|---|---|---|---|
| Intent Phase (Agentes) | 1–2 | Setup + A1 + A2⚡ + A3 + A4 (paralelo) | A2 = 13,0h — determina fim |
| Gates Humanos | 2–3 | G1 + G2⚡ + G3 + G4 + Síntese + Roteiros | Gate 2 = 6,5h — não comprimir |
| Entrevistas | 3–5 | Operações + Compliance + Comercial + Atendimento | Atendimento = 8,0h |

**Semana 2**

| Fase | Dias | Atividades | PERT referência |
|---|---|---|---|
| Validação | 6–7 | Conflitos c/ donos + Fontes autoritativas | 8,7h + 6,5h |
| Discovery Técnico | 7–8 | Arquitetura RAG + Pipeline re-indexação | 8,7h + 6,5h |
| Consolidação | 9–10 | Síntese + Backlog Sprint 1 | 12,0h + 8,7h |

---

#### Informações adicionais — Como foi a estrutura para entrega

---

**Como Este Projeto Foi Construído com IA**

**O Manager Assistant**

Este projeto foi conduzido com suporte do **Manager Assistant**, um assistente especializado para Delivery Managers da DGS construído sobre o Claude (Anthropic). Ele não é um chatbot genérico — conhece a cultura DB1, os processos DGS e atua como par do DM com postura de Delivery Manager Sênior.

O Manager Assistant opera dentro do modelo **AI First DGS**: cada interação combina o contexto do projeto, skills especializadas e ferramentas para produzir outputs diretamente utilizáveis pelo DM.

**Context Files Utilizados**

| Arquivo | Conteúdo | Papel neste projeto |
|---|---|---|
| `area-context.md` | Contexto completo do cliente NovaTech: fontes, volumes, restrições, arquitetura esperada | Fonte primária de todas as análises |
| `db1-context.md` | Cultura, valores e processos da DB1 | Base para linguagem e postura nos artefatos |
| `dgs-context.md` | Modelo operacional e serviços da DGS | Referência para escopo e entregáveis |

**Skills Utilizadas**

`/especialista-ia-dgs` — Validação técnica de IA Generativa em 3 momentos distintos:
1. Crítica do documento de riscos — identificou que R05 (context window) era mecanismo causador de R02, não risco independente; adicionou risco de observabilidade/HITL ausente do rascunho
2. Crítica dos artefatos de comunicação — identificou imprecisão técnica na explicação de RAG vs. LLM no email; distinguiu alucinação de retrieval falso positivo
3. Detalhamento dos agentes da Intent Phase — aplicou Bloco 8 (Harness Engineering) para definir outputs tipados, limitações por agente e critérios de aprovação de cada gate

*Base de conhecimento usada:* Bloco 1 (Fundamentos IA), Bloco 4 (RAG), Bloco 8 (HITL/Harness Engineering)

`/par-tecnico-dm` — Tradução técnica e análise de riscos de delivery em 3 momentos:
1. Crítica do documento de riscos — identificou que R03 (XLSX) tinha impacto de prazo não estimado; fortaleceu responsabilidade compartilhada da curadoria (R01)
2. Crítica dos artefatos de comunicação — identificou claim de capacidade não garantido ("sem fila") e que pré-requisito de qualidade estava enterrado no one-pager
3. Análise do cronograma — validou viabilidade do caminho crítico, identificou dependências externas como principal risco de prazo

`/gestao-riscos-maquina-de-gestao` — Mapeamento formal dos riscos do discovery. Aplicou a Matriz de Risco DB1 (Prob × Impacto) para calcular scores e estruturar 4 riscos no padrão da Máquina de Gestão.

**Instruções e Configuração do Projeto**

O Manager Assistant opera com três camadas de configuração:

*System prompt base:* Define o papel (DM Sênior), tom (direto, sincero radical, advogado do diabo), linguagem DB1 (sem "recurso", "alocação") e regras de operação (triagem antes de solução, nunca comprometer SLAs sem validação).

*Project instructions:* Instrução específica para o projeto DGS-IA-FIRST-TRILHA, reforçando o contexto do Manager Assistant e as regras de segurança de dados (nunca expor dados do cliente em ambientes públicos).

*User preferences:* Perfil do DM Marlon Britto — direto e objetivo, sinceridade radical, postura de Delivery Manager, triagem antes de solução, análise crítica como padrão.

**Modelo de Refinamento Iterativo**

Todos os artefatos seguiram o padrão de refinamento iterativo com revisão por skills especializadas antes de gerar o arquivo final:

```
1. Triagem (AskUserQuestion)
   ↓
2. Rascunho em conversa (sem gerar arquivo)
   ↓
3. Crítica dos skills (especialista-ia-dgs + par-tecnico-dm)
   ↓
4. Refinamento baseado na crítica
   ↓
5. Validação do DM
   ↓
6. Geração do arquivo final
```

Número de problemas identificados e corrigidos por artefato:
- Documento de riscos: 3 problemas → 2 riscos reformulados, 1 novo adicionado
- Email + one-pager: 6 problemas → 4 correções no email, 4 correções no one-pager
- Discovery plan: 3 iterações → gates detalhados, riscos mapeados, confiança calculada

---

**Histórico de Decisões**

**Fase 1 — Avaliação de Riscos IA**

Contexto: DM recebeu demanda da NovaTech. Diretoria DB1 queria entender viabilidade e riscos técnicos. DM estabeleceu regra de refinamento iterativo antes de qualquer arquivo final.

Análise do `area-context.md` identificou 3 fontes de risco estrutural: base fragmentada com conflitos documentados, XLSX com regras de negócio críticas, e ciclo de re-indexação necessário para Confluence semanal.

Rascunho inicial (5 riscos) apresentado para discussão. DM adicionou gap de expectativa. Skills identificaram que R05 (context window) era mecanismo causador de R02 — fundido e novo R05 (observabilidade) adicionado. R02 aprofundado com distinção alucinação vs. retrieval falso positivo.

**Decisão de audiência:** DM confirmou audiência dupla (Diretoria DB1 + NovaTech). Impacto: tom executivo, sem jargão técnico profundo.

**Resultado:** 6 riscos finais + 3 perguntas para TL. Aprovado pelo DM.

---

**Fase 2 — Comunicação ao Cliente**

Contexto: Diretor de Operações NovaTech enviou email com expectativa "o assistente vai saber tudo" (referência ao Copilot). Risco R06 materializado imediatamente.

Email redigido com três objetivos: validar entusiasmo sem concordar, explicar RAG em linguagem não-técnica, propor critérios de sucesso mensuráveis. One-pager estruturado em 3 blocos: fluxo de funcionamento → o que faz/não faz → KPIs.

Crítica cruzada das skills identificou 6 problemas:
- *Email:* (1) explicação descrevia LLM genérico, não RAG — corrigida; (2) "em vez de inventar" criava garantia indevida — calibrada para "reduz drasticamente"; (3) KPIs sem dono — corrigidos
- *One-pager:* (4) "sem fila" era claim não garantido sem tier Azure definido — removido; (5) pré-requisito de qualidade enterrado como último bullet — destacado como bloco separado; (6) KPIs sem responsável — tabela atualizada

**Resultado:** Versão v2 de ambos aprovada pelo DM.

---

**Fase 3 — Plano de Discovery**

Contexto: Projeto aprovado. DM queria planejar discovery incorporando Intent Phase do modelo AI First DGS com gates humanos explícitos.

Triagem identificou premissas críticas: Azure (status desconhecido → RD01 score 16 🔴), disponibilidade stakeholders NovaTech (incerta → RD02 score 16 🔴), time de 4+ pessoas (habilitou paralelismo máximo).

DM solicitou mais detalhe sobre gates. `/especialista-ia-dgs` (Bloco 8 — HITL) detalhando cada agente com: o que faz, output esperado, limitação crítica e critério de aprovação do gate. Princípio central: agentes produzem inputs tipados para decisão humana, não tomam decisões.

`/gestao-riscos-maquina-de-gestao` mapeou 4 riscos com Matriz DB1. Sensitivity analysis adicionada: confirmação das premissas eleva confiança de 60% para 82–85%.

**Resultado:** Plano MD + cronograma MD entregues. Aprovado pelo DM.

---

**Artefatos Gerados Nesta Sessão**

| Arquivo | Tipo | Conteúdo |
|---|---|---|
| `2026-05-28_avaliacao-riscos-ia_novatech.md` | MD | 6 riscos IA Generativa + 3 perguntas para TL |
| `2026-05-28_email-resposta-diretor-novatech.md` | MD | Email alinhamento de expectativas (v2) |
| `2026-05-28_onepager-assistente-novatech.md` | MD | One-pager como funciona o assistente (v2) |
| `2026-05-28_plano-discovery-novatech.md` | MD | Plano completo discovery AI First |
| `2026-05-28_cronograma-discovery-novatech.md` | MD | Tabelas PERT + confiança + riscos |
| `2026-05-28_pacote-kickoff-novatech.md` | MD | Este documento — formato trilha AI First |
| `2026-05-28_pacote-kickoff-novatech.docx` | DOCX | Versão Word do pacote completo |

---

*Documento gerado com suporte do Manager Assistant — DGS AI First*  
*[RASCUNHO — revisar antes de apresentar ao cliente ou à diretoria]*