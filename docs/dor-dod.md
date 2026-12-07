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
- [ ] Critérios de aceite objetivos (sem "funciona bem" ou "é rápido" sem número); os testes seguem o [modelo de testes](../README.md#tests) e o [modelo de testes de integração](../README.md#integration-tests)
- [ ] Contrato da rota definido (endpoint, status e resposta esperada), quando a tarefa cria ou muda uma rota
- [ ] Fluxos que atravessam camadas (banco, rota, permissão, tela + API) marcados no card, com os casos de teste de integração escritos pelo Tester na Planning (3 a 6 casos: objetivo, entrada esperada, resultado esperado)

## DoD — Definition of Done

Para a tarefa ser movida para **Concluído**:

> **Quem confere:** o dev marca no PR antes de pedir revisão, o revisor confere na revisão e a PO fecha com o aceite ([Task Flow](../README.md#task-flow), passos 5 a 10).

**Código e processo**

- [ ] Branch criada a partir de `develop` no padrão `<tipo>/AKA-<número>-descricao` ([estratégia de branch](estrategia-branch.md))
- [ ] Commits no padrão `<tipo>: AKA-<número> <descrição>`
- [ ] Pull Request aberto para `develop`, com o template preenchido
- [ ] **Pelo menos 1 aprovação** de outra pessoa (quem abre o PR não aprova o próprio)
- [ ] CI verde: lint, testes unitários, testes de integração e build
- [ ] Quality Gate do SonarQube Cloud aprovado no PR (pelo menos 80% de cobertura no código novo)
- [ ] Sem conflitos com `develop`; merge por **Squash and merge** e branch apagada

**Qualidade e aceite**

- [ ] Critérios de aceite da tarefa conferidos (pelo revisor e validados pela PO)
- [ ] Toda linha ou condição com lógica que o SonarQube Cloud aponta como não coberta no código novo do PR tem teste, seguindo o [modelo de testes](../README.md#tests); o que ficou sem teste de propósito está explicado no PR
- [ ] Cada regra do card tem pelo menos um teste (unitário ou de integração), com entradas que fariam o teste falhar se a regra estivesse errada; o revisor confere ao ler os testes
- [ ] Todo fluxo que depende de banco, rota, permissão ou da resposta da API tem teste de integração, seguindo o [modelo de testes de integração](../README.md#integration-tests)
- [ ] Testes de integração escritos pelo Tester, um por caso, e todos os casos com ✅ no card do Jira ([casos de teste](../README.md#integration-test-plan)); testes escritos até 2 dias antes do fim da Sprint ([prazos](../README.md#integration-deadlines))
- [ ] Decisões de produto aplicáveis verificadas
- [ ] Sem bug crítico conhecido aberto
- [ ] Documentação atualizada no Git, quando aplicável (API, modelagem, LGPD, manuais)
