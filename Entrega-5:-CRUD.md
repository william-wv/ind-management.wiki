 # CRUD de pallets

## Apresentação da funcionalidade

A funcionalidade de pallets permite administrar os pallets cadastrados no estoque. Por meio dela, usuários autorizados podem consultar os registros, cadastrar novos pallets, editar seus dados e remover registros.

Essa funcionalidade é importante porque mantém as informações do estoque centralizadas e atualizadas. A listagem é paginada para facilitar a consulta quando há muitos registros. Além disso, regras de validação evitam campos obrigatórios vazios e itens duplicados.

Cada pallet possui informações como item, largura, comprimento, localização, quantidade disponível e quantidade mínima.

### Operações disponíveis

- **Listar:** apresenta os pallets em páginas de até 10 registros.
- **Cadastrar:** cria um pallet após validar os dados enviados.
- **Editar:** carrega um pallet pelo ID e permite alterar seus dados.
- **Excluir:** remove o registro selecionado.

As rotas seguem o padrão REST, usando `/pallets` como recurso e os métodos HTTP para expressar as operações:

| Operação | Rota |
|---|---|
| Listar pallets | `GET /pallets` |
| Exibir formulário de cadastro | `GET /pallets/new` |
| Criar pallet | `POST /pallets` |
| Exibir formulário de edição | `GET /pallets/{id}/edit` |
| Atualizar pallet | `PUT /pallets/{id}` |
| Excluir pallet | `DELETE /pallets/{id}` |

As operações de cadastro e exclusão são restritas a administradores. As demais rotas do módulo exigem autenticação.

link da PR https://github.com/william-wv/ind-management/pull/8

## Uso de Inteligência Artificial

Durante o desenvolvimento, foi utilizado o assistente de IA integrado ao Copilot no VS Code para apoiar o aprendizado e a implementação. A IA foi usada como apoio: as sugestões foram analisadas, adaptadas ao projeto e verificadas com testes e ferramentas de qualidade.

### Ferramenta e finalidade

- **Ferramenta:** assistente de IA usando Copilot SDK no VS Code.
- **Finalidade:** compreender o código existente, investigar erros, discutir decisões de implementação e preparar ou revisar alterações.
- **Uso no desenvolvimento:** orientação sobre a classe `Request`, depuração do fluxo de exclusão e das mensagens flash, explicação das validações, implementação da paginação e adequação das rotas ao padrão REST.

### Exemplos de prompts

- “Explique como funciona a classe `Request`.”
- “O PHP está dizendo que a rota `delete-pallet` não foi encontrada; ajude-me a pensar no que pode estar acontecendo.”

### Resultados e verificação

O apoio da IA contribuiu para compreender melhor o fluxo entre rotas, controllers, models e views; escrever testes para os principais cenários do CRUD.

As alterações foram verificadas com testes automatizados e análise de qualidade. Nos testes executados durante o desenvolvimento:

- Os testes unitários passaram, incluindo os testes do model `Pallet` e do paginador.
- Os testes de integração verificaram autenticação e acesso às rotas.
- Os testes de aceitação cobriram cadastro inválido e válido, edição inválida e válida, listagem paginada e exclusão.
- `./run phpcs` passou sem erros.
- `./run phpstan` passou sem erros.

A IA foi usada como ferramenta de apoio; a implementação e a conferência dos resultados foram feitas no contexto do próprio projeto.

#### Video apresentação


- [Miguel](https://youtu.be/xnKb2f50bmU)
- [William](https://youtu.be/QPSayCiWvH8)

#### Referências

- Ruby on Rails for Agile Web Development, cap. 4: CRUD Operations and Database Management
- ASP.NET 3.5 Application Architecture and Design (Vivek Thakur, Packt), cap. 5: Model View Controller
- Mastering Xamarin.Forms (Ed Snider, Packt), cap. 2: MVVM and Data Binding
- RESTful Web API Design with Node.js (Valentin Bojinov, Packt), cap. 1: REST – What You Did Not Know (seção REST fundamentals)

