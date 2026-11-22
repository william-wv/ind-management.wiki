# Entrega 7: Relação N:N — movimentações de pallets

## Apresentação da funcionalidade

Esta entrega registra entradas, saídas e inventários de pallets, mantendo o histórico de cada operação. Uma movimentação pertence a um usuário e pode envolver um ou mais pallets. Um pallet também pode participar de várias movimentações ao longo do tempo.

A relação entre `movements` e `pallets` é muitos-para-muitos (N:N), representada pela tabela `pallet_movements`. Essa tabela guarda também os dados específicos de cada pallet dentro da movimentação: quantidade, saldo anterior e saldo posterior.

### Regras principais

- Cada movimentação é registrada por um único usuário; um usuário pode registrar várias movimentações.
- Cada linha de `pallet_movements` associa uma movimentação a um pallet e registra os saldos antes e depois.
- Entrada soma a quantidade ao saldo; saída subtrai a quantidade, desde que haja saldo suficiente; inventário define o saldo contado.
- As gravações da movimentação, dos vínculos e dos saldos são agrupadas em uma transação do banco de dados.
- Movimentações registradas preservam o histórico. A remoção de uma linha durante o preenchimento do formulário retira o pallet da seleção antes do envio; não apaga uma movimentação já registrada.

> **Pull Request:** a vincular após a abertura do PR desta entrega.

## Modelagem da relação

```text
User 1 ── N Movement
Movement 1 ── N PalletMovement
Pallet 1 ── N PalletMovement
```

`PalletMovement` é um model, não somente uma tabela de junção sem conteúdo. Uma instância sua representa uma linha de `pallet_movements`:

| Campo | Significado |
|---|---|
| `movement_id` | movimentação a que a linha pertence |
| `pallet_id` | pallet associado |
| `quantity` | quantidade informada para essa operação |
| `quantity_before` | saldo do pallet antes da operação |
| `quantity_after` | saldo do pallet depois da operação |

O índice `UNIQUE (movement_id, pallet_id)` impede que o mesmo pallet apareça mais de uma vez na mesma movimentação. O mesmo pallet pode, porém, participar de outras movimentações. As chaves estrangeiras com `ON DELETE RESTRICT` impedem excluir um pallet ou uma movimentação que ainda tenha detalhes relacionados.

## Fluxo da aplicação

1. `GET /movements` abre o formulário e carrega os pallets cadastrados.
2. O formulário envia `movement[type]`, `movement[observation]` e uma lista `pallet_movements[index][pallet_id|quantity]`.
3. O controller obtém o usuário autenticado e delega o processamento ao serviço `App\Services\MovePallet`.
4. O serviço valida o tipo e a quantidade, grava a movimentação, calcula o saldo de cada pallet, grava uma linha de `PalletMovement` e atualiza o estoque.
5. `Database::transaction()` confirma tudo em caso de sucesso. Se uma etapa lança uma exceção, a transação é desfeita para evitar uma operação parcialmente gravada.
6. `GET /movements/history` mostra o histórico, incluindo tipo, usuário, observação e pallets com quantidade e saldos antes/depois.

O formulário permite remover uma linha da seleção antes do envio. Após o registro, a política é preservar o histórico: uma correção deve ser registrada por uma nova movimentação, em vez de apagar uma movimentação anterior.

### Consistência entre interface e validação no servidor

A interface mostra a opção de adicionar vários pallets somente para inventário, mas o serviço atualmente processa todas as linhas recebidas para qualquer tipo. A regra de permitir múltiplos pallets apenas em inventário também precisa ser validada no servidor; ocultar linhas no navegador não protege a regra contra uma requisição POST alterada.

Além disso, a interface permite informar zero como contagem de inventário, enquanto o serviço rejeita quantidades menores ou iguais a zero. Essa validação precisa ser alinhada para que um inventário com saldo físico zero possa ser registrado.

## Funcionamento do framework

### `BelongsToMany`

A classe `Core\Database\ActiveRecord\BelongsToMany` recebe o model de origem, o model relacionado, o nome da tabela intermediária e as duas chaves estrangeiras. Seus métodos `get()` e `count()` consultam os registros relacionados por meio dessa tabela.

Por exemplo, `Movement::pallets()` permite obter os pallets associados. Como `pallet_movements` contém dados próprios da operação, o caminho usado para consultar esses detalhes é `Movement::palletMovements()`, que retorna models `PalletMovement`. Assim, não se perdem `quantity`, `quantity_before` e `quantity_after`.

### Integridade e transação

Uma movimentação modifica mais de uma tabela. Sem uma transação, uma falha depois da gravação de `movements`, por exemplo, poderia deixar o histórico e o estoque divergentes. A camada `Database` mantém a conexão PDO usada pelos models e executa as gravações da operação sobre a mesma conexão transacional.

## Conceitos

### Relação N:N

Uma relação muitos-para-muitos ocorre quando cada registro de uma entidade pode se associar a vários registros de outra entidade e vice-versa. Neste caso, uma movimentação pode conter vários pallets, e cada pallet pode aparecer em várias movimentações. A tabela intermediária transforma a relação em duas relações 1:N.

**Referência:** ELMASRI, Ramez; NAVATHE, Shamkant B. *Fundamentals of Database Systems*. 7. ed. Pearson, 2016.

### Índice composto `UNIQUE`

O índice `UNIQUE (movement_id, pallet_id)` verifica a combinação das duas colunas, não cada coluna isoladamente. Ele permite que um `movement_id` apareça em várias linhas para pallets diferentes e que um `pallet_id` apareça em várias movimentações, mas bloqueia a repetição do mesmo par.

**Referência:** SILBERSCHATZ, Abraham; KORTH, Henry F.; SUDARSHAN, S. *Database System Concepts*. 7. ed. McGraw-Hill, 2019.

### Ajax, requisições síncronas e assíncronas

Ajax é uma técnica para enviar ou receber dados do servidor sem precisar navegar para uma nova página a cada operação. Uma requisição síncrona bloqueia a execução até receber resposta; uma assíncrona permite que a interface continue respondendo enquanto aguarda.

**Estado nesta entrega:** o formulário atual usa um envio HTML tradicional por `POST` e navegação da resposta. O código da página ainda não envia a criação da movimentação por Ajax. Portanto, a demonstração de criação via Ajax e a inspeção dessa requisição no DevTools precisam ser realizadas depois que esse fluxo for implementado; não se deve apresentar o POST tradicional como se já fosse Ajax.

**Referência:** FLANAGAN, David. *JavaScript: The Definitive Guide*. 7. ed. O'Reilly Media, 2020.

### JSON

JSON é um formato textual para representar dados estruturados. É comum em APIs Ajax, mas o formulário desta página envia campos HTML (`application/x-www-form-urlencoded`), não um corpo JSON. Se o envio for migrado para Ajax, o formato efetivamente enviado e o cabeçalho `Content-Type` devem ser conferidos no DevTools.

**Referência:** FLANAGAN, David. *JavaScript: The Definitive Guide*. 7. ed. O'Reilly Media, 2020.

### `readyState`, `async`, Promise e `wait`

- `XMLHttpRequest.readyState` informa o estado de uma requisição XHR; o valor `4` indica que a operação terminou. É uma API de navegador, não um status do servidor.
- O parâmetro `async` de `XMLHttpRequest.open()` define se o envio será assíncrono. A forma síncrona é desaconselhada na interface porque pode bloquear a página.
- Uma Promise representa o resultado futuro de uma operação assíncrona. `async`/`await` permite escrever código que aguarda uma Promise sem bloquear a interface inteira.
- Em testes de navegador, uma espera explícita (`wait`) pode ser necessária quando o teste depende de uma resposta Ajax ou de uma atualização assíncrona da tela. A espera deve observar o resultado esperado, em vez de depender de um atraso arbitrário quando houver uma condição verificável.

**Referência:** FLANAGAN, David. *JavaScript: The Definitive Guide*. 7. ed. O'Reilly Media, 2020. Documentação complementar: [MDN — XMLHttpRequest.readyState](https://developer.mozilla.org/docs/Web/API/XMLHttpRequest/readyState), [MDN — Promise](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Global_Objects/Promise) e [MDN — async function](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Statements/async_function).

## Roteiro de demonstração e aceitação

1. Abrir o formulário de movimentação e registrar uma entrada.
2. Registrar uma saída válida e verificar os saldos anterior e posterior.
3. Tentar uma saída maior que o saldo e confirmar que a operação não deixa alterações parciais.
4. Registrar um inventário com mais de um pallet e conferir os detalhes na página de histórico.
5. Retirar uma linha da seleção antes de enviar e confirmar que aquele pallet não é incluído.
6. Tentar excluir um pallet ou uma movimentação que tenha linhas dependentes e verificar a restrição de integridade referencial.
7. Para a demonstração Ajax exigida, enviar a operação sem navegação e inspecionar método, URL, payload, resposta e formato no DevTools. Esse cenário depende da implementação do envio Ajax.
8. Verificar que as rotas de movimentação exigem autenticação.

### Testes automatizados

Os cenários a cobrir incluem criação de movimentação e linhas associadas, atualização do estoque, saldo insuficiente, falha intermediária com rollback, listagem do histórico e acesso sem autenticação. Os comandos gerais usados pelo projeto na CI são:

```sh
./run test tests/Unit
./run test tests/Integration
./run test:browser
```

**Resultado registrado nesta página:** ainda não há testes específicos de movimentação no repositório no momento da documentação, portanto esses comandos não são declarados como evidência de aprovação da feature.

## Uso de Inteligência Artificial

### Ferramenta e finalidade

- **Ferramenta:** assistente de IA usando Copilot SDK no VS Code.
- **Finalidade:** apoiar o entendimento do ActiveRecord e das relações, discutir a modelagem e o fluxo do formulário, explicar a captura dos campos no controller e avaliar a necessidade de transação.
- **Uso responsável:** as respostas foram usadas como apoio ao aprendizado e à implementação. A modelagem, as alterações e os resultados devem ser conferidos pelo desenvolvedor e pelos testes do projeto.

### Exemplos de prompts e resultados

| Prompt utilizado | Resultado obtido |
|---|---|
| “Por que no model de `PalletMovement` é `belongsTo`?” | Foi esclarecido que cada linha de `pallet_movements` aponta para exatamente um pallet e uma movimentação; a cardinalidade de vários pallets fica nos models `Movement` e `Pallet`, via `HasMany`. |
| “O que é uma linha intermediária? É uma linha de uma terceira tabela?” | A IA explicou que cada linha de `pallet_movements` liga um pallet a uma movimentação e registra os dados próprios dessa associação, como quantidade e saldos. |
| “Por que `User` e `Movement` não é N:N?” | Foi explicado que `movements.user_id` identifica um único usuário por movimentação; assim, `User hasMany Movement` e `Movement belongsTo User`. |
| “Como acesso o ID do pallet no controller pelo `name`?” | Foi mostrado como `pallet_movements[0][pallet_id]` chega como `pallet_movements[0]['pallet_id']` e pode ser percorrido com `getParam('pallet_movements')` e `foreach`. |
| “Como o ID do backend aparece no HTML e volta no POST?” | Foi explicado que o `value` de cada `<option>` contém o ID; o navegador envia apenas o `value` selecionado junto ao `name` do campo. |
| “Como manter a transação usando a mesma conexão PDO?” | Foi identificado que os models precisam usar a mesma conexão em que a transação foi iniciada; a camada `Database` foi ajustada para compartilhar a conexão e oferecer `transaction()`. |

## Referências

- ELMASRI, Ramez; NAVATHE, Shamkant B. *Fundamentals of Database Systems*. 7. ed. Pearson, 2016.
- SILBERSCHATZ, Abraham; KORTH, Henry F.; SUDARSHAN, S. *Database System Concepts*. 7. ed. McGraw-Hill, 2019.
- FLANAGAN, David. *JavaScript: The Definitive Guide*. 7. ed. O'Reilly Media, 2020.
- [PHP — PDO transactions](https://www.php.net/manual/en/pdo.transactions.php).
- [MySQL 8.4 Reference Manual — InnoDB and transactions](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-model.html).

## Pull Request

Link do PR: a preencher quando o PR desta entrega for criado.
