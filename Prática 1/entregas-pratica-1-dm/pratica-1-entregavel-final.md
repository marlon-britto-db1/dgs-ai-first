#### Exercício 1.1 — Avaliação de viabilidade com fundamentos de IA
# Avaliação de Riscos — IA Generativa
**Projeto:** Assistente de Documentação Interna — NovaTech  
**Cliente:** NovaTech | **Setor:** Logística  
**Contratante:** DB1 Global Software (DGS)  
**Data:** 2026-05-28  
**Horizonte avaliado:** Discovery + Desenvolvimento + Go-live (3 meses)  
**Autor:** DM Marlon Britto / DGS  
**Status:** Rascunho — para revisão interna antes de apresentar ao cliente

---

## Objetivo

Avaliar os riscos técnicos relacionados ao uso de IA Generativa no projeto NovaTech, com foco nos pontos que podem impactar prazo, custo e qualidade da entrega. Este documento subsidia a decisão da diretoria DB1 sobre viabilidade do projeto e serve de base para o alinhamento com o cliente no kickoff.

A solução esperada é um **assistente RAG corporativo** — o modelo responde a perguntas em linguagem natural com base exclusivamente nos documentos internos indexados, com indicação de fonte. Não é um sistema de IA irrestrito.

---

## Riscos Identificados

### R01 — Conflito de versões na base de conhecimento

| Atributo | Valor |
|----------|-------|
| Probabilidade | **Alta** |
| Impacto | **Qualidade / Prazo** |

**Contexto:** A base de conhecimento da NovaTech já possui contradições documentadas entre áreas (Operações, Compliance, Comercial), sem processo de reconciliação. Um pipeline de ingestão que absorve esses conflitos sem tratamento prévio faz com que o assistente retorne respostas divergentes para a mesma pergunta — dependendo de qual documento foi recuperado.

**Risco adicional:** Se a curadoria dos conflitos ficar por conta da DGS, o esforço não está estimado no cronograma atual. Pode ser um bloqueador de prazo.

**Ação:** Definir no kickoff o responsável pela curadoria da base em cada fonte (SharePoint, Confluence, pasta de rede) na NovaTech. Criar critério de fonte autoritativa por tipo de conteúdo (ex: compliance → Compliance é a fonte verdade) antes de iniciar a ingestão.

---

### R02 — Respostas incorretas com aparência de confiança

| Atributo | Valor |
|----------|-------|
| Probabilidade | **Média-Alta** |
| Impacto | **Qualidade / Confiança** |

**Contexto:** Dois mecanismos distintos podem gerar respostas erradas sem que o usuário perceba:

- **Alucinação:** o modelo gera conteúdo que não está presente na base de documentos
- **Retrieval falso positivo:** o modelo recupera um documento semanticamente próximo mas contextualmente errado e responde com confiança, citando a fonte incorreta

Em conteúdos de alto impacto operacional — políticas de SLA, regras de frete, normas de compliance — uma resposta errada com aparência de confiança tem consequência direta no cliente final da NovaTech.

**Ações:**
- Implementar RAG estrito: respostas ancoradas exclusivamente no contexto recuperado, sem geração livre
- Definir limiar de confiança — abaixo do threshold, o assistente declara que não encontrou resposta adequada em vez de inferir
- Separar testes de qualidade por tipo de conteúdo (compliance, frete, SLA) antes do go-live

---

### R03 — Extração semântica pobre em planilhas XLSX

| Atributo | Valor |
|----------|-------|
| Probabilidade | **Alta** |
| Impacto | **Qualidade / Prazo** |

**Contexto:** As regras de cálculo de frete e tabelas de SLA estão armazenadas em XLSX — formato tabular que um pipeline de ingestão padrão fragmenta sem preservar o contexto linha/coluna. O valor numérico perde referência ao campo ao qual pertence. Resultado: respostas numericamente erradas em conteúdo de alta sensibilidade, sem que o modelo sinalize o erro.

**Ações:**
- Tratar XLSX como tipo de dado distinto no pipeline de ingestão, com estratégia de chunking específica para tabelas
- Validar manualmente os resultados de recuperação para esse tipo de conteúdo antes do go-live
- Estimar o esforço de forma separada — não está embutido no pipeline RAG genérico

---

### R04 — Degradação silenciosa por desatualização da base

| Atributo | Valor |
|----------|-------|
| Probabilidade | **Média** |
| Impacto | **Qualidade / Confiança pós go-live** |

**Contexto:** O Confluence é atualizado semanalmente. Sem pipeline de re-indexação automático, o assistente serve informação defasada sem sinalizar ao usuário. O risco real não é técnico — é operacional: quem na NovaTech será responsável por esse processo após o go-live? Se não houver um dono interno, a degradação de qualidade será invisível.

**Ações:**
- Definir SLA de re-indexação por fonte como requisito de projeto (semanal para Confluence; mensal para SharePoint e pasta de rede)
- Mapear no kickoff o responsável interno na NovaTech para cada fonte de conhecimento
- Incluir timestamp de última atualização na resposta ao usuário como transparência

---

### R05 — Ausência de observabilidade em produção

| Atributo | Valor |
|----------|-------|
| Probabilidade | **Alta** |
| Impacto | **Qualidade / Sustentação pós go-live** |

**Contexto:** Sem mecanismo de feedback em produção — avaliação de respostas pelo usuário, log de confiança, detecção de padrões de erro — não há como saber quando o assistente começa a errar. Em projetos RAG corporativos, degradação de qualidade é esperada ao longo do tempo; o que diferencia é ter instrumentação para detectar e corrigir. Um go-live sem observabilidade entrega o produto, mas não garante que ele continue funcionando adequadamente.

**Ação:** Incluir no escopo do projeto ao menos um mecanismo básico de feedback (ex: rating de resposta pelo usuário, log de feedbacks negativos, dashboard de uso). Sem isso, não há critério objetivo de "o assistente está funcionando bem".

---

### R06 — Gap de expectativa: o que a IA entrega vs. o que o cliente espera

| Atributo | Valor |
|----------|-------|
| Probabilidade | **Alta** |
| Impacto | **Prazo / Relacionamento** |

**Contexto:** A NovaTech não tem histórico com IA Generativa (projeto greenfield). A percepção inicial de clientes nessa situação tende a ser: "vai responder qualquer coisa, como o ChatGPT". O assistente RAG corporativo responde bem dentro do que foi indexado e configurado — não é irrestrito, não improvisa e não raciocina sobre o que não está na base. Expectativa desalinhada gera pedidos de scope change no meio do projeto, retrabalho e desgaste no relacionamento.

**Ações:**
- Conduzir sessão de alinhamento de expectativas no kickoff com demonstração das capacidades **e das limitações** do modelo
- Documentar formalmente o escopo do assistente (o que faz, o que não faz) no termo de abertura ou contrato
- Apresentar exemplos reais de perguntas que o assistente responde bem e perguntas que estão fora do escopo

---

## Síntese de Riscos

| # | Risco | Prob. | Impacto Principal |
|---|-------|-------|-------------------|
| R01 | Conflito de versões na base | Alta | Qualidade / Prazo |
| R02 | Respostas incorretas com aparência de confiança | Média-Alta | Qualidade / Confiança |
| R03 | Extração semântica pobre em XLSX | Alta | Qualidade / Prazo |
| R04 | Degradação por desatualização da base | Média | Qualidade pós go-live |
| R05 | Ausência de observabilidade em produção | Alta | Sustentação pós go-live |
| R06 | Gap de expectativa IA vs. realidade | Alta | Prazo / Relacionamento |

---

## Perguntas para o Tech Lead — antes de confirmar o cronograma de 3 meses

**1. Curadoria da base — escopo ou premissa?**
Quem vai resolver os conflitos de versão entre documentos antes da ingestão — a DGS ou a NovaTech? Se for a DGS, esse esforço está estimado no cronograma atual? Sem resposta clara, o prazo de 3 meses tem uma incógnita não dimensionada.

**2. Pipeline de re-indexação — está dentro ou fora do escopo?**
O cronograma de 3 meses inclui o desenvolvimento, teste e entrega do pipeline automático de re-indexação (com frequência semanal para Confluence)? Ou isso está tratado como fase 2? Essa definição impacta diretamente o que o cliente recebe no go-live.

**3. Critério de aceite para go-live — quem define e como mede?**
Qual a taxa mínima de respostas corretas para considerar o assistente pronto para produção? Quem vai fazer essa avaliação, com qual metodologia e em qual sprint do cronograma? Sem critério definido e acordado, o projeto não tem saída objetiva — o go-live fica sujeito a percepção subjetiva do cliente.

---

*Documento gerado com suporte do Manager Assistant — DGS AI First*  
*[RASCUNHO — revisar antes de apresentar ao cliente ou à diretoria]*

