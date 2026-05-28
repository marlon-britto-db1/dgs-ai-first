# Area Context — NovaTech / Assistente de Documentação Interna

## Visão Geral do Projeto

**Cliente:** NovaTech  
**Setor:** Logística  
**Porte:** Médio (~1.200 funcionários)  
**Contratante:** DB1 Global Software  
**Horizonte:** 3 meses (discovery + desenvolvimento + go-live)

**Objetivo:** Construir um assistente de IA que permita à equipe de atendimento ao cliente consultar a documentação interna da NovaTech em linguagem natural, recebendo respostas fundamentadas com indicação de fonte.

**Meta de negócio:** Reduzir o tempo médio de busca por informação de **12 minutos para menos de 2 minutos** por chamado.

---

## Contexto Operacional

| Indicador | Valor |
|-----------|-------|
| Volume médio de chamados/dia | 320 |
| % chamados com consulta a documentação | ~60% (~192 chamados/dia) |
| Equipe de atendimento | 45 pessoas |
| Tempo médio atual de busca | 12 min/chamado |
| Meta de tempo de busca | < 2 min/chamado |

**Problema central:** Documentação fragmentada em 3 fontes distintas, sem processo unificado de revisão, com documentos que se contradizem entre versões. A equipe resolve ambiguidades de forma informal ("perguntando para quem sabe"), o que gera inconsistência nas respostas ao cliente.

---

## Fontes de Conhecimento

| Fonte | Qtde | Formato | Frequência de atualização | Responsável |
|-------|------|---------|--------------------------|-------------|
| SharePoint corporativo | ~800 docs | PDF, DOCX | Mensal | Operações, Compliance |
| Confluence (wiki interna) | ~400 páginas | HTML/Wiki | Semanal | TI, Comercial |
| Pasta de rede | ~50 planilhas | XLSX | Mensal | Comercial |

**Total estimado:** ~1.250 documentos/páginas indexáveis.

**Tipos de conteúdo:**
- Manuais de procedimento operacional
- Políticas de compliance
- Tabelas de SLA por tipo de cliente
- Regras de cálculo de frete
- Normas de segurança de carga
- Políticas de devolução
- Procedimentos de reclamação

---

## Restrições e Riscos Conhecidos

**Conflito de versões:** Documentos de áreas diferentes se contradizem. Não há processo de reconciliação — risco direto de o assistente retornar informação desatualizada ou conflitante.

**Processo de atualização descentralizado:** 3 áreas (Operações, Compliance, Comercial) atualizam documentação de forma independente, sem revisão cruzada. Qualquer pipeline de ingestão precisa tratar esse cenário.

**Planilhas XLSX:** Formato menos estruturado para extração semântica. Regras de cálculo de frete em planilha exigem atenção especial no chunking e na representação no vector store.

**Confluence (HTML/Wiki):** Atualização semanal — ciclo de re-indexação precisa acompanhar essa frequência para não servir informação defasada.

---

## Ambiente Tecnológico

- **Microsoft 365 E3** — licenças já provisionadas
- **Azure AI Services** — cliente disposto a provisionar
- **Integração alvo:** Microsoft Teams + SharePoint
- **Sem stack de IA prévia** — projeto greenfield nesse contexto

---

## Arquitetura Conceitual Esperada

O projeto é um caso clássico de **RAG corporativo** (Bloco 4 — Trilha AI First DGS):