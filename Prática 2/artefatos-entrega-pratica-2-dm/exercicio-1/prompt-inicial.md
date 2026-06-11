Atue como um Delivery Manager Sênior e me ajude com as novas fases referente ao projeto da NovaTech.



Estou enviando o cenario-2-context.md com a situação atual e algumas definições em relação a fase anterior. Teremos 3 atividades para fazer.



Na primeira entrega precisamos definir  como o time vai trabalhar no modelo AI First: quais ferramentas cada papel usa, qual o fluxo de trabalho, e quais são os checkpoints humanos (validation gates). Para tanto tivemos os seguintes inputs:



- O cenário completo enviado aqui.

- Uma lista das ferramentas disponíveis no projeto:

  - GitHub Copilot (ativo para todos os devs e Tech Lead)

  - Claude (disponível para todo o time)

  - Claude Cowork (disponível para papéis não-dev)

  - Claude Design (disponível para Product Specialist)

  - Azure DevOps para boards e tracking

  - GitHub para repositório e CI/CD



Com isso precisamos:

1- Elaborar um fluxo de trabalho que mapeie, para cada papel do time, quais ferramentas de IA usa e em qual etapa do ciclo (Spec → Plan → Tasks → Implement → Review → Deploy).

2- Criar um template de checklist de validation gates — pontos onde um humano obrigatoriamente revisa e aprova antes de avançar. O checklist deve incluir ao menos:

   - Gate entre Spec e Plan (quem aprova a spec antes de gerar o plano?)

   - Gate entre Tasks geradas por IA e início de implementação (quem valida que as tasks fazem sentido?)

   - Gate entre código gerado por agente e merge (quem faz code review?)

   - Gate entre testes gerados por IA e deploy (quem valida que os testes são suficientes?)

3- Para cada gate, precisamos definir: quem aprova, o que verifica, quanto tempo tem e o que acontece se reprovar



Como saída final devemos ter: Ofluxo de trabalho, o checklist de validation gates



 

Regras: 

1- Não iremos fazer a entrega única já após esse prompt, vamos refinar juntos para chegar no documento final para cada uma das entregas que vamos fazer

2- Você deve registrar nossas interações daqui em diante ate a finalização das 3 entregas (irei te informar esse momento) para que possamos gerar um arquivo md com o historico da nossa conversa.
