<br />
<span id="denarius-data"></span>

# <p align="center">Denarius Data</p>

<p align="center"><strong>AkaVision</strong> — Technical Document Classifier</p>

<p align="center">
    <a href="#challenge">Challenge</a>  |
    <a href="#solution">Solution</a>  |
    <a href="#product-decisions">Product Decisions</a>  |
    <a href="#product-backlog">Product Backlog</a>  |
    <a href="#dor">DoR</a>  |
    <a href="#dod">DoD</a>  |
    <a href="#task-flow">Task Flow</a>  |
    <a href="#tests">Tests</a>  |
    <a href="#sprint-schedule">Sprint Schedule</a>  |
    <a href="#technologies">Technologies</a> |
    <a href="#getting-started">Getting Started</a> |
    <a href="#api-documentation">API Documentation</a> |
    <a href="#database-modeling">Database Modeling</a> |
    <a href="#team">Team</a> |
    <a href="#project-guidelines">Project Guidelines</a>
</p>

> Project Status: **Sprint 3 delivered — Review 11/23–11/27 · Fair 12/03** <br /><br />
> Documentation Folder: [Link](docs/) 📄 <br /><br />
> Repositories: [Backend](https://github.com/DenariusData/API-6SEM-BACKEND) · [Frontend](https://github.com/DenariusData/API-6SEM-FRONTEND) <br /><br />

| 📚 Documentation | |
|---|---|
| [Installation Manual](docs/manual-instalacao.md) | Run the whole system locally, step by step |
| [User Manual](docs/manual-usuario.md) | How to use each screen, by profile |
| [API Documentation](docs/api.md) | Every route, with request, response and errors |
| [Data Model](https://github.com/DenariusData/API-6SEM-BACKEND/blob/develop/docs/modelagem-banco/modelagem-dados.md) | Both databases, tables and rules |
| [LGPD](docs/lgpd.md) · [Personal Data Inventory](docs/inventario-dados-pessoais.md) | Pseudonymization, logs and de-identification records |
| [DoR and DoD checklist](docs/dor-dod.md) · [Branch Strategy](docs/estrategia-branch.md) | Team process |
| [Sprint 1](docs/sprints/sprint-1.md) · [Sprint 2](docs/sprints/sprint-2.md) · [Sprint 3](docs/sprints/sprint-3.md) | Backlog, owners and delivery of each Sprint |

---

<span id="challenge"></span>

# 🏅 Challenge

**AKAER** deals with the management of technical documents, an activity that demands significant time due to the volume and complexity of the concepts involved.

Today, a professional needs to read each document, manually associate it with technical standards and other related documents already stored in the company's databases, and assign labels to make future searches easier. Being a manual process, it takes hours of work and is prone to errors.

The core challenge of this initiative is to build a **technical document classifier** capable of ingesting, classifying, and indexing documents — supporting natural language search grounded in the actual archive, while enforcing access control by confidentiality level and compliance with LGPD.

---

<span id="solution"></span>

# 🏅 Solution

The proposed solution is a **document classification and retrieval platform** running entirely on **local infrastructure**, with no dependency on external APIs for document processing or answer generation.

The system will enable:

- Upload and classification of technical documents by confidentiality level (Public, Internal, Restricted, Confidential, Sensitive)
- Text extraction and OCR for scanned documents, preserving structure for citation by excerpt
- Semantic search over the archive using locally hosted embeddings
- Natural language question answering, with every claim traceable back to a document, revision, page and section
- Access control combining document classification and user profile, enforced at retrieval time
- Compliance with LGPD through data anonymization, access logging and de-characterization records

The goal is to reduce the manual effort of reading, classifying and cross-referencing technical documents, while keeping every answer auditable and grounded in the company's own archive.

→ [Back to top](#denarius-data)

---

## 📋 Non-Functional Requirements

| ID | Non-Functional Requirement | Description |
|---|---|---|
| RNF01 | API Documentation | The system must provide clear, comprehensive documentation for all API endpoints. |
| RNF02 | Data / Database Modeling | The system must implement a well-structured data model supporting the document taxonomy and classification rules. |
| RNF03 | LGPD Anonymization | The system must implement data anonymization mechanisms in compliance with the LGPD. |
| RNF04 | Access & Manipulation Logs | The system must record immutable logs of data access and manipulation. |
| RNF05 | De-characterization Records | The system must keep records of database de-characterization procedures. |

---

<span id="product-decisions"></span>

## 📐 Product Decisions

Closed decisions made by the Product Owner that orient every User Story. Changing one of these requires reviewing the affected stories.

| ID | Topic | Decision |
|---|---|---|
| D1 | Architecture | Document processing and answer generation run on a local model. No external AI API calls in the document pipeline. |
| D2 | AI | Every AI answer cites the source document and revision. |
| D3 | AI | The answer is split into "Extracted from document" and "AI interpretation" blocks, with a notice that the interpretation is not an official company determination. |
| D4 | Taxonomy | The taxonomy has three levels: Area, Category and Subcategory, plus free tags. |
| D5 | Data Model | A document can belong to multiple areas (N:N relationship), with exactly one marked as the **primary area** and the rest as secondary. A document is never duplicated across areas. |
| D6 | Metadata | Reference standard is an optional field. A document without an associated standard enters the archive normally. |
| D7 | Metadata | **Updated.** Required upload fields (16 total): title, identifier/code, document type, revision number, issue date, effective date (when applicable), responsible area, category and subcategory, status, classification level, origin/source, document owner, language, related standard (when applicable), validity date (when applicable), original file. |
| D8 | Security | **Updated.** Four classification levels exist: **Public, Internal, Restricted, Confidential** (the previous fifth level, Sensitive, was removed). |
| D9 | Security | **Updated.** Permission is the combination of **user/group + area + classification**. Belonging to an area does NOT automatically grant access to every document in that area. A document may also carry its own restriction outside the general rule, for exceptional cases. |
| D10 | Security | **Updated.** AI-processing authorization is a policy separate from classification: Public = allowed · Internal = allowed per policy · Restricted = requires explicit authorization · Confidential = blocked by default. The system records who authorized processing, when, and which document version. |
| D11 | Security | **Updated.** Without permission, minimal existence applies: the user sees only an "access not authorized" message — no title, excerpt, summary or content. For sensitive documents, not even the title is shown. |
| D12 | Process | Publishing flow: Upload → Initial classification → Validation → Available. Whoever uploads a document cannot approve their own document. |
| D13 | Process | **Updated.** Requests for a missing document are routed by the **area of the category**, with a central governance area handling exceptions where no owner is defined. |
| D14 | AI | The archive may contain English documents; questions may be asked in Portuguese or English. The answer is given in the language of the question, while the cited excerpt stays in its original language. Supported languages are kept in configuration, so new ones can be added without changing the system structure. |
| D15 | Performance | Term search under 2 seconds; AI query under 10 seconds. |
| D16 | Validation | Product validation scenario: material compatibility, in Engineering. |
| D17 | Data Model | **New.** Documents can be related to one another: Complements, Amends, References, Supersedes. Relations are registered once and shown on both linked documents' records. |
| D18 | Data Model | **New.** Document status: Current, Superseded, Cancelled, Under Review. Only the Current version appears in search; older versions remain visible in history with their corresponding status. |
| D19 | Security | **New.** Requests for access to a blocked document are always routed to the document's or owning area's responsible party — never to a fixed administrative area. |
| D20 | Taxonomy | **New.** Nine accepted document types: Standards/Regulations, Internal Procedures, Manuals, Instructions, Circulars, Bulletins, Reports, Manufacturer Documents, Complementary/Reference Documents. No closed taxonomy exists at the client; the team proposes the structure and validates it in writing before loading it into the system. |
 

---

<span id="product-backlog"></span>

## 🧵 Product Backlog

### 📋 Epics Legend

| Epic | Name |
|---|---|
| E1 | Ingestion and Document Processing |
| E2 | Classification and Access Control |
| E3 | AI-Powered Query |
| E4 | Infrastructure and Testing Base |
| E5 | Privacy and LGPD Compliance |

---

### ✅ Backlog Items Table

| ID | Epic | User Story | Priority | Points | Sprint | Status |
|---|---|---|---|---|---|---|
| US-01 | E4 | As the technical team, I want the LLM and embeddings model running on local infrastructure, so that we comply with the restriction of not using external APIs. | Very High | 8 | 1 | To Do |
| US-02 | E1 | As the technical team, I want the data structure implemented according to decisions D4, D7, so that it supports upload and search. | Very High | 5 | 1 | To Do |
| US-03 | E1 | As a collaborator, I want to upload a document with its metadata, so that it is added to the archive. | Very High | 5 | 1 | To Do |
| US-04 | E1 | As the system, I want to extract text from PDFs and Office files while preserving structure, so that citation by excerpt is possible. | Very High | 5 | 1 | To Do |
| US-05 | E4 | As the team, I want a representative test base loaded, so that we can develop and demo the product. | Very High | 3 | 1 | To Do |
| US-06 | E2 | As an administrator, I want to manage users and profiles, so that access control is supported. | Very High | 4 | 1 | To Do |
| US-19 | E5 | As the compliance lead, I want personal data stored in a separate, access-restricted database, so that the document archive never holds personal data directly. | Very High | 8 | 1 | To Do |
| US-20 | E5 | As the platform owner, I want a Terms of Use, Privacy Notice and Consent form published with version control, so that users accept them before their first access. | Very High | 13 | 1 | To Do |
| US-21 | E5 | As the system, I want to record an immutable log of every data access and action, so that we can audit usage without exposing personal data. | Very High | 5 | 1 | To Do |
| US-22 | E5 | As the compliance lead, I want a separate AI-processing authorization policy per document, so that sensitive content is never processed without explicit approval. | Very High | 5 | 1 | To Do |
| US-07 | E1 | As the system, I want to apply OCR to scanned documents, so that the historical archive becomes searchable. | High | 8 | 2 | To Do |
| US-08 | E1 | As the system, I want to split documents into chunks and index them, so that semantic search is possible. | High | 8 | 2 | To Do |
| US-09 | E2 | As a document manager, I want to classify documents as Public, Internal, Restricted or Confidential. | High | 3 | 2 | To Do |
| US-10 | E2 | As the document management lead, I want to validate the classification before a document becomes available. | High | 5 | 2 | To Do |
| US-11 | E2 | As an administrator, I want to grant access by combining user/group, area and document classification. | High | 8 | 2 | To Do |
| US-23 | E5 | As the compliance lead, I want the personal data database encrypted at rest, so that data stays protected even if storage is compromised. | High | 5 | 2 | To Do |
| US-24 | E5 | As a user, I want a "My Data" screen to view and edit my own name, phone and role, so that I control my personal information. | High | 5 | 2 | To Do |
| US-25 | E5 | As a user, I want to review, accept or cancel optional consent terms at any time, so that I stay in control of optional data uses. | High | 5 | 2 | To Do |
| US-26 | E5 | As a user, I want to permanently delete my account, so that my personal data is fully removed while my uploaded documents remain attributed to "Removed User." | High | 8 | 2 | To Do |
| US-12 | E1 | As a user, I want the system to identify the current revision, so that I don't consult an obsolete version. | Medium | 3 | 2 | To Do |
| US-13 | E3 | As a user, I want to ask a question in natural language and receive an objective, source-grounded answer. | Low | 13 | 3 | To Do |
| US-14 | E2 | As the system, I want to filter excerpts by user permission before building the model's context. | Low | 5 | 3 | To Do |
| US-15 | E3 | As a user, I want to ask about English documents in Portuguese and receive the answer in Portuguese. | Low | 5 | 3 | To Do |
| US-16 | E3 | As a user, I want the answer to make explicit the relationship between information from different documents. | Low | 5 | 3 | To Do |
| US-17 | E3 | As a user, I want to open the document at the exact cited excerpt, so that I can validate the information. | Low | 3 | 3 | To Do |
| US-18 | E1 | As a user, I want to request access to a blocked document or request the inclusion of a missing one. | Low | 5 | 3 | To Do |
| US-27 | E5 | As a user, I want to export all my personal data in a portable format, so that I can exercise my LGPD data-portability right. | Low | 5 | 3 | To Do |
| US-28 | E5 | As the security team, I want alerts on abnormal login attempts or mass downloads, so that we can react quickly to suspicious activity. | Low | 5 | 3 | To Do |
| US-29 | E5 | As an auditor, I want to query the access log by user, period and action with export, and be sure no one can alter or delete it, so that we have a trustworthy audit trail. | Low | 5 | 3 | To Do |
 

→ [Back to top](#denarius-data)

---

<span id="dor"></span>

# 🏃‍♂️ DoR — Definition of Ready

> Full checklist used in the Sprints: [DoR and DoD checklist](docs/dor-dod.md). <br />
> Who checks: the PO writes the acceptance criteria in refinement and the team checks the DoR at Sprint Planning ([Task Flow](#task-flow), steps 1 and 2).

- User story written as "As [role], I want [action], so that [benefit]", with clear and testable acceptance criteria
- Each acceptance criterion is objective enough to become at least one automated test (no "works well" or "is fast" without a number)
- Applicable Product Decisions (business rules) identified and linked
- Wireframe attached, when the story involves a user-facing interface
- Known technical dependencies identified (other stories or decisions involved)
- Estimated in Story Points by the team
- No known blockers preventing the work from starting

---

<span id="dod"></span>

# 🏆 DoD — Definition of Done

> Who checks: the developer ticks it in the PR before asking for review, the reviewer verifies it in the review and the PO closes it with the acceptance ([Task Flow](#task-flow), steps 5 to 9).

- Code implemented and merged into `develop` via an approved Pull Request (minimum 1 reviewer)
- Unit tests written following the [Unit Test Model](#tests): the PR test plan covers every acceptance criterion and the test checklist is ticked
- CI passing (lint, unit tests, integration tests, build), no open conflicts
- SonarQube Cloud Quality Gate green on the PR
- Acceptance criteria validated by the Product Owner
- Applicable Product Decisions (business rules) verified
- Documentation updated in Git, when applicable
- No known critical bugs open for the story

→ [Back to top](#denarius-data)

---

<span id="task-flow"></span>

# 🧭 Task Flow: who does what, and when

The path of every task, from the card to Done. The **DoR** is checked in step 2, the **test plan** is written in step 3 and the **DoD** is complete in step 9.

| # | Moment | Who | What | Where |
|---|---|---|---|---|
| 1 | Refinement, before the Sprint | **PO** | Writes the story and **objective acceptance criteria** (one per rule, no "works well" or "is fast" without a number) and adds the requirement label (RF, RNF or D) | Jira card |
| 2 | Sprint Planning | **Team** (developers and PO) | Checks the **DoR**: testable criteria, requirement linked, estimated, no blocker. A criterion that cannot become a test sends the card back to the PO | Planning |
| 3 | The developer takes the card, before coding | **Task developer** | Creates the branch and opens the PR as **Draft** with the **test plan**: each criterion → function or component → test | PR (Draft) |
| 4 | While coding | **Developer** | Writes each test together with the code it checks (bug fix: the failing test first) and runs `pytest tests/unit` or `npm run test:unit` | Branch |
| 5 | Before asking for review | **Developer** | Completes the test plan, ticks the **test checklist**, makes sure each new test was seen failing once and marks the PR as ready for review | PR |
| 6 | Every push (automatic) | **CI and SonarQube Cloud** | Lint, unit tests, integration tests and build; coverage and Quality Gate (80% on new code). The `fill-requirement` workflow fills the PR "Requisito" field from the card's labels | GitHub Actions, SonarQube Cloud |
| 7 | Review | **Reviewer** (another team member) | Compares the test plan with the card's criteria and checks that the checklist is true: **Request changes** if anything is missing, approval if it is complete | PR |
| 8 | Merge | **Developer** | **Squash and merge** with CI green, 1 approval and Quality Gate green | PR |
| 9 | Acceptance | **PO** | Validates the acceptance criteria on the delivered feature; with the **DoD** complete, the card moves to Done | Jira |
| 10 | After the merge | **Whoever finds a weak test** | Opens a `test` card linked to the original card and assigned to its author, with priority in the next Sprint; never fixes it hidden inside an unrelated feature | Jira |

| Role | Steps | In one line |
|---|---|---|
| PO | 1, 9 | Writes testable criteria and accepts the delivery |
| Team | 2 | Lets into the Sprint only cards that meet the DoR |
| Developer | 3, 4, 5, 8 | Plans the tests before coding, writes code and tests together, ticks the checklist |
| Reviewer | 7 | The gate: no approval without a complete test plan and checklist |
| CI and SonarQube Cloud | 6 | Check every push automatically |

→ [Back to top](#denarius-data)

---

<span id="tests"></span>

# 🧪 Tests

Every task that changes behavior follows the **Unit Test Model** below. Before any code is written, it answers four questions: **what the unit is, what must be tested, when, and who checks it**. A test that does not follow the model is not accepted in review.

| Guide | Backend | Frontend |
|-------|---------|----------|
| [Unit tests: step by step](docs/testes/testes-unitarios.md) | `pytest tests/unit` | `npm run test:unit` |
| [Integration tests](docs/testes/testes-integracao.md) | `pytest tests/integration` | `npm run test:integration` |

## 📌 The model in one table

| Question | Rule |
|---|---|
| **What is the unit?** | Backend: one Python **function** (or method) that holds a business rule. Frontend: one **Vue component**, or one function in `src/utils`. |
| **What is tested?** | Every rule that the card's acceptance criteria create or change: each path (`if`/`else`), each handled error, each role and each limit value. |
| **When is it written?** | The test plan before coding; the tests together with the code, in the same branch and PR. A bug fix starts with a failing test. |
| **When does it run?** | Locally before every push, and by CI on every PR and every push to `develop` and `main`. |
| **Who writes, who checks?** | The task's developer writes. The reviewer checks the test plan and the checklist, and does not approve without them. |
| **Where does it live?** | `tests/unit/` in each repository, one test file per tested file. |
| **When is it done?** | Test plan complete in the PR, checklist ticked, CI green and SonarQube Cloud Quality Gate green (at least 80% coverage on new code). |

## 🔁 From requirement to test

```mermaid
flowchart LR
    A[Requirement<br/>aligned by the PO with the client] --> B[Jira card<br/>RF/RNF/D label + acceptance criteria]
    B --> C[Test plan<br/>criterion → unit → test]
    C --> D[Code + unit tests<br/>same branch]
    D --> E[Pull Request<br/>template filled]
    E --> F[Review<br/>checklist]
    E --> G[CI<br/>lint, unit, integration, build]
    G --> H[SonarQube Cloud<br/>coverage and history]
    F --> I[Merge into develop]
    H --> I
```

## 1. 🧩 Definition of unit

The unit is **the smallest piece of code that implements a rule and can run alone**.

| | Backend (Django + pytest) | Frontend (Vue 3 + Vitest) |
|---|---|---|
| **Unit** | A function or method: services, utils, decorators, middleware, database router | A component mounted alone, or a function in `src/utils` |
| **How it is isolated** | Called directly; database, Ollama, HTTP and files are replaced with `unittest.mock.patch` | Mounted with `mount()` (Vue Test Utils) in happy-dom; `fetch` is replaced with `vi.stubGlobal` |
| **Example** | `titulo_de_secao` in `core_api/services/rag/secoes.py` → `tests/unit/test_secoes.py` | `MeusDados.vue` in `src/components/dashboard/` → `tests/unit/MeusDados.spec.js` |

- **A service is a layer, not a unit.** `core_api/services/` groups the business functions; each function inside it is a unit.
- **An acceptance criterion is not a unit.** The criterion says *what* must hold; the developer finds *which* function or component implements it and tests that unit.
- **Not a unit** (it gets an integration test): an endpoint with the database, a screen talking to the API, several services working together.

Every unit test is isolated:

- **No database**: pytest-django refuses database access in a test that does not ask for it
- **No network**: no Ollama, no backend, no internet; every external call is a mock
- **No real clock** when time matters: the date is passed in or patched
- **No order between tests**: each test prepares its own data
- **No Docker**: the whole unit suite runs on a clean machine in seconds

## 2. 🎯 What is tested

**Must be tested** in the task's own PR:

| # | What | Example in the code |
|---|---|---|
| 1 | Each acceptance criterion implemented by a unit, with at least one test | AKA-26 "Filtro aplicado na recuperação": `test_a_busca_recebe_o_usuario_que_perguntou` |
| 2 | Each path of the rule (`if`/`else`, early `return`) | Token valid, expired or signed with another key: `test_jwt_auth.py` |
| 3 | Each handled error and what the user gets | Ollama down becomes `ErroIA`: `test_ollama_fora_do_ar_vira_erro_ia` |
| 4 | Each difference between roles | `test_require_role_so_libera_papel_permitido` |
| 5 | Limit values: empty, minimum, maximum, maximum + 1 | `test_texto_corta_no_limite` |
| 6 | Every bug fix: a regression test that fails before the fix | The test is written first and committed with the fix |

**Not unit tested:**

- Framework and library code: Django ORM, URL routing, Vue reactivity, third-party packages
- CSS, layout and visual details
- Settings, constants, getters and migrations with no logic
- Behavior that only exists with the database or the real API: it gets an integration test in the same PR

**Unit or integration?**

| The criterion depends on... | Test |
|---|---|
| The logic of one function or component | Unit (`tests/unit`) |
| The database, a real HTTP request, or several modules wired together | Integration (`tests/integration`) |
| A screen and the API answer together | Frontend integration (`tests/integration`, with MSW) |

A criterion can need both: the rule in a unit test, the wiring in an integration test.

## 3. ⏱️ When it is tested

The test steps below are part of the full [Task Flow](#task-flow), which also shows the DoR and DoD checks.

| Moment | What happens | Who |
|---|---|---|
| Refinement and Planning ([DoR](#dor)) | The PO writes objective acceptance criteria and the team checks them at Planning; a card without them does not start | PO, team |
| Before coding | The **test plan** is written in the PR (opened as Draft): each criterion → unit → test | Developer |
| While coding | Each test is written together with the code it checks; for a bug, the failing test comes first | Developer |
| Before pushing | `pytest tests/unit` or `npm run test:unit` is green; each new test was seen failing once | Developer |
| Every PR and push to `develop`/`main` | CI runs lint, unit tests, integration tests and build; SonarQube Cloud measures coverage | CI |
| Review | The test plan matches the card and the checklist is true; otherwise **Request changes** | Reviewer |
| After the merge | The tests run on every later PR, so whoever breaks a rule finds out in their own PR | CI |

## 4. 📝 The model

### 4.1 Names and places

| | Backend | Frontend |
|---|---|---|
| **Test file** | `tests/unit/test_<file>.py` for `<package>/<file>.py` | `tests/unit/<Component>.spec.js` for `<Component>.vue`, `tests/unit/<file>.spec.js` for `src/utils/<file>.js` |
| **Grouping** | One file per tested module | One `describe('<Component>')` per component |
| **Test name** | `test_<situation>_<expected_result>` | `it('<expected result> when <situation>')` |
| **Structure** | Arrange, Act, Assert, separated by a blank line | Same |

- One behavior per test: when it fails, the name alone says what broke
- No `if` or loops inside a test: repeated cases use `pytest.mark.parametrize` or `it.each`
- Every test ends with an `assert`/`expect` on the result, not only "it ran without error"

### 4.2 Backend template

```python
# tests/unit/test_<file>.py
from unittest.mock import patch

import pytest

from core_api.services.<area> import <module>


@pytest.mark.parametrize("value, expected", [("<input>", "<output>"), ("<limit>", "<output>")])
def test_<rule>_<expected_result>(value, expected):
    assert <module>.<function>(value) == expected


def test_<situation>_<expected_result>():
    # Arrange: input data and a mock for every external dependency
    with patch.object(<module>, "<dependency>", return_value=<fake_answer>) as dependency:
        # Act: call the unit once
        result = <module>.<function>(<input>)

    # Assert: the result and what was sent to the dependency
    assert result == <expected>
    dependency.assert_called_once_with(<expected_arguments>)
```

### 4.3 Frontend template

```js
// tests/unit/<Component>.spec.js
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { flushPromises, mount } from '@vue/test-utils';
import Component from '@/components/<path>/<Component>.vue';

describe('<Component>', () => {
  let fetchMock;

  beforeEach(() => {
    fetchMock = vi.fn();
    vi.stubGlobal('fetch', fetchMock);
  });

  afterEach(() => {
    vi.unstubAllGlobals();
  });

  it('<expected result> when <situation>', async () => {
    // Arrange: fake API answer and component inputs
    fetchMock.mockResolvedValue({ ok: true, json: () => Promise.resolve({}) });
    const wrapper = mount(Component, { props: {} });

    // Act: one user action
    await wrapper.find('<selector>').trigger('click');
    await flushPromises();

    // Assert: what the user sees and what was sent to the API
    expect(wrapper.find('<selector>').text()).toBe('<expected text>');
    expect(fetchMock).toHaveBeenCalledTimes(1);
  });
});
```

### 4.4 Test plan (in the PR template)

The PR template of both repositories has this table, one line per acceptance criterion. It is written before coding and completed before asking for review.

| Acceptance criterion | Unit (file → function/component) | Test (file → name) | Type |
|---|---|---|---|
| "Filtro aplicado na recuperação, não na exibição" (AKA-26) | `core_api/services/rag/pergunta.py` → `responder_pergunta` | `tests/unit/test_pergunta_service.py` → `test_a_busca_recebe_o_usuario_que_perguntou` | Unit |
| "Mesma pergunta com dois perfis retorna fontes diferentes" (AKA-26) | search + database + permissions | `tests/integration/test_permissao_busca.py` → `test_mesma_pergunta_dois_perfis_fontes_diferentes` | Integration |

### 4.5 Test checklist (the author ticks, the reviewer verifies)

- [ ] Every acceptance criterion is in the test plan with at least one test
- [ ] Every path and handled error of the changed units has a test
- [ ] Unit tests touch no database, network or real clock: external dependencies are mocked
- [ ] Each test checks one behavior, follows Arrange/Act/Assert and its name states the expected result
- [ ] Each new test was seen failing once (by breaking the expected value or the code)
- [ ] `pytest tests/unit` / `npm run test:unit` pass locally
- [ ] Bug fix: a regression test that failed before the fix is included

### 4.6 Responsibility

- **Author:** owns the tests of the code they change and writes the test plan. The test is part of the task, not a later task.
- **Reviewer:** approves only when the test plan covers every criterion and the checklist is true. Approving means agreeing that the tests are adequate.
- **Refused in review** (Request changes): a criterion without a test, no test plan, a unit test that uses the database or the network, a test with no meaningful `assert`.
- **Weak test found after the merge:** whoever finds it opens a `test` card linked to the original card and assigned to the original author, with priority in the next Sprint. If it blocks their own task, they fix it in a separate `test:` PR reviewed by the original author, never mixed into an unrelated feature.

## 5. 🗺️ Unit test map

**Backend**: 8 files, 62 test functions (parametrized ones run more cases).

| Test file | Unit (file → functions) | What it checks |
|---|---|---|
| `test_pergunta_service.py` | `core_api/services/rag/pergunta.py` → `responder_pergunta`, `formatar_paginas`; `core_api/services/rag/responder.py` → `montar_prompt_sistema` | User sent to the search, similarity filter, sources with page and section, citations, AI errors |
| `test_secoes.py` | `core_api/services/rag/secoes.py` → `titulo_de_secao`, `secao_no_texto`, `secoes_dos_trechos` | Section titles and the section of each excerpt |
| `test_jwt_auth.py` | `core_api/utils/jwt_auth.py` → `generate_token`, `decode_token`, `require_auth`, `require_role` | Valid, forged and expired tokens; access by role |
| `test_classificador_tipo.py` | `core_api/services/classificador_tipo.py` → `texto_do_pdf`, `texto_para_classificar`, `RedeTipo` | PDF text cleaning and size limit; network layers and one output per class |
| `test_ollama_rede_interna.py` | `core_api/management/commands/testar_bge_m3_local.py` → `host_da_rede_interna`, `validar_ollama_local`, `conferir_ollama_local` | Only the local machine and the internal network; no credentials in the URL |
| `test_exportacao_formatos.py` | `core_api/services/auth/exportacao_dados.py` → `para_json`, `para_pdf` | UTF-8 JSON round trip; valid PDF with accents, page footer and Brasília time |
| `test_db_router.py` | `credenciais/db_router.py` → `CredenciaisRouter` | Reads and writes go to the right database; no relation across databases |
| `test_cors_middleware.py` | `core_api/utils/cors_middleware.py` → `CorsMiddleware` | CORS headers and preflight `OPTIONS` |

**Frontend**: 9 files, 44 tests.

| Test file | Unit | What it checks |
|---|---|---|
| `MeusDados.spec.js` | `src/components/dashboard/MeusDados.vue` | Name and e-mail filled, read-only role, validation, e-mail change warning, 409 on e-mail |
| `LogAuditoria.spec.js` | `src/components/dashboard/LogAuditoria.vue` | Read-only list, combined filters, invalid date range, CSV export, 403 and empty state |
| `LoginView.spec.js` | `src/components/LoginView.vue` | Required fields, normalized e-mail sent, server message on failure, server unreachable |
| `ConfirmarEmailView.spec.js` | `src/components/ConfirmarEmailView.vue` | Token confirmed and removed from the URL, expired or missing link, e-mail already in use |
| `UploadDocumento.spec.js` | `src/components/UploadDocumento.vue` | AI-suggested type and confidence; the user's choice is kept |
| `cadastroUsuario.spec.js` | `src/utils/cadastroUsuario.js` → `cadastrarUsuario` | Role code sent, initial password on success, server error shown as error |
| `menus.spec.js` | `src/utils/menus.js` → `ehAdministrador`, `menusDoUsuario` | Audit and Terms menus only for the administrator |
| `sigilo.spec.js` | `src/utils/sigilo.js` → `NIVEIS_SIGILO`, `rotuloSigilo` | Confidentiality levels sent without accents and shown with accents |
| `fonteResposta.spec.js` | `src/utils/fonteResposta.js` → `categoriaDaFonte` | EverySpec label only for public-base sources |

Every frontend test file is named after the tested file since [API-6SEM-FRONTEND#53](https://github.com/DenariusData/API-6SEM-FRONTEND/pull/53), which renamed `UploadSugestaoTipo.spec.js` and split `ajustesAka107.spec.js`.

## 6. ▶️ How to run

| | Backend (`API-6SEM-BACKEND`) | Frontend (`API-6SEM-FRONTEND`) |
|---|---|---|
| All unit tests | `pytest tests/unit` | `npm run test:unit` |
| One file | `pytest tests/unit/test_jwt_auth.py` | `npx vitest run tests/unit/LoginView.spec.js` |
| By name | `pytest tests/unit -k expirado` | `npx vitest run tests/unit -t "senha"` |
| Coverage | `pytest tests/unit --cov --cov-report=term-missing` | `npm run test:coverage` |

## 7. ⚙️ CI and quality gate

| | Backend | Frontend |
|---|---|---|
| Pipeline (`.github/workflows/ci.yml`) | `lint` → `test` (unit) → `integration-tests` | `lint` → `unit-tests` → `integration-tests`, and `build` |
| Coverage and history | `sonarqube` job runs unit + integration tests and sends coverage to [SonarQube Cloud](https://sonarcloud.io/project/overview?id=DenariusData_API-6SEM-BACKEND) | Same, [SonarQube Cloud](https://sonarcloud.io/project/overview?id=DenariusData_API-6SEM-FRONTEND) |
| Quality Gate on each PR | At least 80% coverage on new code and no new issue rated below A | Same |

A failed test turns the PR red. The coverage sent to SonarQube Cloud adds unit and integration tests, so a line tested only by integration also counts.

→ [Back to top](#denarius-data)

---

<span id="sprint-schedule"></span>

# 📅 Sprint Schedule

```mermaid
gantt
    title AkaVision — 2026 schedule
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    section Sprints
    Sprint 1 :done, s1, 2026-09-07, 2026-09-27
    Sprint 2 :done, s2, 2026-10-05, 2026-10-25
    Sprint 3 :active, s3, 2026-11-02, 2026-11-22
    section Reviews
    Review 1 :milestone, 2026-09-28, 0d
    Review 2 :milestone, 2026-10-26, 0d
    Review 3 :r3, 2026-11-23, 2026-11-27
    section Fair
    Feira de Soluções :milestone, 2026-12-03, 0d
```

| Sprint | Period | Goal | Delivered | Video | History |
|--------|--------|------|-----------|-------|---------|
| Sprint 1 | 09/07 – 09/27 | Login, upload and the first RAG answer with citation | 20 tasks | — | [Sprint 1 Docs](docs/sprints/sprint-1.md) |
| Sprint 2 | 10/05 – 10/25 | Close the document cycle: upload with metadata, validation and secure viewing | 22 tasks | [Sprint 2 Video](https://github.com/user-attachments/assets/1b864bef-fccb-474c-94ad-c9e88c0669a1) | [Sprint 2 Docs](docs/sprints/sprint-2.md) |
| Sprint 3 | 11/02 – 11/22 | Privacy and LGPD, with one end-to-end feature | 17 tasks | _link_ | [Sprint 3 Docs](docs/sprints/sprint-3.md) |

→ [Back to top](#denarius-data)

---

<span id="technologies"></span>

# 💻 Technologies

<p align="center">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" />
<img src="https://img.shields.io/badge/Vue.js-35495E?style=for-the-badge&logo=vuedotjs&logoColor=4FC08D" />
<img src="https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white" />
</p>

<p align="center">
<img src="https://img.shields.io/badge/Django_5.2-092E20?style=for-the-badge&logo=django&logoColor=white" />
<img src="https://img.shields.io/badge/pgvector-316192?style=for-the-badge&logo=postgresql&logoColor=white" />
<img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" />
<img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" />
<img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
<img src="https://img.shields.io/badge/SonarQube_Cloud-126ED3?style=for-the-badge&logo=sonarcloud&logoColor=white" />
<img src="https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white" />
</p>

| Layer | Technology | Use in the project |
|---|---|---|
| Backend | Python 3.12, Django 5.2 (REST), JWT | API, business rules, validation flow, logs |
| Frontend | Vue 3, Vite, Vitest | Portal screens and unit tests |
| Databases (SGBD) | PostgreSQL 16 ×2 | `default`: documents, chunks, logs · `credenciais_db`: personal data only (LGPD separation) |
| Vector search | pgvector | Semantic search over document chunks |
| Machine Learning | Ollama — `bge-m3` (embeddings) and `llama3.2` (generation) | RAG: answers based only on authorized documents, with source and page. Runs locally, no data leaves the network |
| LGPD | Pseudonymization, append-only logs, data export | See [LGPD](docs/lgpd.md) |
| Quality | pytest, Ruff, ESLint, Prettier, pre-commit, SonarQube Cloud | Tests, lint and code analysis |
| DevOps | Docker Compose, GitHub Actions | Local databases and CI on every PR |
| Management | Jira (Scrum), GitHub | Backlog, Sprints, PR review |

> **MongoDB:** modeled for the challenge (see the data model, section 3), but not implemented: every structure the project needed fit in PostgreSQL.

→ [Back to top](#denarius-data)

---

<span id="getting-started"></span>

# 🚀 Getting Started

### Prerequisites

- [Git](https://git-scm.com/)

### 1. Clone the repository with submodules

```bash
git clone --recurse-submodules https://github.com/DenariusData/API-6SEM.git
cd API-6SEM
```

> **Already cloned without `--recurse-submodules`?** Run the command below to initialize the submodules:
>
> ```bash
> git submodule update --init --recursive
> ```

### 2. Configure the submodules to track their remote branches

By default, submodules are checked out in a detached HEAD state. To work on them as actual repositories (create branches, commit, push, etc.), run the following inside each submodule:

```bash
cd API-6SEM-BACKEND
git checkout develop
cd ..

cd API-6SEM-FRONTEND
git checkout develop
cd ..
```

### 3. Set up and run each service

Follow the **[Installation Manual](docs/manual-instalacao.md)**: databases with Docker, backend, Ollama models, frontend and the demo users. In short:

```bash
# Backend (inside API-6SEM-BACKEND, with the venv active and .env filled)
docker compose up -d
python manage.py migrate
python manage.py migrate --database credenciais_db
python manage.py seed_taxonomia
python manage.py seed_usuarios_demo
python manage.py runserver

# Frontend (inside API-6SEM-FRONTEND)
npm install
npm run dev
```

Then open http://localhost:5173 and log in with a demo user (e.g. `admin@akaer.com.br` / `admin123`). How to use each screen: **[User Manual](docs/manual-usuario.md)**.

### 4. Run the tests

See [Tests](#tests) and the [unit](docs/testes/testes-unitarios.md) and [integration](docs/testes/testes-integracao.md) guides.

### Project structure

```
API-6SEM/                       # this repo: documentation + submodules
├── docs/                       # manuals, API, LGPD, sprints, DoR/DoD, tests
├── API-6SEM-BACKEND/           # Django
│   ├── api/                    # project settings and URLs
│   ├── core_api/               # documents, validation, RAG, logs (models, views, services, migrations)
│   ├── credenciais/            # users and personal data (credenciais_db)
│   ├── docs/modelagem-banco/   # data model
│   ├── tests/unit, tests/integration
│   └── docker-compose.yml      # the two PostgreSQL databases
└── API-6SEM-FRONTEND/          # Vue 3 + Vite
    ├── src/components/         # screens (login, dashboard, upload, viewer...)
    ├── src/services/           # API calls
    └── tests/unit, tests/integration
```

### Pulling submodule updates

To pull the latest changes from all submodules:

```bash
git submodule update --remote --merge
```

→ [Back to top](#denarius-data)

---

<span id="api-documentation"></span>

# 📓 API Documentation

Full reference in **[docs/api.md](docs/api.md)**: authentication (JWT), error format, pagination, profiles, and every route (auth, documents, validation, viewer, questions to the AI, personal data, audit log) with request, response and errors.

→ [Back to top](#denarius-data)

---

<span id="database-modeling"></span>

# 🖥️ Database Modeling

Full model in the backend repository: **[modelagem-dados.md](https://github.com/DenariusData/API-6SEM-BACKEND/blob/develop/docs/modelagem-banco/modelagem-dados.md)**.

- **`default` database:** documents, versions, taxonomy (areas and categories), secrecy levels, validation history, chunks with embeddings (pgvector), question log with sources, and the append-only audit and access logs.
- **`credenciais_db` database:** users and personal data only, with restricted access. The documents database keeps only the user's id (pseudonymization, see [LGPD](docs/lgpd.md)).

→ [Back to top](#denarius-data)

---

<span id="team"></span>

# 👥 Team

<div align="center">

| Photo | Role | Name | LinkedIn & GitHub |
|------|------|------|-------------------|
| <img src="https://github.com/TiagoBernardoSantos.png" width="60" /> | Scrum Master | Tiago Bernardo Santos | [LinkedIn](https://www.linkedin.com/in/tiagobernardosantos/) · [GitHub](https://github.com/TiagoBernardoSantos) |
| <img src="https://github.com/BeatrizSantos00.png" width="60" /> | Product Owner | Beatriz Sthefanny |[LinkedIn](https://www.linkedin.com/in/beatriz-santos-0b6773220/) · [GitHub](https://github.com/BeatrizSantos00) |
| <img src="https://github.com/User-Business.png" width="60" /> | Developer | Caio Osorio | [LinkedIn](https://www.linkedin.com/in/caio-o-a67224200/) · [GitHub](https://github.com/User-Business) |
| <img src="https://github.com/allineramos.png" width="60" /> | Developer | Aline Ramos | [LinkedIn](https://www.linkedin.com/in/aline-ramos-3186b130/) · [GitHub](https://github.com/allineramos) |
| <img src="https://github.com/yzvictorr.png" width="60" /> | Developer | Victor Ryan | [LinkedIn](https://www.linkedin.com/in/victor-ryan-51738b261) · [GitHub](https://github.com/yzvictorr) |
| <img src="https://github.com/tiago17santos.png" width="60" /> | Developer | Tiago Alberto | [LinkedIn](https://www.linkedin.com/in/tiago-alberto-303909167/) · [GitHub](https://github.com/tiago17santos) |

</div>

→ [Back to top](#denarius-data)

---

<span id="project-guidelines"></span>

# 📜 Project Guidelines

<details>
<summary>Click to expand — Project Rules, Branch, Commit and Pull Request Standard</summary>

## 👥 Team Participation Rules

> _To confirm with the team — carried over from the previous semester's template as a starting point._

- A maximum of **1 absence per month** is allowed for weekly meetings
- All members must respect deadlines and adhere to the **commit standard**
- Difficulties must be communicated proactively to avoid last-minute issues before final presentations
- Every team member is expected to **present at least one sprint**

---

## 🌿 Branch Standard

- `main`: delivered releases only (merged from `develop` at the end of each sprint)
- `develop`: integration branch; every task branch starts from it and goes back to it

Task branches always carry the Jira task code, so Jira links the branch, commits and PR to the card:

    <type>/AKA-<number>-short-description

Accepted types: `feat` (or `feature`), `fix`, `docs`, `style`, `refactor`, `perf`, `test`, `chore`, `ci`, `build`, `revert`.

    feature/AKA-55-ai-response-language-support
    test/AKA-99-unit-tests
    feature/AKA-46-Create-validation-states-and-document-history

Branches created from the Jira card ("Create branch") already follow this format.

> **Why this strategy?** See [Branch Strategy](docs/estrategia-branch.md): reasons for `main` + `develop` + one branch per task, the commit pattern, squash merge and the automated checks.

---

## 📌 Commit Standard

All commits follow the **"Commit Pattern – by Renato Adorno"** ([Conventional Commits](https://www.conventionalcommits.org)) with the Jira task code right after the type:

    <type>: AKA-<number> <description in English>

The description must:
- Be written in **English**
- Use a **direct, imperative tone**
- Be **clear and concise**
- Have no scope in parentheses (`feat(auth):` is rejected)

### 🧩 Commit Types

- **feat** – Introduces a new feature
- **fix** – Fixes a bug
- **docs** – Documentation-only changes
- **style** – Code formatting changes with no logic impact
- **refactor** – Code improvements that do not alter behavior
- **perf** – Performance improvements
- **test** – Adding or updating tests
- **build** – Changes to the build system or dependencies
- **ci** – Changes to CI workflows
- **chore** – Routine maintenance tasks
- **revert** – Reverts a previous commit

### ✅ Examples

    feat: AKA-95 add script to test bge-m3 locally
    fix: AKA-28 correct JWT expiration check
    test: AKA-99 add backend unit tests with pytest
    docs: AKA-13 add document portal terms of use

### ⚠️ Rules

- The `AKA-<number>` code is mandatory: without it Jira does not link the commit to the task
- Avoid vague messages such as `update` or `fix stuff`; prefer descriptive, actionable ones:

      fix: AKA-28 return unified error message on invalid login

---

## 🔀 Pull Request Standard

1. Push the task branch and open the PR **against `develop`**
2. PR title uses the same format as the commit, with the description starting with an **uppercase letter** and no punctuation at the end:

       feat: AKA-55 Add language support for AI response
       test: AKA-100 Add backend integration tests with PostgreSQL in CI

   The **PR Title Check** workflow rejects titles outside this format.
3. Fill in the PR template (`.github/PULL_REQUEST_TEMPLATE.md` in the backend and frontend repositories): description, Jira task, type of change, how to test and checklist
4. Requirements to merge: CI green (lint, build, tests), at least **1 approval** and no conflicts
5. Merge always with **Squash and merge**: the PR title becomes the single commit on `develop`
6. Delete the branch after the merge

At the end of each sprint, `develop` is merged into `main` through a release PR (`Release: vX.Y.Z — Sprint N delivery`).

---

## 🪝 Local Validation Hooks

The backend and frontend repositories validate the branch name and the commit message before each commit, using [pre-commit](https://pre-commit.com) (`scripts/validate_branch_name.py` and `scripts/validate_commit_msg.py`). Install the hooks once per clone:

    pip install pre-commit
    pre-commit install --hook-type pre-commit --hook-type commit-msg

From then on, a commit on a branch or with a message outside the standard is blocked with an explanation of the expected format. The same hooks also run Ruff (backend) or ESLint + Prettier (frontend).

</details>


→ [Back to top](#denarius-data)
