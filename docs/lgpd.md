# LGPD no AkaVision

> RNF03 — Anonimização de dados conforme a LGPD · RNF04 — Registro de logs de acesso e manipulação · RNF05 — Registros de descaracterização da base de dados

Este documento reúne **o que o sistema faz hoje** para proteger dados pessoais, com a evidência de cada item (task do Jira e PR). O que ainda não foi feito está listado na [Seção 10](#10-limitações-e-pendências), sem maquiagem.

Documentos relacionados:

- [Inventário de dados pessoais](inventario-dados-pessoais.md) — o que é guardado, para quê, base legal e retenção (art. 37)
- [Documentação da API](api.md) — rotas de dados pessoais, exportação e auditoria
- [Termo de Uso do Portal](Termo_de_Uso_do_Portal.pdf)

## Sumário

1. [Princípios aplicados](#1-princípios-aplicados)
2. [Separação da base de identificação](#2-separação-da-base-de-identificação)
3. [Pseudonimização e minimização (RNF03)](#3-pseudonimização-e-minimização-rnf03)
4. [Direitos do titular](#4-direitos-do-titular)
5. [Controle de acesso](#5-controle-de-acesso)
6. [Logs de acesso e manipulação (RNF04)](#6-logs-de-acesso-e-manipulação-rnf04)
7. [Registro de descaracterização da base (RNF05)](#7-registro-de-descaracterização-da-base-rnf05)
8. [Exclusão, backup e retorno do titular](#8-exclusão-backup-e-retorno-do-titular)
9. [Incidentes de segurança](#9-incidentes-de-segurança)
10. [Limitações e pendências](#10-limitações-e-pendências)

---

## 1. Princípios aplicados

| Princípio (LGPD, art. 6º) | Como aparece no sistema |
|---|---|
| **Finalidade e necessidade** (minimização) | Cada dado pessoal guardado tem finalidade registrada no inventário. Logs, listas e telas mostram só o necessário: o log guarda o uuid, as listas mostram o nome, nunca o e-mail |
| **Segurança** | Senha e tokens guardados só como hash; documento visto só como imagem com marca d'água; log que ninguém altera nem apaga |
| **Prevenção** | O filtro de permissão é aplicado **antes** da IA: o modelo nunca recebe trecho de documento que o usuário não pode ver |
| **Transparência e livre acesso** | O titular vê e corrige os próprios dados (*Meus dados*) e baixa uma cópia deles (JSON ou PDF) |
| **Responsabilização** | Toda ação relevante fica registrada no log de auditoria, consultável pelo administrador |

Além disso, **a IA roda localmente** (Ollama, decisão D1): nenhum documento nem pergunta sai para uma API externa.

## 2. Separação da base de identificação

### Como é

Os dados de identificação ficam num **banco separado**, em outro servidor PostgreSQL, longe do banco de documentos:

| Banco (container) | Porta | Guarda |
|---|---|---|
| `credenciais` (`credenciais-postgres`) | 5433 | Usuário: nome, e-mail, hash da senha, papel, dados de login e de confirmação de e-mail |
| `rag` (`rag-postgres`) | 5434 | Documentos, trechos e embeddings, permissões, histórico, termos, incidentes, logs. Pessoas aparecem **só pelo uuid** |

- Cada banco tem **usuário e senha próprios** (gerados no `.env` da VM pelo `instalar-vm.sh`) e só aceita conexão de dentro da própria máquina (`127.0.0.1`). Ver [`docker-compose.prod.yml`](https://github.com/DenariusData/API-6SEM-BACKEND/blob/develop/deploy/docker-compose.prod.yml).
- No Django, o roteador [`credenciais/db_router.py`](https://github.com/DenariusData/API-6SEM-BACKEND/blob/develop/credenciais/db_router.py) manda o app `credenciais` (model `Usuario`) para o banco de credenciais e todo o resto para o `rag`, e **recusa relação** entre os dois.
- O vínculo é só o uuid: `PerfilOperacional.usuario_id` guarda o mesmo uuid de `credenciais.usuario.id`, **sem chave estrangeira** (não existe FK entre bancos). Testes automáticos conferem que cada app vai para o banco certo e que não há relação entre os dois (`test_db_router`), e que as tabelas de log não têm coluna de dado pessoal (`test_log_auditoria`, `test_log_imutavel`).

*Evidência:* AKA-11 (PR #8 do back), modelagem em [`modelagem-dados.md`](https://github.com/DenariusData/API-6SEM-BACKEND/blob/develop/docs/modelagem-banco/modelagem-dados.md), Seção 1.8.

### O que essa separação garante (LGPD)

Pergunta da apresentação de LGPD: *"o que garantimos da LGPD fazendo essa separação?"*

| Garantia | Artigo | Por quê |
|---|---|---|
| **Pseudonimização** | art. 13, §4º | O banco de negócio sozinho não identifica ninguém: para saber quem é o uuid é preciso a informação guardada à parte, em ambiente separado e com outra senha. É exatamente a definição de pseudonimização da lei |
| **Segurança e prevenção** | art. 6º, VII e VIII; art. 46 | Um vazamento do banco de documentos, do log, das perguntas à IA ou de um backup deles **não expõe nome nem e-mail**. O dano possível de um incidente fica menor |
| **Necessidade (minimização)** | art. 6º, III | Cada parte do sistema acessa só o dado de que precisa: a busca, a IA, os logs e a validação trabalham com o uuid; só o login e *Meus dados* leem o banco de credenciais |
| **Eliminação** | art. 18, VI | Apagar a linha do titular no banco de credenciais desidentifica todo o resto de uma vez, **sem mexer no log**, que é imutável (AKA-110). Ver a [Seção 4](#4-direitos-do-titular) |
| **Auditoria sem dado pessoal** | art. 6º, X (responsabilização) | O log grava e mostra só o uuid (AKA-80, AKA-116): a trilha de auditoria existe sem copiar dado pessoal |
| **Menor risco em incidente** | art. 48, §1º, III e Res. CD/ANPD nº 15/2024 | Na comunicação de incidente, a lei pede as medidas técnicas de proteção usadas; dados pseudonimizados reduzem o risco avaliado para os titulares |

### O que ela **não** garante

- **Quem tem acesso aos dois bancos consegue cruzar os dados.** Por isso as credenciais de cada banco são diferentes, ficam só no `.env` da VM (permissão 600) e as portas não saem da máquina.
- **Texto livre pode conter dado pessoal digitado:** perguntas à IA, comentário de devolução, texto dos documentos. A separação protege o que o sistema guarda de propósito, não o que o usuário escreve. Esses textos são tratados por permissão e pela exclusão da conta (as perguntas são apagadas).
- **Não é anonimização:** a ligação uuid → pessoa existe enquanto a conta existe (ver a nota da [Seção 3](#3-pseudonimização-e-minimização-rnf03)).

### Como mostrar ao vivo

Na VM do back:

```bash
docker ps                      # dois containers: credenciais-postgres e rag-postgres

docker exec -it credenciais-postgres psql -U credenciais -d credenciais \
  -c "select nome, email from usuario limit 3;"     # nome e e-mail ficam aqui

docker exec -it rag-postgres psql -U rag -d rag \
  -c "select usuario_id, acao, criado_em from log_auditoria order by id desc limit 3;"
                                                     # aqui só o uuid
```

## 3. Pseudonimização e minimização (RNF03)

O sistema aplica **pseudonimização**: o dado que identifica a pessoa (nome, e-mail) é trocado por um identificador (uuid) em tudo o que não precisa dele, e a ligação entre os dois fica guardada à parte, no banco de credenciais.

| Medida | Onde | Evidência |
|---|---|---|
| Logs guardam só o **uuid** do usuário, nunca nome, e-mail, telefone ou senha | `log_auditoria`, `log_acesso` | AKA-31, AKA-80 (PR #45). Teste automático confere colunas e valores |
| Log de alteração guarda só **os nomes dos campos** alterados, não os valores antigos nem novos | `log_auditoria.campos_alterados` | AKA-31 (PR #25) |
| **IP removido** do log de acesso | coluna `ip_origem` apagada | AKA-80 (PR #45, migration `0010_log_imutavel`) |
| A tela de Auditoria e o CSV mostram **só o uuid** de quem fez a ação: a consulta do log não acessa o banco de credenciais (pedido do professor na apresentação de LGPD) | tela de Auditoria | AKA-81 (PR #56), AKA-116 |
| Listas e detalhes de documentos mostram pessoas **só pelo nome**, sem e-mail | `GET /api/documents/...` | S2-35 |
| Lista de responsáveis devolve **só id e nome** | `GET /api/responsaveis/` | S2-32 |
| Senha guardada só como **hash** (PBKDF2, padrão do Django) | `usuario.senha_hash` | AKA-11 |
| Token de confirmação de e-mail guardado só como **hash SHA-256**, de uso único, válido por 24 horas | `usuario.token_confirmacao_hash` | AKA-57 (PR #32) |
| Marca d'água com nome e e-mail montada **na hora** de gerar a imagem, **sem ser gravada** | visualizador | AKA-48 (PR #27) |
| O PDF original **nunca sai do servidor**: o navegador recebe só imagens das páginas | visualizador | AKA-48 (PR #27) |

**Sobre o termo "anonimização".** Pela LGPD (art. 5º, III e XI), dado anonimizado é o que não pode mais ser ligado à pessoa por nenhum meio razoável. O que o sistema faz é **pseudonimização**: a ligação existe, mas fica isolada no banco de credenciais. Quando a conta é excluída, a linha do titular some do banco de credenciais e o uuid que fica no banco de negócio deixa de apontar para alguém (ver a [Seção 8](#8-exclusão-backup-e-retorno-do-titular)).

## 4. Direitos do titular

| Direito (art. 18) | Como o usuário exerce | Evidência |
|---|---|---|
| Confirmação e acesso | Tela *Meus dados* (`GET /api/auth/me/`) | AKA-56 |
| Correção | Edita nome e e-mail em *Meus dados*. A troca de e-mail só vale depois de confirmada pelo link enviado ao novo endereço | AKA-56, AKA-57 (PR #32) |
| Portabilidade | Botão *Baixar meus dados*, em **JSON ou PDF**, com dados da conta, envios, histórico de validação e acessos a documentos | AKA-75 (PR #43) |
| — limite de abuso | Até 1 exportação por minuto e 5 por dia | AKA-76 (PR #54) |
| — sem vazar documentos | A exportação **nunca** leva o conteúdo dos documentos, nem senha, hash ou token | AKA-77 (PR #53) |
| Consentimento e revogação | Tela de termos no primeiro acesso: obrigatórios bloqueiam o acesso, opcionais podem ser recusados e revogados em *Meus dados*. Cada resposta grava usuário, termo, versão do documento, data e o **hash do termo** (ver [Prova de consentimento](#prova-de-consentimento-aka-109)). Cada termo tem **validade em dias**: vencida, a resposta precisa ser renovada. **Só o documento tem versão** (1, 2, 3...); as cláusulas (Termo de Uso, Aviso de Privacidade, Comunicações...) não têm versão própria e cada uma mantém o seu aceite e o seu obrigatório ou opcional. O administrador **não edita uma cláusula sozinha**: edita o documento e publica uma versão nova, e o usuário responde o documento inteiro de novo (**folha nova**). O usuário vê em *Meus dados › Histórico de aceites* **todas as versões que já respondeu**, as antigas só para leitura | AKA-109, AKA-117, AKA-121 |
| Eliminação | *Meus dados › Excluir minha conta* (com a senha) ou o administrador em *Gestão de Usuários*. **Exclusão física** da linha no banco de credenciais, também depois de restaurar backup — ver [Seção 8](#8-exclusão-backup-e-retorno-do-titular) | AKA-110, AKA-119 |

A identidade vem sempre do token: **não há como pedir os dados de outra pessoa**.

### Prova de consentimento (AKA-109)

A LGPD (art. 8º, §2º) põe o **ônus da prova** do consentimento no controlador. Cenário: o usuário recusou receber e-mail da empresa, a empresa manda, e ele abre um processo. A empresa precisa mostrar o que ele respondeu, quando, e diante de qual versão do documento de termos.

| O que fica gravado | Onde | Para que serve |
|---|---|---|
| **Hash SHA-256 de cada cláusula** (título, texto, obrigatório e validade, mais um número interno de versão que ninguém vê nem digita) | `termo.hash_conteudo`, calculado ao cadastrar | Mostra que aquele texto é aquele e não foi alterado. Texto novo, cláusula nova, hash novo |
| **Hash do termo na hora da resposta** | `aceite_termo.hash_termo` | Liga a resposta ao texto exato que o usuário viu |
| **Versão do documento** (AKA-120): cada conjunto de termos em vigor vira um registro com **hash próprio**, data de vigência, quem publicou e a lista exata das cláusulas que o formam | `documento_termos` e `documento_termos_item` | Mostra qual documento inteiro estava valendo naquele dia, com o que tinha dentro |
| **Documento que o usuário viu** | `aceite_termo.documento` e `aceite_termo.hash_documento` | Liga cada resposta à versão do documento exibida na tela |
| **Lote da resposta** | `aceite_termo.lote_id` | Junta o que o usuário respondeu na mesma tela: aceitou A e B, recusou C |
| Usuário (só o uuid), aceitou ou recusou, data | `aceite_termo` | A resposta em si |

- **Só inclusão, no banco.** Um trigger recusa alterar ou apagar uma resposta, e outro recusa alterar o conteúdo de um termo (título, versão, texto, obrigatório, validade, hash) ou apagá-lo. Vale para o ORM, o admin e SQL direto. Só dá para desativar o termo, o que acontece quando sai versão nova.
- **Cláusula nova, hash novo, resposta nova.** Quando o administrador muda o texto de uma cláusula, ela vira um registro novo com hash novo (a antiga fica inativa) e todos precisam responder de novo; as respostas antigas ficam com o hash antigo. Cláusula que não mudou continua o mesmo registro, com o mesmo hash.
- **Versão nova do documento.** Não se edita cláusula solta. O administrador abre *Admin › Termos › Editar documento*, que traz todas as cláusulas preenchidas, altera, adiciona ou remove o que precisar e publica (`POST /api/termos/documentos/`, com a lista completa). O sistema grava uma **versão nova do documento**, numerada em sequência, com hash novo. Sem nenhuma mudança a publicação é recusada: o mesmo conjunto nunca gera duas versões. As versões aparecem em *Admin › Termos › Versões do documento* (`GET /api/termos/documentos/`).
- **Histórico do usuário.** `GET /api/auth/termos/historico/` (e *Meus dados › Histórico de aceites*) mostra ao próprio usuário cada versão do documento que ele respondeu, da mais recente para a mais antiga: o **texto de cada cláusula como ele viu**, se ela é obrigatória ou opcional e o que ele respondeu (aceitou, recusou ou não respondeu). As versões anteriores são só leitura; o texto delas não muda porque o banco não deixa alterar uma cláusula depois de gravada.
- **Folha nova (AKA-121).** Como num documento em papel, alterar qualquer cláusula faz o documento antigo deixar de valer: **só conta a resposta dada ao documento em vigor**. No próximo acesso o usuário vê e responde **todos** os termos de novo, e as respostas ficam juntas na mesma versão do documento. As respostas aos documentos anteriores continuam guardadas como prova do que valia antes, mas não liberam mais o acesso. As respostas antigas sem documento (anteriores ao hash do conjunto) também não valem: o usuário assina o documento atual no próximo login.
- **Comprovante.** O administrador consulta `GET /api/termos/comprovante/?usuario_id=<uuid>` e recebe, em ordem de data, cada resposta com a cláusula, os hashes, o lote, **a versão do documento** (id, número, hash, data de vigência e cláusulas), se é a vigente e se o termo **ainda bate com o hash** (`integro`).
- **Conferência.** `python manage.py verificar_termos` recalcula o hash de todos os termos e de **cada versão do documento** (a partir dos termos que a formam) e confere cada resposta com o termo e o documento dela. Sai com erro se achar qualquer diferença, então pode ser agendado.

**Como fica a prova** (o exemplo do e-mail): "no dia 10/12, diante do documento de hash `9f3a…` (versão 4 do documento: Termo de Uso, Aviso de Privacidade e Comunicações por e-mail, com o texto de cada uma), o usuário `uuid` aceitou o Termo e o Aviso e **recusou** Comunicações por e-mail". Tudo isso sai do comprovante e é conferido pelo `verificar_termos`; o banco não deixa alterar nenhuma das peças.

Não há IP nem navegador na resposta: o IP é dado pessoal e foi retirado do log por decisão de 11/11 (Seção 7). A prova é o uuid, a data, a resposta e o hash.

## 5. Controle de acesso

- **Permissão = usuário + área + nível de sigilo máximo** naquela área (decisão D9). Pertencer a uma área não libera todos os documentos dela. *Evidência:* AKA-26 (PR #48).
- **Filtro antes da IA:** a busca só recupera trechos de documentos disponíveis que o usuário pode ver; o modelo nunca recebe trecho de fora da permissão. Validado com dois usuários fazendo a mesma pergunta. *Evidência:* AKA-26 (PR #48), AKA-66 (PR #55, relatório em `docs/validacoes/` do back).
- **Existência mínima (D11):** quem não tem permissão recebe só "Acesso não autorizado", sem título, código, área ou trecho. *Evidência:* AKA-27 (PR #49).
- **Quem envia não aprova o próprio documento (D12)**, e só o administrador valida.

## 6. Logs de acesso e manipulação (RNF04)

| Log | O que registra | Onde |
|---|---|---|
| `log_auditoria` | Criação, alteração e exclusão de documentos, fluxo de validação (envio, aprovação, devolução), login e login falho, exportação de dados pessoais, respostas e vencimento de termos, exclusão de conta, alertas de segurança, incidente confirmado e titulares notificados | Banco `default` |
| `log_acesso` | Visualização de documento | Banco `default` |

Cada linha guarda **quem** (uuid), **o quê** (ação), **sobre o quê** (entidade e id do registro) e **quando** (data/hora). Nenhuma guarda dado pessoal.

- **Só de inclusão:** um trigger no banco recusa `UPDATE` e `DELETE` nas duas tabelas, venha do sistema, do painel administrativo ou de SQL direto. Excluir um documento ou um usuário **não** apaga o log. *Evidência:* AKA-80 (PR #45), com testes automáticos para cada caso.
- **Consulta:** o administrador consulta e filtra o log (id do usuário, período, ação) e exporta o resultado em CSV. A tela mostra só o uuid, nunca o nome. *Evidência:* AKA-81 (PR #56 do back e #44 do front), AKA-116.

## 7. Registro de descaracterização da base (RNF05)

Registro dos procedimentos que **retiraram ou impediram** dados pessoais na base, em ordem de data. Cada linha tem a evidência (PR e, quando houve, migration) que permite conferir o que foi feito.

| Data | Base / tabela | Dado | Procedimento | Motivo | Evidência |
|---|---|---|---|---|---|
| 22/09/2026 | `credenciais_db` | Identificação do usuário | Dados de identificação separados num banco próprio; o banco de documentos referencia a pessoa só pelo uuid | Isolar o dado que identifica a pessoa (pseudonimização) | AKA-11, PR #8 (back) |
| 22/09/2026 | `credenciais_db.usuario` | Senha | Guardada só como hash (PBKDF2); a senha em texto nunca é gravada | Segurança da credencial | AKA-11, PR #8 (back) |
| 21/10/2026 | visualizador | Nome e e-mail na marca d'água; PDF original | Marca d'água gerada na hora, sem gravar; o PDF nunca é enviado ao navegador | Rastrear vazamento sem guardar dado novo | AKA-48, PR #27 (back) |
| 25/10/2026 | `default.log_auditoria` | Valores alterados | O log de alteração guarda só os **nomes** dos campos, nunca os valores | Não copiar dado pessoal para o log | AKA-31, PR #25 (back) |
| 25/10/2026 | `credenciais_db.usuario` | Token de confirmação de e-mail | Guardado só como hash SHA-256, de uso único, com validade de 24 h | Não guardar credencial reaproveitável | AKA-57, PR #32 (back) |
| 11/11/2026 | exportação de dados pessoais | Hash da senha, tokens | Excluídos do arquivo exportado, que só explica que eles existem | O titular recebe seus dados, não credenciais | AKA-75, PR #43 (back) |
| 13/11/2026 | `default.log_acesso` | **IP de origem** | Coluna `ip_origem` **removida** (e com ela os IPs já gravados); a visualização deixou de gravar e a exportação deixou de mostrar o IP | IP é dado pessoal e o RF21 pede auditoria sem dado pessoal (decisão de 11/11) | AKA-80, PR #45 (back), migration `0010_log_imutavel` |
| 13/11/2026 | `default.log_acesso`, `default.log_auditoria` | Ligação com o usuário | O log deixou de ser apagado em cascata com o usuário ou o documento; fica só o uuid | Manter a trilha de auditoria sem dado pessoal | AKA-80, PR #45 (back) |
| 18/11/2026 | exportação de dados pessoais | Conteúdo de documentos | Confirmado por teste que a exportação não leva nenhum documento | Não vazar documento de terceiros pela portabilidade | AKA-77, PR #53 (back) |
| 23/11/2026 | `credenciais_db.usuario`, `default.registro_pergunta`, `default.perfil_operacional` | Conta do titular | **Exclusão física** da linha do usuário; perguntas à IA e permissões apagadas; perfil sem matrícula, cargo e avatar | Direito de eliminação (art. 18, VI) | AKA-110, PR #63 (back) |
| 30/11/2026 | tela e CSV de Auditoria | Nome do usuário | A consulta do log deixou de buscar o nome no banco de credenciais: mostra só o uuid | Auditoria sem dado pessoal, pedido do professor | AKA-116 |
| 30/11/2026 | `credenciais_db` restaurado de backup | Contas já excluídas | Tabela `exclusao_titular` (só o uuid), trigger e função no próprio banco apagam de novo quem voltou com o backup; o comando `reaplicar_exclusoes` refaz a limpeza do banco de negócio | A exclusão não pode ser desfeita por um backup | AKA-119, migration `credenciais/0004_exclusao_titular` |
| 03/12/2026 | `default.termo`, `default.aceite_termo` | Conteúdo dos termos e respostas | Hash SHA-256 de cada versão do termo e de cada resposta; triggers recusam alterar ou apagar. A resposta guarda só o uuid, sem IP | Provar o consentimento sem ampliar o dado pessoal (art. 8º, §2º) | AKA-109, migrations `core_api/0019` e `0020` |
| 04/12/2026 | `default.documento_termos`, `default.documento_termos_item` | Versões do documento de termos | Cada conjunto de termos em vigor gravado com hash próprio e os termos que o formam; cada resposta aponta para o documento que o usuário viu; triggers recusam alterar ou apagar | Um hash por documento, pedido do professor (art. 8º, §2º) | AKA-120, migrations `core_api/0021` e `0022` |
| 04/12/2026 | `default.aceite_termo` | Respostas a documentos anteriores | Deixam de valer para o acesso (folha nova): o usuário responde o documento em vigor inteiro de novo; as antigas ficam só como prova | Uma assinatura por documento, pedido do professor | AKA-121 |

Os usuários de demonstração (`seed_usuarios_demo`) são **fictícios**: nenhum dado pessoal real é usado em desenvolvimento, testes ou apresentação.

## 8. Exclusão, backup e retorno do titular

Pedido do professor na apresentação de LGPD: *"garantia do backup de exclusão dos dados e atualização caso o usuário deseja retornar"*.

### Exclusão física (AKA-110)

A linha do titular em `credenciais_db.usuario` é apagada de verdade (`DELETE`), não só marcada como inativa. No banco de negócio, as perguntas à IA e as permissões são apagadas e o perfil perde matrícula, cargo e avatar. Log, histórico e documentos ficam, com o uuid que não aponta mais para ninguém.

### Garantia no backup (AKA-119, implementado)

Restaurar um backup antigo traria de volta quem já pediu a exclusão. A regra fica **no próprio banco de dados**, sem arquivo fora dele:

1. **Tabela `exclusao_titular`** no banco de credenciais, com **só o uuid** e a data. Ela é gravada na mesma transação que apaga o usuário, e o banco recusa `UPDATE` e `DELETE` nela (só inclusão, como o log de auditoria). O log de auditoria (ação `EXCLUIDO`, no banco de negócio) guarda o mesmo uuid.
2. **Trigger em `usuario`**: qualquer `INSERT` de um uuid listado na tabela é barrado pelo banco, venha do sistema, de SQL direto ou de `pg_restore --data-only`.
3. **Função `aplicar_exclusoes_credenciais()`**: apaga de `usuario` quem estiver na tabela. Cobre a restauração completa (`pg_restore --clean`), em que o `pg_dump` só recria o trigger depois de carregar os dados.
4. **Restauração sobre um banco existente**: o `pg_restore` pula a tabela `exclusao_titular` por uma lista (`-L`), para ela não voltar a um estado antigo. Em seguida roda-se a função do passo 3.
5. **Banco de negócio**: depois de restaurá-lo, `python manage.py reaplicar_exclusoes` junta a tabela e o log e refaz a limpeza (perguntas, permissões, perfil). Rodar duas vezes não muda nada; `--simular` só mostra quantos voltaram.
6. **Rede de segurança no login**: se alguém voltou e ninguém rodou nada ainda, o primeiro login dele apaga a conta de novo e é recusado.

Procedimento com os comandos no [README de deploy do back](https://github.com/DenariusData/API-6SEM-BACKEND/blob/develop/deploy/README.md#backup-e-restauração-sem-trazer-de-volta-quem-foi-excluído-aka-119).

### Se o titular quiser voltar

| Opção | Como funciona | Situação |
|---|---|---|
| **A. Cadastro novo** | Quem foi excluído e quer voltar recebe um **cadastro novo**, com outro uuid. Nada da conta antiga é recuperado, porque nada dela foi guardado | **Em uso hoje** (é a consequência direta da exclusão física) |
| **B. Prazo de arrependimento** | "Excluir conta" bloquearia a conta por um prazo (ex.: 15 dias) antes da exclusão física, com um link para reativar. Passado o prazo, a exclusão acontece como hoje | **A decidir com o professor.** Atende "caso o usuário deseje retornar" sem guardar cópia, mas durante o prazo o dado ainda existe e o prazo precisaria constar no Aviso de Privacidade |

**Não fazemos:** guardar uma cópia dos dados excluídos "para o caso de ele voltar". Isso contraria a eliminação pedida pelo titular (art. 18, VI) e a exclusão física.

## 9. Incidentes de segurança

A LGPD (art. 48) e a Resolução CD/ANPD nº 15/2024 pedem que, se um incidente afetar dados pessoais e puder causar dano relevante, o controlador comunique a ANPD e **cada titular afetado**, de forma direta e individual, em até **3 dias úteis**.

| Etapa | Como funciona | Evidência |
|---|---|---|
| 1. Detecção | O sistema detecta sozinho: login bloqueado por senha errada, visualizações em massa e arquivos alterados em massa (ransomware, conferido pelo hash SHA-256 dos PDFs) | AKA-78, PR #64 (back) |
| 2. Alerta ao administrador | E-mail aos administradores com só o tipo, o horário e o id; o alerta também fica na Auditoria | AKA-78 |
| 3. Confirmação | Um alerta pode ser falso positivo. O administrador analisa e, se houve incidente, clica em *Confirmar incidente* (ou registra um incidente sem alerta na tela *Incidentes*) | AKA-114 |
| 4. Aviso aos titulares | O sistema manda **um e-mail individual** a cada titular afetado (todos ou os escolhidos): o que aconteceu, dados afetados, o que está sendo feito, o que ele pode fazer e o contato. Ninguém vê os outros destinatários | AKA-113 |
| 5. Registro e prazo | O incidente fica gravado (só ids), com `INCIDENTE_CONFIRMADO` e `TITULARES_NOTIFICADOS` no log; a tela mostra a data limite para comunicar a ANPD | AKA-113, AKA-114 |
| 6. Comunicação à ANPD | Feita pelo controlador no formulário do gov.br. É processo da empresa, fora do sistema | — |

## 10. Limitações e pendências

O que o projeto **não** entrega hoje, para que fique claro na avaliação:

| Pendência | Situação |
|---|---|
| **Restaurar sem pular a tabela de exclusões** | Se os dois bancos forem restaurados sobre bancos existentes sem o `-L`, a tabela e o log voltam ao mesmo ponto antigo e perdem as exclusões recentes. O procedimento do README manda sempre pular a tabela |
| **Retenção dos backups** | Os arquivos de backup antigos continuam guardando o dado do titular enquanto existirem: o sistema impede que ele volte ao ar, mas não apaga a cópia do arquivo. Falta definir o prazo de retenção dos backups |
| **Prova de consentimento: limites** | O trigger não vale contra quem é dono das tabelas ou superusuário do banco (o usuário da aplicação não deve ser dono), e o `TRUNCATE` não é bloqueado. As respostas anteriores à AKA-109 têm o hash do termo, mas **não** o do conjunto em vigor, e por isso ficam sem versão do documento; as gravadas entre a AKA-109 e a AKA-120 foram ligadas ao documento só quando o hash remontado pela data bateu com o gravado. Não há IP nem navegador na resposta, de propósito |
| **Respostas depois da exclusão da conta** | `aceite_termo` guarda só o uuid e continua existindo depois que a conta é excluída, como prova (art. 16 da LGPD). Se isso basta como base legal, é ponto para o professor ou o jurídico confirmar |
| **Prazo de arrependimento na exclusão** | Opção B da [Seção 8](#8-exclusão-backup-e-retorno-do-titular), a decidir com o professor |
| **Token após a exclusão** | Um token já emitido para a conta excluída vale até expirar; as rotas respondem 404 e o login deixa de funcionar na hora |
| **Prazos de retenção** | Vários itens do inventário estão "a definir"; não há rotina automática de descarte |
| **Texto das perguntas à IA** | `registro_pergunta` guarda a pergunta como foi digitada, e ela pode conter dado pessoal; não há anonimização desse texto |
| **Conteúdo dos documentos** | Documentos técnicos podem citar pessoas (autores, aprovadores); o conteúdo não é anonimizado, só protegido por permissão |
| **Feriados no prazo da ANPD** | O prazo de 3 dias úteis pula sábados e domingos, mas não feriados: o administrador confere o calendário |
| **Comunicação à ANPD** | Feita fora do sistema, pelo formulário do gov.br |
