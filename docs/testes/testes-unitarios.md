# Testes unitários

Guia para rodar, entender e escrever os testes unitários do **AkaVision** (backend e frontend).

> **Modelo de testes** (o que é a unidade, o que testar, quando, quem confere, templates e mapa dos testes): [README do projeto, seção Tests](../../README.md#tests). Este guia mostra como rodar e escrever os testes no dia a dia.
>
> Testes de integração ficam em outro guia: [testes-integracao.md](testes-integracao.md).

## Responsabilidades e boas práticas

- **Quem escreve os testes unitários:** o dev da tarefa. Quem escreve ou altera uma unidade com lógica escreve os testes dela, porque conhece a regra.
- **Quando os testes são escritos:** na mesma branch e no mesmo Pull Request do código, antes de pedir revisão. Correção de bug começa por um teste que falha antes da correção.
- **Quais unidades são testadas (backend):** as funções com lógica em `core_api/services/`, `core_api/utils/` e `credenciais/db_router.py`.
- **Quais unidades são testadas (frontend):** os componentes que chamam a API ou recebem entrada do usuário, e as funções em `src/utils/`, `src/composables/` e `src/services/`.
- **Como o dev sabe o que ainda falta testar:** o SonarQube Cloud analisa todo Pull Request e lista as linhas e condições do código novo que nenhum teste roda. Ver [Como decidir o que testar](#como-decidir-o-que-testar-sonarqube-cloud).
- **Como o dev é avisado se um teste falha no PR:** o check do CI fica vermelho no Pull Request e o GitHub notifica quem abriu. O GitHub não deixa mesclar enquanto os unitários estiverem vermelhos.
- **Onde ficam os resultados dos testes:** no SonarQube Cloud, que guarda o histórico de resultados e de cobertura de cada análise ([backend](https://sonarcloud.io/project/overview?id=DenariusData_API-6SEM-BACKEND), [frontend](https://sonarcloud.io/project/overview?id=DenariusData_API-6SEM-FRONTEND)).
- **Quem corrige um teste quebrado:** quem alterou o código que quebrou o teste atualiza o teste no mesmo Pull Request. Quem encontra um teste quebrado ou fraco na `develop` abre um card `test`.
- **Quem garante as boas práticas:** o revisor em todo Pull Request e o time em toda Planning, quando escolhe no SonarQube Cloud os arquivos antigos que vão ganhar teste.

## Como saber se uma função ou componente precisa de teste

Não é toda função nem todo componente. A unidade ganha teste unitário só quando passa nos sinais 1 **e** 2; o sinal 3 pega o que escapou:

1. **Onde o arquivo está.** Backend: `core_api/services/`, `core_api/utils/` e `credenciais/db_router.py`. Frontend: componente que chama a API ou recebe entrada do usuário, e funções em `src/utils/`, `src/composables/` e `src/services/`. View com banco vai para integração; model, migration, settings, componente só de layout e componente que só recebe props e exibe, sem condição, não ganham unitário.
2. **O que o código faz.** Precisa de teste quando decide algo (`if`/`else`, retorno antecipado), calcula ou transforma um valor, valida uma entrada, verifica permissão ou papel, ou trata um erro. Código que só repassa dados (constante, getter simples, chamada direta ao ORM sem condição, componente que só exibe as props) não precisa.
3. **O que o SonarQube Cloud mostra.** Depois do push, a análise do PR lista as linhas e condições do código novo sem teste: pega o que os dois primeiros sinais deixaram passar.

## O que é um teste unitário aqui

Um teste unitário verifica **uma unidade de código isolada** (uma função, um decorator, um componente Vue) sem depender de nada externo:

- sem banco de dados
- sem rede (backend, Ollama, internet)
- sem ordem entre testes: cada um prepara o que precisa

Tudo que é externo é trocado por um **mock** (um objeto falso que responde o que o teste mandar). Por isso a suíte inteira roda em menos de 1 segundo e não precisa de Docker.

## Ferramentas

| Repositório | Ferramenta | Para que serve |
|---|---|---|
| Backend | [pytest](https://docs.pytest.org) 9 | Executor de testes |
| Backend | [pytest-django](https://pytest-django.readthedocs.io) 4 | Carrega as settings do Django no pytest |
| Backend | [pytest-cov](https://pytest-cov.readthedocs.io) 7 | Relatório de cobertura |
| Backend | `unittest.mock` (biblioteca padrão) | Mocks de Ollama, `requests`, funções |
| Frontend | [Vitest](https://vitest.dev) 5 | Executor de testes (mesma config do Vite) |
| Frontend | [Vue Test Utils](https://test-utils.vuejs.org) 2 | Monta componentes Vue e simula cliques/digitação |
| Frontend | [happy-dom](https://github.com/capricorn86/happy-dom) | DOM simulado (sem abrir navegador) |

## Estrutura

```text
API-6SEM-BACKEND/
├── requirements-dev.txt        # dependências de teste (inclui requirements.txt)
├── pyproject.toml              # [tool.pytest.ini_options] e [tool.coverage.run]
└── tests/
    └── unit/
        └── test_<arquivo>.py   # um arquivo de teste por arquivo testado

API-6SEM-FRONTEND/
├── vite.config.js              # bloco "test" do Vitest (projetos unit e integration)
└── tests/
    └── unit/
        └── <Componente>.spec.js
```

Regra: o nome do arquivo de teste aponta para o arquivo testado (`jwt_auth.py` → `test_jwt_auth.py`, `LoginView.vue` → `LoginView.spec.js`). A lista completa de arquivos, com a unidade e o que cada um confere, está no [mapa de testes do README](../../README.md#tests).

## Como rodar

### Backend

Pré-requisito: Python 3.12.

```bash
cd API-6SEM-BACKEND
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements-dev.txt
pytest tests/unit
```

Saída esperada:

Todos os arquivos com pontos (`.`), um por teste, e no fim `N passed`, sem `failed` nem `error`:

```text
tests/unit/test_cors_middleware.py ..                    [  2%]
...
N passed in X.XXs
```

Comandos úteis:

```bash
pytest tests/unit -v                                   # nome de cada teste
pytest tests/unit/test_jwt_auth.py                     # um arquivo
pytest tests/unit -k expirado                          # só testes com "expirado" no nome
pytest tests/unit                                      # já mostra a cobertura e as linhas não testadas (coluna Missing)
pytest tests/unit --no-cov                             # sem cobertura (mais rápido, e para depurar com breakpoint)
pytest tests/unit --cov --cov-report=html              # relatório em htmlcov/index.html
```

### Frontend

Pré-requisito: Node 22 ou mais novo (exigido pelo Vitest 5).

```bash
cd API-6SEM-FRONTEND
npm install
npm run test:unit
```

Saída esperada:

Todos os arquivos e testes como `passed`, sem `failed`:

```text
 Test Files  N passed (N)
      Tests  N passed (N)
```

Comandos úteis:

```bash
npx vitest tests/unit                        # modo watch: reroda ao salvar
npx vitest run tests/unit/LoginView.spec.js  # um arquivo
npm run test:unit -- --reporter=verbose      # nome de cada teste
npx vitest run tests/unit -t "senha"         # só testes com "senha" no nome
npm run test:coverage                        # cobertura em coverage/index.html
```

## Anatomia de um teste

Todo teste segue o padrão **AAA** (Arrange, Act, Assert), separado por linhas em branco:

1. **Arrange**: prepara os dados e os mocks
2. **Act**: executa a unidade testada
3. **Assert**: confere o resultado

### Backend: decorator de autenticação

```python
from django.test import RequestFactory

from core_api.utils.jwt_auth import generate_token, require_role


def view(request):
    return JsonResponse({"email": request.auth_user["email"]})


def test_require_role_bloqueia_papel_sem_permissao():
    protegida = require_role("ADMINISTRADOR")(view)
    token = generate_token({"id": "1", "email": "eng@akaer.com.br", "role_code": "ENGENHARIA"})
    requisicao = RequestFactory().get("/", headers={"Authorization": f"Bearer {token}"})

    response = protegida(requisicao)

    assert response.status_code == 403
```

O `RequestFactory` do Django cria uma requisição em memória: não sobe servidor e não acessa banco.

### Backend: vários casos com `parametrize`

Em vez de copiar o mesmo teste, o `@pytest.mark.parametrize` roda a função uma vez por linha:

```python
@pytest.mark.parametrize("p1, p2, esperado", [(7, 7, "7"), (42, 43, "42-43")])
def test_formatar_paginas(p1, p2, esperado):
    assert formatar_paginas(p1, p2) == esperado
```

### Backend: mock de dependência externa

`responder_pergunta` chama o banco vetorial e o Ollama. No teste unitário as duas funções são trocadas com `patch.object`, então dá para testar só a regra de negócio (filtro de similaridade, montagem das fontes):

```python
from unittest.mock import patch

from core_api.services.rag import pergunta


def test_sem_trecho_relevante_nao_chama_a_ia():
    trecho_irrelevante = {..., "similaridade": 0.1}

    with (
        patch.object(pergunta, "buscar_trechos", return_value=[trecho_irrelevante]),
        patch.object(pergunta, "perguntar_ia") as ia,
    ):
        resultado = pergunta.responder_pergunta("Como marcar a carga?")

    ia.assert_not_called()
    assert resultado["encontrou"] is False
```

Também dá para simular falhas:

```python
def test_ollama_fora_do_ar_vira_erro_ia():
    with patch.object(pergunta.requests, "post", side_effect=requests.ConnectionError):
        with pytest.raises(ErroIA):
            pergunta._ollama("/api/chat", {})
```

### Frontend: evento de componente

```js
import { describe, expect, it } from 'vitest';
import { mount } from '@vue/test-utils';
import TermsView from '@/components/TermsView.vue';

describe('TermsView', () => {
  it('emite accept ao aceitar os termos', async () => {
    const wrapper = mount(TermsView);

    await wrapper.find('.btn-accept').trigger('click');

    expect(wrapper.emitted('accept')).toHaveLength(1);
  });
});
```

### Frontend: mock do `fetch`

O `LoginView` chama `fetch`. No unitário ele vira um `vi.fn()`, então o teste controla a resposta e confere o que foi enviado:

```js
beforeEach(() => {
  fetchMock = vi.fn();
  vi.stubGlobal('fetch', fetchMock);
});

afterEach(() => {
  vi.unstubAllGlobals();
});

it('mostra a mensagem do servidor quando o login falha', async () => {
  fetchMock.mockResolvedValue({ ok: false, json: () => Promise.resolve({ detail: 'Usuário bloqueado.' }) });
  const wrapper = mount(LoginView);

  await wrapper.find('#engineerId').setValue('eng@akaer.com.br');
  await wrapper.find('#password').setValue('errada');
  await wrapper.find('form').trigger('submit');
  await flushPromises();

  expect(wrapper.find('.alert-error').text()).toBe('Usuário bloqueado.');
});
```

`flushPromises()` espera as promessas pendentes (o `fetch` falso e o `response.json()`) terminarem antes do `expect`.

## Como decidir o que testar: SonarQube Cloud

O que precisa de teste não sai de uma lista feita à mão. Quem mostra é o SonarQube Cloud, que recebe a cobertura do CI a cada push.

### No PR (código novo)

1. Abra o PR e espere o CI terminar.
2. No PR, clique no check do **SonarQube Cloud** para abrir a análise.
3. Em **Coverage on New Code**, abra a lista de arquivos e clique em um deles.
4. Linha **vermelha**: nenhum teste passa por ela. Linha **amarela**: o teste passa, mas só por um lado do `if`/`else` (condição não coberta).
5. Escreva um teste para cada linha ou condição que tem lógica e dê push. Repita até o Quality Gate ficar verde (pelo menos 80% de cobertura no código novo).
6. Linha sem lógica (constante, reexport, getter simples) não ganha teste só para ficar verde: explique em um comentário no PR.

Dá para ver o mesmo antes do push:

```bash
pytest tests/unit         # backend: a coluna "Missing" mostra as linhas sem teste
npm run test:coverage                               # frontend: abra coverage/index.html
```

No PR, o resumo do job `sonarqube` do CI também lista as funções dos arquivos alterados que ainda têm linha sem teste (`scripts/list_untested_functions.py` no backend, `scripts/list-untested-code.js` no frontend). É só um relatório: não reprova o PR.

### No código antigo (a cada Sprint)

A lista de arquivos por linhas não cobertas está em Measures → Coverage → Uncovered Lines: [backend](https://sonarcloud.io/component_measures?id=DenariusData_API-6SEM-BACKEND&metric=uncovered_lines&view=list) e [frontend](https://sonarcloud.io/component_measures?id=DenariusData_API-6SEM-FRONTEND&metric=uncovered_lines&view=list). Na Planning, o time pega os arquivos com mais linhas não cobertas e maior complexidade e abre tarefas de teste para eles.

Scripts de deploy, de stress, dos hooks do git e as settings do Django ficam fora da conta de cobertura (`sonar.coverage.exclusions` no `sonar-project.properties`), porque as suítes não rodam esse código.

## Passo a passo para escrever um teste novo

1. Pegue uma linha ou condição que o SonarQube Cloud mostra como não coberta e ache a função ou o componente dona dela.
2. Crie o arquivo em `tests/unit/` com o nome do arquivo testado (`test_<arquivo>.py` ou `<Componente>.spec.js`), se ainda não existir.
3. Liste os casos que levam até essa linha: caminho feliz, entrada inválida, erro da dependência externa.
4. Troque toda dependência externa por mock (`patch.object` no Python, `vi.fn`/`vi.stubGlobal` no JS).
5. Escreva no padrão AAA, com o nome do teste dizendo o comportamento (`test_token_expirado_e_recusado`).
6. Rode só o arquivo novo, depois a suíte inteira.
7. Faça o teste falhar de propósito uma vez (mude o valor esperado) para ter certeza de que ele testa algo.
8. Dê push e confira no SonarQube Cloud que a linha saiu da lista.

Cobertura serve para achar o que não tem teste; não é o objetivo. O SonarQube Cloud só sabe que a linha rodou: não sabe se o teste é bom. Uma soma testada só com `0 + 0` cobre a linha e passa mesmo se o código subtrair. Por isso:

- escolha entradas que fariam o teste falhar se a regra estivesse errada (`2 + 3`, e os valores-limite);
- todo teste termina com um `assert`/`expect` que confere o resultado;
- cada regra do card tem pelo menos um teste, unitário ou de integração.

Esses três pontos quem confere é o revisor, lendo os testes; teste que não cumpre é recusado mesmo com a cobertura verde.

Se o teste precisar de banco ou de outro serviço rodando, ele não é unitário: vai para `tests/integration/`.

## CI

Os dois repositórios rodam os unitários no GitHub Actions em todo PR e push para `main` e `develop` (`.github/workflows/ci.yml`: job `test` no backend, `unit-tests` no frontend). O job roda depois do `lint`; se algum teste falhar, o PR fica vermelho. Os unitários são check obrigatório para o merge nos dois repositórios (`test` no backend, `unit-tests` no frontend), e o merge na `develop` também exige o check do SonarQube Cloud verde (ver o [modelo](../../README.md#tests)).

```text
backend:  lint ──> test ──> integration-tests
frontend: lint ──> unit-tests ──> integration-tests
```

## Problemas comuns

| Sintoma | Causa | Solução |
|---|---|---|
| `RuntimeError: Database access not allowed` | O teste tocou no banco | Use mock ou mova o teste para `tests/integration/` |
| `ModuleNotFoundError: No module named 'core_api'` | pytest rodado fora da raiz do backend | Rode `pytest` na pasta `API-6SEM-BACKEND` |
| `Unsupported engine` / erro de sintaxe ao rodar o Vitest | Node antigo | Instale Node 22+ |
| Teste do Vue passa sem esperar a resposta | Faltou `await flushPromises()` | Aguarde as promessas antes do `expect` |
