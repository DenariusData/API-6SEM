# Checklist de DoR e DoD

Acordo entre o time e a Product Owner sobre quando uma tarefa **pode começar** (DoR) e quando ela está **pronta** (DoD). Vale para as três Sprints; a documentação de cada Sprint está em [`sprints/`](sprints/).

## DoR — Definition of Ready

Antes de uma tarefa entrar na Sprint e ser atribuída a alguém:

> **Quem confere:** a PO escreve os critérios de aceite no refinamento e o time confere o DoR na Planning ([Task Flow](../README.md#task-flow), passos 1 e 2).

**Sobre a história e a tarefa**

- [ ] Título claro e descrição bem definida (no Jira)
- [ ] User story no formato "Como [papel], quero [ação], para [benefício]", com **critérios de aceite** escritos e testáveis
- [ ] Decisões de produto (regras de negócio) aplicáveis identificadas e citadas (ex.: D9, D11)
- [ ] Requisito funcional ou não funcional ligado à tarefa (label `RFxx` / `RNFxx` no Jira)
- [ ] Estimada pelo time, **em horas**, com duração prevista **menor que 8 horas** por tarefa
- [ ] Sem dependência bloqueadora conhecida
- [ ] Entendimento validado com o time na Planning

**Sobre os artefatos**

- [ ] Wireframe anexado, quando a tarefa tem tela
- [ ] Modelo de dados disponível, quando a tarefa mexe no banco ([modelagem](https://github.com/DenariusData/API-6SEM-BACKEND/blob/develop/docs/modelagem-banco/modelagem-dados.md))
- [ ] Critérios de aceite objetivos o bastante para virar teste automatizado; o dev monta o plano de testes no PR seguindo o [modelo de testes](../README.md#tests) e o [modelo de testes de integração](../README.md#integration-tests)
- [ ] Contrato da rota definido (endpoint, status e resposta esperada), quando a tarefa cria ou muda uma rota

## DoD — Definition of Done

Para a tarefa ser movida para **Concluído**:

> **Quem confere:** o dev marca no PR antes de pedir revisão, o revisor confere na revisão e a PO fecha com o aceite ([Task Flow](../README.md#task-flow), passos 5 a 9).

**Código e processo**

- [ ] Branch criada a partir de `develop` no padrão `<tipo>/AKA-<número>-descricao` ([estratégia de branch](estrategia-branch.md))
- [ ] Commits no padrão `<tipo>: AKA-<número> <descrição>`
- [ ] Pull Request aberto para `develop`, com o template preenchido (descrição, tarefa, como testar, plano de testes, checklists)
- [ ] **Pelo menos 1 aprovação** de outra pessoa (quem abre o PR não aprova o próprio)
- [ ] CI verde: lint, testes unitários, testes de integração e build
- [ ] Análise do SonarQube Cloud sem reprovação no Quality Gate
- [ ] Sem conflitos com `develop`; merge por **Squash and merge** e branch apagada

**Qualidade e aceite**

- [ ] Critérios de aceite da tarefa conferidos (pelo revisor e validados pela PO)
- [ ] Plano de testes do PR cobrindo todos os critérios de aceite e checklist de testes marcado, seguindo o [modelo de testes](../README.md#tests), quando a tarefa tem código
- [ ] Checklist de testes de integração marcado, seguindo o [modelo de testes de integração](../README.md#integration-tests), quando um critério depende de banco, rota, permissão ou da resposta da API
- [ ] Decisões de produto aplicáveis verificadas
- [ ] Sem bug crítico conhecido aberto
- [ ] Documentação atualizada no Git, quando aplicável (API, modelagem, LGPD, manuais)
