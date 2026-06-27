# Cenário-Âncora 3 — Fase de Governança e Validação

## Tópicos cobertos
- Harness Engineering: HITL (Human-in-the-Loop) e Structured Outputs
- Revisão Crítica de Outputs de IA

## Ferramentas disponíveis para os participantes
- **Claude** (chat) — todos os papéis
- **GitHub Copilot** — desenvolvedores e Tech Lead
- **Claude Cowork** — Delivery Manager, Product Specialist, QA
- **Claude Design** — Product Specialist

## Documentos de apoio
- **Anexo A — Documentação Simulada da NovaTech:** Fonte de verdade para avaliação de respostas do assistente e design de guardrails.
- **Anexo B — Chunks de Referência do Pipeline de RAG:** Chunks e mapa de cobertura para testes de regressão e avaliação de retrieval.
- **Anexo C — Estrutura do Repositório:** Mapa de diretórios e convenções, relevante para exercícios de harness e revisão de código.

---

## O Cenário (continuação)

O assistente de IA da NovaTech está em desenvolvimento. O pipeline de RAG está funcional, os primeiros endpoints foram implementados, e o bot do Teams responde perguntas de teste. Mas antes do go-live, o time precisa garantir que o sistema é confiável e governável.

Esta fase usa os artefatos produzidos nas fases anteriores: as ADRs e o pipeline de RAG da fase de entendimento (cenário 1), e o AGENTS.md, as specs SDD, as skills e os guardrails da fase de estruturação (cenário 2). O harness que será trabalhado agora amarra tudo isso num sistema de governança.

### O que foi construído até agora

- O pipeline de ingestão processa 847 documentos e os indexa no Azure AI Search.
- O query endpoint recebe perguntas via POST, busca chunks, e retorna respostas com citação de fonte.
- O bot do Teams funciona em ambiente de staging, acessível por 5 atendentes-piloto.
- O AGENTS.md (construído pelo time no cenário 2), as specs SDD e as skills estão no repositório e sendo usadas pelo Copilot.
- Os guardrails de produto foram formalizados pelo Product Specialist (cenário 2) em DEVE / NÃO DEVE / QUANDO EM DÚVIDA.
- Testes de integração cobrem ~75% do código.

### O que foi descoberto durante o desenvolvimento

- Em testes internos, **12% das respostas estavam incorretas**: alucinação, documento desatualizado, e chunk incorreto recuperado.
- As respostas do assistente são retornadas como texto livre. Não há um formato estruturado garantindo que campos obrigatórios (fonte, confiança) sempre estejam presentes — quando o modelo "esquece" de incluir a fonte, nada impede a resposta de seguir.
- Um desenvolvedor gerou com o Copilot um módulo de feedback que ignorou regras do AGENTS.md (não usou Zod, logou dados sensíveis do atendente).
- A NovaTech pediu uma demonstração para a diretoria em 2 semanas.

### O desafio desta fase

O time precisa:
1. Reforçar o harness — o conjunto de verificações e limites que torna o assistente confiável, usando **structured outputs** (forçar o modelo a responder em formato validável) e **human-in-the-loop** (pontos onde um humano valida antes de prosseguir).
2. Aplicar revisão crítica ao que foi gerado por IA: código, respostas do assistente, testes.

### Conceitos-chave desta fase

- **Structured Outputs:** Em vez de deixar o modelo responder em texto livre, define-se um formato (JSON) que a resposta DEVE seguir, com campos obrigatórios (ex: `answer`, `source_document`, `confidence_score`). Respostas que não seguem o formato são rejeitadas programaticamente. Reduz campos faltantes e facilita a validação automática.
- **Human-in-the-Loop (HITL):** Pontos do fluxo onde a validação final é de um humano, não do modelo. O harness define onde HITL é obrigatório, com base no risco da decisão (ex: respostas de baixa confiança sobre temas sensíveis).

---

## Exercícios por Papel

> Cada papel tem 2 exercícios neste cenário: um focado em **Harness Engineering** e outro em **Revisão Crítica de Outputs de IA**.

---

### DELIVERY MANAGER

#### Exercício 3.1 — Critérios de go-live com harness de governança

**Tópico:** Harness Engineering

**Contexto:** A demo para a diretoria da NovaTech é em 2 semanas. Você precisa definir o que precisa estar funcionando para que o go-live seja autorizado.

**Ferramentas a utilizar:** Claude (chat) + Claude Cowork

**Inputs fornecidos:**
- O cenário completo acima.
- O framework de harness (5 camadas): *"(1) Tool orchestration — coordenação de ferramentas e agentes. (2) Verification loops — verificação automática de outputs. (3) Context & memory — manutenção de contexto entre interações. (4) Guardrails — limites que o sistema não pode ultrapassar, incluindo pontos de human-in-the-loop. (5) Observability — visibilidade do que acontece em produção."*

**Tarefa:**
1. Usando o **Claude**, defina critérios de go-live organizados pelas 5 camadas do harness. Para cada camada, especifique o que precisa estar pronto e classifique cada critério como **bloqueante** (sem isso não vai ao ar) ou **desejável** (pode ir ao ar sem). Inclua ao menos um ponto de human-in-the-loop (ex: respostas de baixa confiança sobre carga perigosa passam por revisão humana antes de chegar ao atendente).

2. Usando o **Claude Cowork**, crie um dashboard de readiness do go-live mostrando o status de cada critério (verde/amarelo/vermelho), responsável, e data-alvo.

3. Defina um plano de rollback simples: qual o sinal de que algo deu errado, quem decide desligar, e qual a ação.

**Entregável:** Os critérios de go-live, o dashboard do Cowork, e o plano de rollback.

**Critérios de avaliação:**
- Os critérios são organizados pelas 5 camadas do harness (não é lista genérica).
- A distinção bloqueante vs desejável demonstra pragmatismo.
- Há ao menos um ponto de HITL concreto.
- O plano de rollback tem trigger, responsável e ação (não é "avaliar a situação").

---

#### Exercício 3.2 — Plano de observabilidade e melhoria contínua

**Tópico:** Revisão Crítica de Outputs de IA (aplicada a monitoramento)

**Contexto:** Após o go-live, o assistente precisa ser monitorado. Você garante que o time saiba quando algo dá errado e tenha processo para corrigir.

**Ferramentas a utilizar:** Claude (chat) + Claude Cowork

**Inputs fornecidos:**
- O cenário completo.
- As dimensões de observabilidade: *"métricas de uso (perguntas/dia, tempo de resposta), métricas de qualidade (% de feedback negativo, % de escalações), métricas técnicas (latência, taxa de erro), e métricas de conteúdo (documentos mais consultados, perguntas sem resposta)."*
- A expectativa da NovaTech: *"Queremos um relatório semanal que mostre se o assistente está melhorando ou piorando."*

**Tarefa:**
1. Usando o **Claude**, defina um plano de observabilidade com: quais métricas coletar (cobrindo as 4 dimensões), 2-3 alertas com thresholds concretos (ex: "se feedback negativo > 15% em 24h, notificar o time"), e como o feedback dos atendentes vira melhoria do assistente (feedback loop simples).

2. Usando o **Claude Cowork**, crie o template do relatório semanal para a NovaTech: 1 página com KPIs principais, tendência (melhorou/piorou), e ações planejadas.

**Entregável:** O plano de observabilidade, e o template de relatório gerado pelo Cowork.

**Critérios de avaliação:**
- As métricas cobrem as 4 dimensões.
- Os alertas têm thresholds concretos (não "monitorar se piora").
- O feedback loop conecta o atendente à correção no assistente.
- O template é claro para um executivo entender em 2 minutos.

---