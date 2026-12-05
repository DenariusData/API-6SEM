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
    <a href="#integration-tests">Integration Tests</a>  |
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
- Each acceptance criterion is objective (no "works well" or "is fast" without a number)
- Applicable Product Decisions (business rules) identified and linked
- Wireframe attached, when the story involves a user-facing interface
- Known technical dependencies identified (other stories or decisions involved)
- Estimated in Story Points by the team
- No known blockers preventing the work from starting

---

<span id="dod"></span>

# 🏆 DoD — Definition of Done

> Who checks: the developer ticks it in the PR before asking for review, the reviewer verifies it in the review and the PO closes it with the acceptance ([Task Flow](#task-flow), steps 5 to 10).

- Code implemented and merged into `develop` via an approved Pull Request (minimum 1 reviewer)
- Unit tests written following the [unit test rules](#tests): every line and condition with logic that SonarQube Cloud reports as uncovered on the PR's new code has a test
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

The path of every task, from the card to Done. The **DoR** is checked in step 2, **SonarQube Cloud shows what still needs a test** in step 6 (the test steps alone are in the [unit test flow](#tests)) and the **DoD** is complete in step 10.

| # | Moment | Who | What | Where |
|---|---|---|---|---|
| 1 | Refinement, before the Sprint | **PO** | Writes the story and **objective acceptance criteria** (one per rule, no "works well" or "is fast" without a number) and adds the requirement label (RF, RNF or D) | Jira card |
| 2 | Sprint Planning | **Team** (developers and PO) | Checks the **DoR**: objective criteria, requirement linked, estimated, no blocker. Also picks the legacy files to cover in the Sprint from the SonarQube Cloud list (step 12) | Planning |
| 3 | The developer takes the card | **Task developer** | Creates the branch from `develop` | Branch |
| 4 | While coding | **Developer** | Writes each test together with the unit it checks (bug fix: the failing test first) and sees which changed lines have no test yet in the *Missing* column of `pytest tests/unit` or with `npm run test:coverage` | Branch |
| 5 | Opening the PR | **Developer** | Opens the PR to `develop` and fills the PR template | PR |
| 6 | Every push (automatic) | **CI and SonarQube Cloud** | Lint, unit tests, integration tests and build. SonarQube Cloud analyses the PR and lists the **uncovered lines and conditions on new code**; the Quality Gate needs at least 80% coverage on new code. The `fill-requirement` workflow fills the PR "Requisito" field from the card's labels | GitHub Actions, SonarQube Cloud |
| 7 | After each analysis | **Developer** | Opens the PR analysis in SonarQube Cloud, writes a test for each uncovered line or condition that has logic and pushes again, until the Quality Gate is green. A line left uncovered on purpose (no logic) is explained in a PR comment | SonarQube Cloud, branch |
| 8 | Review | **Reviewer** (another team member) | Reads the tests and the SonarQube Cloud analysis of the PR, and checks that each rule of the card has at least one test (unit or integration): **Request changes** if the Quality Gate is red, if a line with logic is uncovered with no explanation, if a rule of the card has no test or if a test breaks the [test rules](#test-rules); approval otherwise | PR |
| 9 | Merge | **Developer** | **Squash and merge** with CI green, 1 approval and Quality Gate green | PR |
| 10 | Acceptance | **PO** | Validates the acceptance criteria on the delivered feature; with the **DoD** complete, the card moves to Done | Jira |
| 11 | After the merge | **Whoever finds a weak test** | Opens a `test` card linked to the original card and assigned to its author, with priority in the next Sprint; never fixes it hidden inside an unrelated feature | Jira |
| 12 | Every Sprint | **Team** | Opens `test` cards for the files with the most uncovered lines and the highest complexity in SonarQube Cloud ([backend](https://sonarcloud.io/component_measures?id=DenariusData_API-6SEM-BACKEND&metric=uncovered_lines&view=list), [frontend](https://sonarcloud.io/component_measures?id=DenariusData_API-6SEM-FRONTEND&metric=uncovered_lines&view=list)), so the coverage of old code also grows | SonarQube Cloud, Jira |

| Role | Steps | In one line |
|---|---|---|
| PO | 1, 10 | Writes objective criteria and accepts the delivery |
| Team | 2, 12 | Lets into the Sprint only cards that meet the DoR and plans the coverage of old code |
| Developer | 3, 4, 5, 7, 9 | Writes code and tests together and closes the gaps SonarQube Cloud shows |
| Reviewer | 8 | The gate: no approval with the Quality Gate red, a weak test or a rule of the card with no test |
| CI and SonarQube Cloud | 6 | Check every push and say what is still untested |

→ [Back to top](#denarius-data)

---

<span id="tests"></span>

# 🧪 Tests

Every task that changes behavior follows the unit test rules below. They answer **who writes the tests, when, which units are tested, how a failure reaches the developer, where the results are kept and who guarantees the good practices**.

| Guide | Backend | Frontend |
|-------|---------|----------|
| [Unit tests: step by step](docs/testes/testes-unitarios.md) | `pytest tests/unit` | `npm run test:unit` |
| [Integration tests](docs/testes/testes-integracao.md) | `pytest tests/integration` | `npm run test:integration` |

## 👥 Responsibilities and good practices

- **Who writes the unit tests:** the developer of the task. Whoever writes or changes a unit with logic writes its tests, because they know the rule.
- **When the tests are written:** in the same branch and Pull Request as the code, before asking for review. A bug fix starts with a test that fails before the fix.
- **Which units are tested (backend):** the functions that hold logic, in `core_api/services/`, `core_api/utils/` and `credenciais/db_router.py`. Details in [Which units are tested](#which-units).
- **Which units are tested (frontend):** the components that call the API or receive user input, and the functions in `src/utils/`, `src/composables/` and `src/services/`. Details in [Which units are tested](#which-units).
- **How the developer knows what is still untested:** SonarQube Cloud analyses every Pull Request and lists the lines and conditions of the new code that no test runs. That list is what is left to test. See [Reading SonarQube Cloud](#sonar-what-to-test).
- **How the developer is told that a test failed in the PR:** the CI check turns red on the Pull Request and GitHub notifies whoever opened it. GitHub does not allow the merge while the unit tests are red.
- **Where the test results are kept:** in SonarQube Cloud, which keeps the history of results and coverage of every analysis ([backend](https://sonarcloud.io/project/overview?id=DenariusData_API-6SEM-BACKEND), [frontend](https://sonarcloud.io/project/overview?id=DenariusData_API-6SEM-FRONTEND)).
- **Who fixes a broken test:** whoever changed the code that broke it updates the test in the same Pull Request. Whoever finds a broken or weak test on `develop` opens a `test` card for it.
- **Who guarantees the good practices:** the reviewer on every Pull Request, with the [rules of a good test](#test-rules), and the team at every Sprint Planning, when it picks from SonarQube Cloud the old files that will get tests.

## 🔁 Unit test flow

```mermaid
flowchart LR
    A[Code + unit tests<br/>same branch] --> B[Pull Request<br/>template filled]
    B --> C[CI<br/>lint, unit, integration, build]
    C --> D[SonarQube Cloud<br/>uncovered lines and conditions<br/>on new code]
    D -->|gap with logic| A
    D -->|Quality Gate green| E[Review<br/>tests read by another person]
    E -->|weak test| A
    E --> F[Merge into develop]
```

| # | Step | Who | Done when |
|---|---|---|---|
| 1 | Write the code and the tests of the units with logic that it creates or changes | Developer | `pytest tests/unit` or `npm run test:unit` is green locally |
| 2 | Open the Pull Request and fill the PR template | Developer | PR open to `develop` |
| 3 | CI runs lint, unit tests, integration tests and build, and sends results and coverage to SonarQube Cloud | Automatic | All checks finished |
| 4 | Open the SonarQube Cloud analysis of the PR (or the list of untested functions in the CI summary) and write a test for each uncovered line or condition that has logic | Developer | Quality Gate green: at least 80% coverage on new code |
| 5 | Read the tests: they follow the [rules of a good test](#test-rules) and each rule of the card has at least one test, unit or integration | Reviewer | Approval, or **Request changes** |
| 6 | Squash and merge | Developer | CI green, Quality Gate green and 1 approval: GitHub only allows the merge into `develop` with the unit tests and the SonarQube Cloud check green |
| 7 | At Sprint Planning, turn the old files with the most uncovered lines and the highest complexity in SonarQube Cloud into `test` cards | Team | Cards in the Sprint |

The same steps are in the full [Task Flow](#task-flow), with the DoR and DoD checks.

<span id="which-units"></span>

## 1. 🧩 Which units are tested

The unit is **the smallest piece of code that implements a rule and can run alone**: one Python function or method in the backend, one Vue component or one function in the frontend. The developer finds the units that need a test with three signs. A unit gets a unit test only when it passes **both** sign 1 and sign 2; sign 3 catches what was missed. It is not every function and every component.

**Sign 1: where the file is**

| | Unit tested | Not unit tested |
|---|---|---|
| **Backend** | Functions in `core_api/services/`, `core_api/utils/` and `credenciais/db_router.py` | Views and routes with the database (integration test), models, migrations, settings |
| **Frontend** | Components that call the API or receive user input; functions in `src/utils/`, `src/composables/` and `src/services/` | Components that only receive props and show them, with no condition; layout-only components; CSS |

**Sign 2: what the code does**

The function or component needs a test when it does at least one of these:

- **decides** something (`if`/`else`, early `return`)
- **calculates or transforms** a value
- **validates** an input
- **checks a permission** or a role
- **handles an error** and gives the user a different answer

Code that only passes data along does not: a constant, a plain getter, a direct ORM call with no condition, a component that only shows its props.

**Sign 3: what SonarQube Cloud shows**

After the push, the analysis of the PR lists the lines and conditions of the new code that no test runs: it catches what the first two signs missed. See [Reading SonarQube Cloud](#sonar-what-to-test).

**What each unit test covers**

| # | What | Example in the code |
|---|---|---|
| 1 | Each path of the rule (`if`/`else`, early `return`) | Token valid, expired or signed with another key: `test_jwt_auth.py` |
| 2 | Each handled error and what the user gets | Ollama down becomes `ErroIA`: `test_ollama_fora_do_ar_vira_erro_ia` |
| 3 | Each difference between roles | `test_require_role_so_libera_papel_permitido` |
| 4 | Limit values: empty, minimum, maximum, maximum + 1 | `test_texto_corta_no_limite` |
| 5 | Every bug fix: a regression test that fails before the fix | The test is written first and committed with the fix |

**How the unit is isolated**

| | Backend (Django + pytest) | Frontend (Vue 3 + Vitest) |
|---|---|---|
| **How** | Called directly; database, Ollama, HTTP and files are replaced with `unittest.mock.patch` | Mounted with `mount()` (Vue Test Utils) in happy-dom; `fetch` is replaced with `vi.stubGlobal` |
| **Example** | `titulo_de_secao` in `core_api/services/rag/secoes.py` → `tests/unit/test_secoes.py` | `MeusDados.vue` in `src/components/dashboard/` → `tests/unit/MeusDados.spec.js` |

- **No database**: pytest-django refuses database access in a test that does not ask for it
- **No network**: no Ollama, no backend, no internet; every external call is a mock
- **No real clock** when time matters: the date is passed in or patched
- **No order between tests**: each test prepares its own data
- **No Docker**: the whole unit suite runs on a clean machine in seconds

**Unit or integration?**

| The behavior depends on... | Test |
|---|---|
| The logic of one function or component | Unit (`tests/unit`) |
| The database, a real HTTP request, or several modules wired together | Integration (`tests/integration`) |
| A screen and the API answer together | Frontend integration (`tests/integration`, with MSW) |

A behavior can need both: the rule in a unit test, the wiring in an integration test.

## 2. 📝 How to write a test

### 2.1 Names and places

| | Backend | Frontend |
|---|---|---|
| **Test file** | `tests/unit/test_<file>.py` for `<package>/<file>.py` | `tests/unit/<Component>.spec.js` for `<Component>.vue`, `tests/unit/<file>.spec.js` for `src/utils/<file>.js` |
| **Grouping** | One file per tested module | One `describe('<Component>')` per component |
| **Test name** | `test_<situation>_<expected_result>` | `it('<expected result> when <situation>')` |
| **Structure** | Arrange, Act, Assert, separated by a blank line | Same |

- One behavior per test: when it fails, the name alone says what broke
- No `if` or loops inside a test: repeated cases use `pytest.mark.parametrize` or `it.each`
- Every test ends with an `assert`/`expect` on the result, not only "it ran without error"

### 2.2 Backend template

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

### 2.3 Frontend template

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

<span id="test-rules"></span>

### 2.4 Rules of a good test (the author follows, the reviewer verifies)

SonarQube Cloud only knows that a line ran. Whether the test is good is checked by a person, with these rules:

- The inputs would make the test fail if the rule were wrong: a sum tested only with `0 + 0` passes even if the code subtracts, so it is not enough. Use values that tell the right result from a wrong one, plus the limit values
- Every path and handled error of the changed units has a test
- Each rule of the card has at least one test, unit or integration. The reviewer checks it while reading the PR; no table is filled
- Unit tests touch no database, network or real clock: external dependencies are mocked
- Each test checks one behavior, follows Arrange/Act/Assert and its name states the expected result
- Each new test was seen failing once (by breaking the expected value or the code)

**Refused in review** (Request changes): Quality Gate red, a new line with logic uncovered and not explained, a rule of the card with no test, a unit test that uses the database or the network, a test with a weak input or with no meaningful `assert`.

<span id="sonar-what-to-test"></span>

## 3. 🔎 Reading SonarQube Cloud

| | Where | What to do |
|---|---|---|
| **New code (every PR)** | The SonarQube Cloud check on the PR → *Coverage on New Code* → uncovered lines and conditions, file by file | A test for each uncovered line or condition with logic, in the same PR, until the Quality Gate is green |
| **Old code (every Sprint)** | Measures → Coverage → *Uncovered Lines*, as a list: [backend](https://sonarcloud.io/component_measures?id=DenariusData_API-6SEM-BACKEND&metric=uncovered_lines&view=list), [frontend](https://sonarcloud.io/component_measures?id=DenariusData_API-6SEM-FRONTEND&metric=uncovered_lines&view=list) | The files with the most uncovered lines and the highest complexity become `test` cards at Planning |

- **Uncovered line** (red in the file view): no test runs it. If it holds a rule, it needs a test
- **Uncovered condition** (yellow): the line runs, but one side of the `if`/`else` never does. The missing test is the other side
- **Complexity**: with the same number of uncovered lines, the file with the higher complexity comes first, because it has more paths to break
- **No logic** (constant, re-export, plain getter): no test is written only to turn the line green; the author says so in a PR comment
- **Code that the test suites cannot run** (deploy, stress and git hook scripts, Django project settings) is excluded from coverage in each repository's `sonar-project.properties`, so the list shows only application code

The same information is available without opening SonarQube Cloud:

- **Before the push:** every `pytest` run in the backend prints the uncovered lines of each file (column *Missing*; `pytest --no-cov` turns it off), and `npm run test:coverage` writes `coverage/index.html` on the frontend
- **On the PR:** the summary of the `sonarqube` CI job lists, for the files changed in the PR, the functions that still have lines without a test (`scripts/list_untested_functions.py` in the backend, `scripts/list-untested-code.js` in the frontend). It is a report and does not fail the PR

## 4. 🗺️ Unit test map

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

## 5. ▶️ How to run

| | Backend (`API-6SEM-BACKEND`) | Frontend (`API-6SEM-FRONTEND`) |
|---|---|---|
| All unit tests | `pytest tests/unit` | `npm run test:unit` |
| One file | `pytest tests/unit/test_jwt_auth.py` | `npx vitest run tests/unit/LoginView.spec.js` |
| By name | `pytest tests/unit -k expirado` | `npx vitest run tests/unit -t "senha"` |
| Coverage | Printed by every `pytest` run (column *Missing*) | `npm run test:coverage` |

## 6. ⚙️ CI and quality gate

| | Backend | Frontend |
|---|---|---|
| Pipeline (`.github/workflows/ci.yml`) | `lint` → `test` (unit) → `integration-tests` | `lint` → `unit-tests` → `integration-tests`, and `build` |
| Coverage and history | `sonarqube` job runs unit + integration tests and sends coverage to [SonarQube Cloud](https://sonarcloud.io/project/overview?id=DenariusData_API-6SEM-BACKEND) | Same, [SonarQube Cloud](https://sonarcloud.io/project/overview?id=DenariusData_API-6SEM-FRONTEND) |
| Quality Gate on each PR | At least 80% coverage on new code and no new issue rated below A | Same |

A failed test turns the PR red. The coverage sent to SonarQube Cloud adds unit and integration tests, so a line tested only by integration also counts.

→ [Back to top](#denarius-data)

---

<span id="integration-tests"></span>

# 🔗 Integration Test Model

Every acceptance criterion that **crosses layers** (it depends on the database, a real HTTP request, permissions, or a screen talking to the API) follows the **Integration Test Model** below. The unit test proves that each piece works alone; the integration test proves that the pieces work **together**, the way the user uses the system. Because it needs the pieces assembled, it has its own path: it depends on the data model and the route contract, runs in an environment with a real database, runs **after** the unit tests in CI and protects the deploy, which applies the migrations on the VM.

| Guide | Backend | Frontend |
|-------|---------|----------|
| [Integration tests: step by step](docs/testes/testes-integracao.md) | `pytest tests/integration` | `npm run test:integration` |
| [Unit tests](docs/testes/testes-unitarios.md) | `pytest tests/unit` | `npm run test:unit` |

## 🧭 Integration Test Flow: who does what, and when

The path of a criterion that needs an integration test, from the card to the VM. It runs alongside the [Task Flow](#task-flow); the steps marked **🔗** exist only for integration tests.

| # | Moment | Who | What | Where |
|---|---|---|---|---|
| 1 | Refinement, before the Sprint | **PO** and **team** | 🔗 Mark the criteria that cross layers (database, route, permission, screen + API): they will need an integration test | Jira card |
| 2 | Sprint Planning | **Team** | Checks the **DoR**. 🔗 For those criteria, the **data model** is available and the **route contract** (endpoint, status codes and response body) is defined | Planning |
| 3 | The developer takes the card, before coding | **Task developer** | 🔗 Finds each behavior that crosses layers (route, database, permission, screen with the API): each one gets an integration test | Branch |
| 4 | Before writing the test | **Developer** | 🔗 Prepares the environment: Docker with both PostgreSQL databases and `.env`; on the frontend, the MSW handler with the response from the route contract | Developer machine |
| 5 | While coding | **Developer** | Writes each integration test together with the code: data created in the test database, a real request, checks on status, database and side effects. Only Ollama is mocked | Branch |
| 6 | Before pushing | **Developer** | 🔗 Runs `pytest tests/integration` or `npm run test:integration` whenever the change touches the database, a route or a screen | Developer machine |
| 7 | Every push (automatic) | **CI** | 🔗 The `integration-tests` job runs **after** the unit tests pass, starting PostgreSQL as a service and applying the migrations | GitHub Actions |
| 8 | Review | **Reviewer** | 🔗 Checks that every criterion that crosses layers has an integration test and that the frontend MSW handlers match the real backend response | PR |
| 9 | Merge and deploy | **Developer** and **pipeline** | Squash and merge with CI green. 🔗 The deploy to the VM applies the migrations, already validated by the integration tests | `develop` → VM |
| 10 | Acceptance | **PO** | Validates the criteria on the delivered feature; with the **DoD** complete, the card moves to Done | Jira |

| Role | Steps | In one line |
|---|---|---|
| PO and team | 1, 2 | Mark the criteria that cross layers and make sure the data model and the route contract exist |
| Developer | 3, 4, 5, 6, 9 | Plans the integration lines, prepares the environment and tests the whole flow |
| CI | 7 | Runs the integration tests only after the unit tests, with a real database |
| Reviewer | 8 | The gate: no approval if a criterion that crosses layers has no integration test |
| PO | 10 | Accepts the delivery |

## 📌 The model in one table

| Question | Rule |
|---|---|
| **What is integrated?** | Backend: HTTP request → URL → view → service → ORM → PostgreSQL (migrations, triggers, `pgvector`), with both databases. Frontend: screen → `src/services/api.js` → `fetch` → updated screen. |
| **What is real, what is mocked?** | Backend: everything is real except Ollama. Frontend: the screen is real; the API is answered by MSW. |
| **What is tested?** | Every acceptance criterion that depends on the database, a real request, permissions or a screen with the API: the happy path, each error the user sees, each role rule and each side effect. |
| **What must exist first?** | The data model and the route contract (endpoint, status codes, response body). |
| **When is it written?** | Together with the code, in the same branch and PR. |
| **When does it run?** | Locally before pushing whenever the database, a route or a screen changes, and by CI on every PR and every push to `develop` and `main`, **after** the unit tests. |
| **Where does it run?** | Backend: Docker with both PostgreSQL databases; Django creates `test_rag` and `test_credenciais` and drops them at the end. Frontend: `jsdom` with MSW; the backend does not need to run. |
| **Who writes, who checks?** | The task's developer writes. The reviewer checks that every criterion that crosses layers is covered. |
| **Where does it live?** | `tests/integration/` in each repository, one file per feature or flow. |
| **When is it done?** | Every flow that crosses layers has an integration test and `integration-tests` is green in CI. |

## 🔁 From requirement to integration test

```mermaid
flowchart LR
    A[Requirement<br/>aligned by the PO with the client] --> B[Jira card<br/>criteria that cross layers marked]
    B --> C[DoR<br/>data model + route contract]
    C --> E[Environment<br/>PostgreSQL + migrations / MSW]
    E --> F[Code + integration tests<br/>same branch]
    F --> G[Pull Request<br/>template filled]
    G --> H[CI<br/>unit first, then integration with PostgreSQL]
    G --> I[Review<br/>layers covered, MSW = real API]
    H --> J[Merge into develop]
    I --> J
    J --> K[Deploy to the VM<br/>migrations already validated]
```

## 1. 🧩 What is integrated

An integration test checks **a flow**: several units working together with real infrastructure.

| | Backend (Django + pytest) | Frontend (Vue 3 + Vitest) |
|---|---|---|
| **The flow** | HTTP request → URL → view → service → ORM → PostgreSQL | Screen → `src/services/api.js` → `fetch` → updated screen |
| **Real** | Routes, views, services, both PostgreSQL databases, migrations, triggers, `pgvector`, JWT and permissions | Components, `api.js`, `fetch`, `localStorage`, the `session-expired` event |
| **Mocked** | Ollama, with `unittest.mock.patch` (it is slow, answers differently each time and CI has no model) | The backend API, answered by MSW (`tests/integration/server.js`) |
| **Example** | `POST /api/auth/login/` with the wrong password → 401 | Question to the AI with the API answering 503 → "O serviço de IA está indisponível no momento" |

- **The flow is not a unit.** The unit test checks `excerpt_rectangles` alone; the integration test checks that `GET /api/documents/<id>/paginas/<n>/highlight/` returns 403 for a user without permission.
- **An acceptance criterion can need both.** The rule in a unit test, the wiring in an integration test.
- **Not an integration test** (it gets a unit test): the logic of one function or component, every date format, every message.

Every integration test is independent:

- **Own data**: created in `setUpTestData` (backend) or declared with `server.use(...)` (frontend); never a manual seed or another test
- **Clean state**: `TestCase` rolls back after each test; `setup.js` resets the MSW handlers and `localStorage`
- **No real AI**: Ollama is always mocked
- **No order between tests**: any test can run alone
- **No real backend on the frontend**: `onUnhandledRequest: 'error'` makes a request with no MSW handler fail

## 2. 🎯 What is tested

**Must be tested** in the task's own PR:

| # | What | Example in the code |
|---|---|---|
| 1 | Each acceptance criterion that crosses layers, with at least one test | AKA-71 "Respeita a permissão do usuário": `test_highlight_without_permission_is_403` |
| 2 | The happy path: right status, data saved, screen updated | `test_highlight_returns_the_rectangles_of_the_excerpt` |
| 3 | Each error the user can see: 400, 401, 403/404, 415, 429, 503 | `test_highlight_without_token_is_401` |
| 4 | Each rule that depends on the role (Engenharia, Qualidade, Administrador) | `test_outros_papeis_recebem_403` (`test_consulta_auditoria.py`) |
| 5 | Each side effect: history, audit log, question record | `test_negado_nao_grava_log_de_acesso` (`test_existencia_minima.py`) |
| 6 | Database rules that only exist in PostgreSQL: migrations, triggers, append-only tables | `test_update_por_sql_direto_e_recusado_pelo_banco` (`test_log_imutavel.py`) |
| 7 | On the frontend: the screen reacting to each API answer | `pergunta.spec.js` → AI down (503), session expired (401) |

**Not integration tested:**

- What the unit tests already cover in detail (each format, each message, each `if`/`else` inside a function)
- The real Ollama model
- CSS, layout and visual details
- Third-party services outside the system

**Unit or integration?**

| The behavior depends on... | Test |
|---|---|
| The logic of one function or component | Unit (`tests/unit`) |
| The database, a real HTTP request, or several modules wired together | Integration (`tests/integration`) |
| A screen and the API answer together | Frontend integration (`tests/integration`, with MSW) |

## 3. ⏱️ When it is tested

The steps below are part of the [Integration Test Flow](#integration-tests) and of the full [Task Flow](#task-flow).

| Moment | What happens | Who |
|---|---|---|
| Refinement | The criteria that cross layers are marked on the card | PO, team |
| Planning ([DoR](#dor)) | Data model available and route contract defined for those criteria; otherwise the card does not start | Team |
| Before the first test | Environment ready: Docker with both databases and `.env` (backend); MSW handler with the contract's response (frontend) | Developer |
| While coding | Each integration test is written together with the route or screen it checks | Developer |
| Before pushing | `pytest tests/integration` or `npm run test:integration` is green whenever the database, a route or a screen changed | Developer |
| Every PR and push to `develop`/`main` | `integration-tests` runs after the unit tests, with PostgreSQL as a service | CI |
| Review | Every criterion that crosses layers is covered and the MSW handlers match the real API; otherwise **Request changes** | Reviewer |
| After the merge | The deploy applies the migrations on the VM; the tests keep running on every later PR | Pipeline, CI |
| When a backend response changes | The frontend MSW handler is updated in the same cycle: nothing checks it automatically | Developer |

## 4. 📝 The model

### 4.1 Names and places

| | Backend | Frontend |
|---|---|---|
| **Test file** | `tests/integration/test_<feature>.py` | `tests/integration/<flow>.spec.js` |
| **Base** | `django.test.TestCase` + `django.test.Client`; `TransactionTestCase` only when the code needs a real commit (slower) | `mount()` (Vue Test Utils) in `jsdom` + MSW (`server.js`, `setup.js`) |
| **Grouping** | One class per flow or criterion | One `describe('<flow>')` per flow |
| **Test name** | `test_<situation>_<expected_result>` | `it('<expected result> when <situation>')` |
| **Structure** | Arrange (data in the database), Act (one request), Assert (status, database, side effects) | Arrange (`server.use`), Act (one user action), Assert (`vi.waitFor` on the screen) |

- Use `databases = {"default", "credenciais_db"}` whenever the flow goes through users or login
- Shared helpers are imported from `tests.integration.<file>` (e.g. `_documento_valido`)
- Several inputs in one test: `with self.subTest(field=...)` shows which one failed

### 4.2 Backend template

```python
# tests/integration/test_<feature>.py
import json
from unittest.mock import patch

from django.test import Client, TestCase

from core_api.services.auth.autenticacao import AuthService
from credenciais.models import Papel


class <Flow>Test(TestCase):
    # the flow reads the credentials database: allow both databases
    databases = {"default", "credenciais_db"}

    @classmethod
    def setUpTestData(cls):
        # Arrange: the test database starts empty; the test creates what it needs
        AuthService.create_user(
            {"email": "<user>@akaer.com.br", "password": "<password>", "name": "<name>", "role": Papel.<ROLE>}
        )

    def request(self, payload, token=None):
        headers = {"HTTP_AUTHORIZATION": f"Bearer {token}"} if token else {}
        return Client().post("/api/<route>/", data=json.dumps(payload), content_type="application/json", **headers)

    @patch("core_api.services.rag.pergunta.perguntar_ia", return_value="<fake answer>")
    def test_<situation>_<expected_result>(self, _ia):
        # Act: one real request through URL, view, service and database
        response = self.request({"<field>": "<value>"}, token="<token>")

        # Assert: status, what was saved and the side effects
        self.assertEqual(response.status_code, <status>)
        self.assertTrue(<Model>.objects.filter(<filter>).exists())
```

### 4.3 Frontend template

```js
// tests/integration/<flow>.spec.js
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { mount } from '@vue/test-utils';
import { http, HttpResponse } from 'msw';
import Component from '@/components/<path>/<Component>.vue';
import { API, server } from './server';

describe('<flow>', () => {
  beforeEach(() => localStorage.setItem('akaer_token', 'test-jwt'));

  it('<expected result> when <situation>', async () => {
    // Arrange: the API answer from the route contract
    server.use(http.post(`${API}/<route>/`, () => HttpResponse.json({}, { status: <status> })));
    const wrapper = mount(Component, { props: {} });

    // Act: one user action
    await wrapper.find('<selector>').trigger('click');

    // Assert: what the user sees after the API answers
    await vi.waitFor(() => expect(wrapper.text()).toContain('<expected text>'));
  });
});
```

### 4.4 Unit and integration in the same PR

A PR usually has both kinds. Example from [API-6SEM-BACKEND#69](https://github.com/DenariusData/API-6SEM-BACKEND/pull/69) (AKA-71):

| Behavior | Unit or flow | Test (file → name) | Type |
|---|---|---|---|
| Excerpt highlighted in the document | `core_api/services/excerpt_highlight.py` → `excerpt_rectangles` | `tests/unit/test_excerpt_highlight.py` → `test_each_excerpt_line_found_on_the_page_gets_a_rectangle` | Unit |
| The highlight respects the user's permission | `core_api/views/visualizacao_views.py` → `excerpt_highlight_view` (route + permission + database) | `tests/integration/test_visualizacao.py` → `test_highlight_without_permission_is_403` | Integration |

### 4.5 Integration rules (the author follows, the reviewer verifies)

- Every flow that crosses layers has at least one integration test
- The happy path, each error the user sees and each role rule of the flow have a test
- Side effects are checked (history, audit log, saved data), not only the status code
- Each test creates its own data and depends on no other test
- Ollama is mocked; nothing else in the backend flow is
- Frontend: the MSW handlers match the real backend response (updated in the same cycle if the response changed)
- `pytest tests/integration` / `npm run test:integration` pass locally

### 4.6 Responsibility

- **Author:** owns the integration tests of the flows they change, prepares the environment and keeps the MSW handlers in line with the backend.
- **Reviewer:** approves only when every flow that crosses layers has an integration test and the rules above hold.
- **Refused in review** (Request changes): a criterion that depends on the database or the API with no integration test; a test that depends on a manual seed or on another test; a test that only checks the status code when the criterion saves data; a backend response change with no MSW update.
- **Broken integration test on `develop`:** whoever finds it opens the fix right away or tells whoever made the last merge.

## 5. 🗺️ Integration test map

**Backend**: 28 files, 563 tests (counted from the code on `develop`, 2026-12-04).

| Test file | Tests | What it checks |
|---|---|---|
| `test_acervo.py` | 5 | Catalog lists only available documents the user can see, search by title or code (AKA-108) |
| `test_alertas_seguranca.py` | 10 | Security e-mail alerts: login blocked, too many accesses, files changed in bulk (AKA-78) |
| `test_aprovar_devolver.py` | 28 | Approve and return a document (S2-34) |
| `test_auth.py` | 16 | Login by role, invalid credentials, refused domain, profile from the token |
| `test_busca_vetorial.py` | 18 | AI search only in available documents (AKA-51 / S2-37) |
| `test_cadastro_usuario.py` | 7 | User registration with the right role and area permissions; repeated e-mail refused (AKA-104) |
| `test_consulta_auditoria.py` | 20 | Audit log query: administrator only, filters, pagination, CSV export (AKA-81 / RF29) |
| `test_consulta_documentos.py` | 36 | Pending queue, my documents and detail (S2-35) |
| `test_dados_pessoais.py` | 35 | Personal data editing and e-mail confirmation (S2-49) |
| `test_documento.py` | 11 | Business database tables and rules (AKA-14); no personal data in it (AKA-11) |
| `test_exclusao_conta.py` | 10 | Account deletion by the owner or the administrator; logs and documents kept with the uuid (AKA-110) |
| `test_existencia_minima.py` | 16 | A user without permission cannot tell that the document exists |
| `test_incidentes.py` | 16 | Incident confirmation and notice to the data subjects by e-mail (AKA-113) |
| `test_exportacao_dados.py` | 27 | Personal data export in JSON and PDF, own data only, limits per minute and per day (AKA-75 / AKA-76) |
| `test_log_auditoria.py` | 20 | Audit log written automatically (AKA-31) |
| `test_log_imutavel.py` | 11 | Append-only log: the application and the database refuse updates and deletes (AKA-80) |
| `test_pergunta.py` | 23 | Question to the AI: answer with sources, pt-BR/en, question record (AI mocked) |
| `test_permissao_busca.py` | 21 | The AI only receives excerpts the user can see, by area and confidentiality level |
| `test_processamento.py` | 27 | Processing of the approved document for the AI (AKA-62 / S2-38) |
| `test_reaplicar_exclusoes.py` | 16 | Deletions applied again after a backup restore, enforced by the database (AKA-119) |
| `test_reenviar.py` | 35 | Resubmission of a returned document (S2-36) |
| `test_registro_exclusoes_arquivo.py` | 11 | Own backup file of the deletion record, to redo deletions if the whole database is lost (AKA-119) |
| `test_sugerir_tipo.py` | 8 | Document type suggestion before upload: no model, AI down, PDF without text |
| `test_termos.py` | 21 | Terms and consent: mandatory terms block access, acceptance saved and immutable, terms validity (AKA-109 / AKA-117) |
| `test_upload.py` | 43 | Upload that saves the document and the form select options (S2-32) |
| `test_validacao.py` | 17 | Validation flow, Confidential rule, Administrator rule, migration (S2-33) |
| `test_validacao_permissao.py` | 23 | Permission filter demo validation and the `validar_permissao_demo` command (S2-26) |
| `test_visualizacao.py` | 32 | Secure viewer: page as image, permission, watermark, access log, format (AKA-48 / S2-43) |

**Frontend**: 6 files, 32 tests.

| Test file | Tests | What it checks |
|---|---|---|
| `acervo.spec.js` | 3 | Catalog lists the documents, sends the search, explains when nothing is found (AKA-108) |
| `excluirConta.spec.js` | 3 | Right password deletes and ends the session; wrong password shows the error (AKA-110) |
| `exportarDados.spec.js` | 13 | Export in JSON and PDF, file name, limits (429), server error, buttons locked while generating (AKA-75) |
| `login.spec.js` | 2 | Whole `App.vue`: login → token saved → terms → dashboard; refused credentials keep the login screen |
| `pergunta.spec.js` | 5 | Answer with sources, excerpt apart from the AI interpretation (AKA-25), AI down (503), 401 ends the session |
| `termos.spec.js` | 6 | Acceptance only with all mandatory terms, refusing goes back to login, revoking an optional term (AKA-109) |

## 6. ▶️ How to run

Backend once per machine: Docker Desktop open, `docker compose up -d` (PostgreSQL with `pgvector` on port 5434 and the credentials database on 5433) and `.env` filled with `DEFAULT_DB_*` and `CREDENCIAIS_DB_*`. The frontend needs only `npm install`.

| | Backend (`API-6SEM-BACKEND`) | Frontend (`API-6SEM-FRONTEND`) |
|---|---|---|
| All integration tests | `pytest tests/integration` | `npm run test:integration` |
| One file | `pytest tests/integration/test_auth.py` | `npx vitest run --project integration login` |
| By name | `pytest tests/integration -k login` | `npx vitest run --project integration -t "senha"` |
| Faster reruns | `pytest tests/integration --reuse-db` (use `--create-db` after new migrations) | `npx vitest --project integration` (watch) |

## 7. ⚙️ CI and quality gate

| | Backend | Frontend |
|---|---|---|
| Pipeline (`.github/workflows/ci.yml`) | `lint` → `test` (unit) → `integration-tests` | `lint` → `unit-tests` → `integration-tests`, and `build` |
| Environment in CI | Both PostgreSQL databases as GitHub Actions `services`; migrations applied to the test databases | `jsdom` + MSW; no backend |
| Coverage | The `sonarqube` job adds unit and integration coverage in [SonarQube Cloud](https://sonarcloud.io/project/overview?id=DenariusData_API-6SEM-BACKEND) | Same, [SonarQube Cloud](https://sonarcloud.io/project/overview?id=DenariusData_API-6SEM-FRONTEND) |
| After the merge | The deploy to the VM applies the migrations of both databases | The deploy builds and publishes the site |

A failed integration test turns the PR red. The commands in CI are the same as above: if CI breaks, run the same command locally.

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
