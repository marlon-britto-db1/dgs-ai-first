Vamos para a proxima fase (#### Exercício 2.3 — Participação na construção do AGENTS.md do projeto).  Continue atuando como meu par no papel de Delivery Manager Sênior. Não se esqueça que pode recorrer a /par-tecnico-dm  e /especialista-ia-dgs  para nos ajudar.



Contexto atual: O Tech Lead está montando o AGENTS.md do repositório e pediu que cada papel contribua com a seção que lhe diz respeito. E no caso também existe a contribuição do Delivery Manager.



**Inputs fornecidos:**

- O cenário completo.

- A estrutura do repositório (ver **Anexo C**).

- A estrutura do AGENTS.md proposta pelo Tech Lead:

  ```

  # AGENTS.md — NovaTech Assistant

  ## Project Overview

  ## Tech Stack & Architecture

  ## Coding Standards (Tech Lead)

  ## Product Rules & Guardrails (Product Specialist)

  ## Testing Standards (QA)

  ## Project Management Rules (Delivery Manager)

  ## Build & Deploy

  ```

- Validation gates simulados (output do exercício 2.1 — fornecidos para que este exercício seja autossuficiente):

  ```

  Gate 1 — Spec → Plan: PS aprova requirements.md antes do TL gerar o plan.

  Gate 2 — Tasks → Implement: TL aprova tasks.md antes do Dev iniciar.

  Gate 3 — Code → Merge: TL faz code review; PR precisa de 1 approval.

  Gate 4 — Tests → Deploy: QA valida cobertura e cenários; TL aprova deploy.

  ```



Nossa missão vai ser escrever a seção **"Project Management Rules"** do AGENTS.md. Esta seção será lida por agentes de IA quando gerarem artefatos de gestão, tasks, ou documentação. Ela deve conter:



1. Regras de nomenclatura de tasks e issues (ex: formato do título, labels obrigatórias).

2. Regras de documentação de decisões (ex: toda decisão técnica ou de escopo deve ser registrada como ADR em `/docs/adr/`).

3. Definição dos validation gates em formato consumível por agentes.

4. Restrições de comunicação que afetam geração de artefatos (ex: "documentos de status devem ser em português, código e comments em inglês").



Considere os contextos em anexo e nosso entregavel deve ser a seção do AGENTS.md pronta para ser adicionada ao repositório.



Regras: 

1- Não iremos fazer a entrega única já após esse prompt, vamos refinar juntos para chegar no documento final para cada uma das entregas que vamos fazer

2- Você deve registrar nossas interações daqui em diante ate a finalização das 3 entregas (irei te informar esse momento) para que possamos gerar um arquivo md com o historico da nossa conversa.
