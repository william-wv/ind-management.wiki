# Entrega — Autenticação

## Descrição geral

Esta entrega implementa a autenticação e o controle de acesso do sistema:

- Login com e-mail e senha, com a senha armazenada apenas como hash (`password_hash` / `password_verify`).
- Logout.
- Proteção das rotas internas pelo middleware `auth`: sem sessão, o usuário é redirecionado para `/login`.
- Perfis de usuário (`admin` e `basic`) e o middleware `admin`, que restringe páginas administrativas.
- Página de perfil com upload de avatar.
- Listagem de usuários, acessível somente ao administrador.
- Testes automatizados de aceitação (Codeception + Selenium), de acesso às rotas e unitários (PHPUnit).

**Pull Request principal:** [#6 — feat/auth](https://github.com/william-wv/ind-management/pull/6) 

## Propósito da funcionalidade

O sistema registra movimentações de estoque, e cada movimentação precisa estar associada a quem a realizou para que o histórico sirva como auditoria (RF03). A autenticação é a base disso: sem ela não há como saber qual usuário lançou uma entrada, saída ou inventário.

Ela também protege os dados. As páginas internas só são acessíveis a usuários logados, e operações sensíveis (gerenciar usuários e, nas próximas entregas, cadastrar pallets e definir estoque mínimo) ficam restritas ao administrador.

## Diferenças de ações entre os tipos de usuário

| Ação | `admin` | `basic` |
|---|:-:|:-:|
| Fazer login e logout | ✔ | ✔ |
| Ver o próprio perfil | ✔ | ✔ |
| Alterar o próprio avatar | ✔ | ✔ |
| Ver o link "Usuários" no menu lateral | ✔ | — |
| Acessar a listagem de usuários (`/users`) | ✔ | — (redirecionado para `/` com "Você não tem permissão para acessar essa página") |

Planejado para as próximas entregas (ver [Banco de Dados](Entrega-3%3A-Banco-de-Dados)):

| Ação | `admin` | `basic` |
|---|:-:|:-:|
| Consultar pallets e movimentações; ver aviso de escassez | ✔ | ✔ |
| Registrar entrada, saída e inventário | ✔ | ✔ |
| Cadastrar e editar pallets (inclui estoque mínimo) | ✔ | — |
| CRUD de usuários e alteração de perfil | ✔ | — |

## Rotas

| Método | Rota | Acesso |
|---|---|---|
| GET | `/login` | Público |
| POST | `/login` | Público |
| GET | `/` | Autenticado |
| GET | `/logout` | Autenticado |
| GET | `/profile` | Autenticado |
| POST | `/profile/avatar` | Autenticado |
| GET | `/users` | Somente `admin` |

## Testes automatizados

| Item | Teste |
|---|---|
| Acesso à área restrita sem autenticação | `tests/Acceptance/Authentication/LoginCest.php` → `accessRestrictedAreaWithoutAuthentication` |
| Autenticação com dados incorretos | `LoginCest` → `loginUnsuccessfully` |
| Autenticação bem-sucedida | `LoginCest` → `loginSuccessfully` |
| Logout | `LoginCest` → `logoutSuccessfully` |
| Rotas autenticadas e por perfil | `tests/Integration/Routes/RouteAccessTest.php` |
| Rotas públicas | `RouteAccessTest` → `test_login_page_is_accessible_without_authentication` |
| Métodos dos models | `tests/Unit/Models/Users/UserTest.php` |
| Outras classes | `tests/Unit/Lib/*`, `tests/Unit/Core/*`, `tests/Unit/Services/ProfileAvatarTest.php` |

## Download, execução, populate e dados de acesso

Ver [Instalação e Execução](Instalacao-e-Execucao).

## Uso de Inteligência Artificial

### Ferramentas utilizadas

| Ferramenta | Onde |
|---|---|
| Claude Code (modelos Claude Sonnet e Opus, Anthropic) | Extensão do VS Code, com acesso de leitura e escrita ao repositório |

### Finalidade

- Corrigir erros apontados pelo CI (PHPCS).
- Revisar o banco de dados e a documentação.
- Explicar partes do framework e da estrutura de testes.

Todo código gerado foi revisado, executado localmente (PHPUnit, Codeception, PHPCS e PHPStan) e só então mantido.

### Exemplos de prompts e resultados

#### 1. Erro no CI

**Prompt:** captura de tela do job PHPCS falhando, com a mensagem "err".

**Resultado:** a IA identificou espaços duplos em `class  AuthenticationsController  extends Controller` (regras `PSR2.Classes.ClassDeclaration`), corrigiu a linha e rodou o PHPCS localmente para confirmar.

#### 2. Dúvida de arquitetura (MVC)

**Prompt:** "no login, onde deve ficar a lógica de senha: no controller ou no model?"

**Resultado:** a IA mostrou como o projeto divide as responsabilidades. O **model** `User` concentra a regra de negócio: gera o hash no `__set` quando `password` é atribuído e confere a senha em `authenticate()` com `password_verify`. O **controller** `AuthenticationsController` só orquestra: lê os parâmetros, chama `User::findByEmail()` e `authenticate()`, grava a sessão com `Auth::login()` e redireciona. A **view** `authentications/new.phtml` apenas exibe o formulário. Conclusão: manter a regra no model deixa o controller enxuto e permite testar a senha em `UserTest` sem HTTP.

---

#### Video apresentação

- [William](https://youtu.be/r95oIP9nWvQ)
- [Miguel](https://youtu.be/uGgZkURV6Fg)
