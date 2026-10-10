# Banco de dados — ind-management

O modelo do banco de dados é pensado e projetado para suprir as necessidades essenciais de uma empresa onde a principal funcionalidade é ter o controle total dos pallets da empresa. 

<img width="1039" height="822" alt="image" src="https://github.com/user-attachments/assets/a0d89574-bf6e-4d53-b22f-df44be7da0cc" />

[Link da modelagem](https://dbdiagram.io/d/69e191e68089629684bb16f6)

## 1. Arquivos

| Arquivo | Uso |
|---|---|
| `database/schema.dbml` | Modelo para o dbdiagram.io (diagrama da Wiki). Fonte do desenho. |
| `database/schema.sql` | DDL MySQL executado por `./run db:reset` e `Database::migrate()`. Deve refletir o `.dbml`. |

## 2. Padronização

- Tabelas em inglês, plural, `snake_case`: `users`, `pallets`, `movements`, `pallet_movements`, `pallet_movement_photos`.
- Chave primária `id INT AUTO_INCREMENT` em todas.
- Chave estrangeira: `<entidade_singular>_id` (`user_id`, `movement_id`, `pallet_id`, `pallet_movement_id`). Substitui `id_user`, `id_movement`, `id_pallet`.
- `counter` não existe mais; o saldo é `pallets.amount` e a variação de cada linha é `pallet_movements.quantity`.
- `pallets.local` virou `pallets.location` (inglês, evita palavra reservada em outros SGBDs).
- Índices: `uq_*` (únicos), `idx_*` (consulta), `fk_*` (chaves), `ck_*` (CHECK).
- Datas: `TIMESTAMP DEFAULT CURRENT_TIMESTAMP`.

### Ações referenciais

| FK | ON DELETE | Motivo |
|---|---|---|
| `movements.user_id → users` | RESTRICT | Usuário com histórico não pode ser excluído. |
| `pallet_movements.movement_id → movements` | RESTRICT | Movimentação com pallets vinculados não pode ser excluída. |
| `pallet_movements.pallet_id → pallets` | RESTRICT | Pallet com histórico não pode ser excluído. |
| `pallet_movement_photos.pallet_movement_id → pallet_movements` | CASCADE | Foto não existe sem a linha da movimentação. |

## 3. Regras de negócio

### 3.1 Tipos de movimentação (`movements.type`)

| Valor | Efeito em `pallets.amount` | `pallet_movements.quantity` | Validação |
|---|---|---|---|
| `inbound` (entrada) | `amount = amount + quantity` | Unidades recebidas | `quantity >= 1` |
| `outbound` (saída) | `amount = amount - quantity` | Unidades retiradas | `1 <= quantity <= amount` |
| `inventory` (inventário) | `amount = valor contado` | `ABS(contado - quantity_before)` | contado `>= 0` |

Em toda linha: `quantity_before` = saldo antes, `quantity_after` = saldo depois. `quantity_after >= 0` é garantido por `CHECK` no banco e `pallets.amount >= 0` também.

Transições: não há máquina de estados. Cada movimentação é um evento independente e imutável; erro de lançamento se corrige com uma nova movimentação (estorno), nunca editando a anterior.

### 3.2 Transação e atualização atômica do estoque

Uma operação (um formulário ou um lote Ajax com vários pallets) é **uma transação**: um registro em `movements`, N registros em `pallet_movements`, N atualizações em `pallets`. Se qualquer linha falhar, tudo sofre `ROLLBACK`.

```sql
START TRANSACTION;

INSERT INTO movements (type, user_id, observation)
VALUES ('outbound', :user_id, :observation);          -- movement_id = lastInsertId()

-- Para cada linha do lote, em ordem crescente de pallet_id (evita deadlock):
SELECT amount INTO @before
  FROM pallets WHERE id = :pallet_id FOR UPDATE;               -- trava a linha

UPDATE pallets SET amount = amount - :quantity               -- saída
 WHERE id = :pallet_id AND amount >= :quantity;                -- 0 linhas afetadas => ROLLBACK ("saldo insuficiente")

INSERT INTO pallet_movements
  (movement_id, pallet_id, quantity, quantity_before, quantity_after)
VALUES (:movement_id, :pallet_id, :quantity, @before, @before - :quantity);

COMMIT;
```

- **Entrada:** `amount = amount + :quantity`. Se o operador editou o local, o mesmo `UPDATE` grava `location = :new_location`.
- **Inventário:** `amount = :counted`; `quantity = ABS(:counted - @before)`.
- **Cadastro de pallet (Atividade 1):** `INSERT INTO pallets` com `amount = 0`, e em seguida uma entrada `inbound` com a quantidade inicial na mesma transação (`quantity_before = 0`).
- Validações de entrada (quantidade inválida, pallet inexistente) ocorrem na aplicação **antes** de abrir a transação; o `WHERE amount >= :quantity` e os `CHECK` são a barreira final contra concorrência.

### 3.3 Alerta de escassez (RF05)

- Limiar por pallet: `pallets.minimum_amount` (padrão 0 = avisa quando zera). Quem define é o `admin` no cadastro/edição do pallet.
- Não há tabela nem flag de alerta. O estado "em escassez" é **calculado** a partir do saldo, então nunca fica desatualizado e não há histórico a manter.
- Notificação in-app: o layout executa a consulta abaixo a cada página e exibe o aviso com a lista de pallets.

  ```sql
  SELECT id, item, location, amount, minimum_amount
    FROM pallets
   WHERE amount <= minimum_amount
   ORDER BY amount - minimum_amount;
  ```
- Ao registrar uma saída ou inventário que deixe o pallet em escassez, a resposta da própria operação já informa o pallet (compara `quantity_after` com `minimum_amount`), para o operador ver o aviso na hora.
- Quando uma entrada eleva o saldo acima do limiar, o pallet some da consulta sozinho.

### 3.4 Duplicidade de pallets

- **Mesmo pallet = mesmo `item` + `width` + `length`.** Garantido por `UNIQUE uq_pallets_format`. A pergunta "o formato já existe?" da Atividade 1 vira uma busca por essa tripla; se existir, o fluxo segue para entrada em vez de novo cadastro.
- **`location` não faz parte da identidade.** É o local atual; muda por movimentação. O mesmo formato em dois locais físicos é um único registro com o saldo somado.
- `width`/`length` são `DECIMAL(8,2)` (metros), não `FLOAT`, porque a unicidade exige comparação exata.
- A comparação de `item` ignora maiúsculas/minúsculas e acentos (collation padrão `utf8mb4_0900_ai_ci`): "Madeira" e "madeira" colidem.

### 3.5 Auditoria (RF03)

Cada linha de `pallet_movements` registra: quem fez (`movements.user_id`), quando (`created_at`), a operação (`movements.type`), a origem da alteração (a movimentação `movement_id` e o usuário que a lançou), o valor anterior e posterior do saldo (`quantity_before`, `quantity_after`) e a observação (`movements.observation`).

Movimentações são **somente inseridas e consultadas**: não existe tela nem rota de edição ou exclusão. Erro de lançamento se corrige com uma nova movimentação.

### 3.6 Exclusão

Usuário e pallet **não podem ser excluídos depois de terem movimentações**: as chaves estrangeiras são `ON DELETE RESTRICT`, então o banco recusa a exclusão e o histórico fica preservado.

| Entidade | Pode excluir? |
|---|---|
| `users` | Só sem movimentações |
| `pallets` | Só sem movimentações |
| `movements`, `pallet_movements` | Não |
| `pallet_movement_photos` | Sim (a foto e o arquivo em disco) |

### 3.7 Autenticação e autorização

- `users.email` é `UNIQUE` (`uq_users_email`) e validado na aplicação (`Validations::uniqueness`).
- `users.encrypted_password` guarda **somente o hash** gerado por `password_hash($senha, PASSWORD_DEFAULT)` (bcrypt hoje; o PHP migra o algoritmo padrão no futuro). `VARCHAR(255)` comporta bcrypt e argon2id. Verificação com `password_verify`; a senha em texto nunca é gravada nem registrada em log.
- Autorização por perfil (`users.role`): proposta abaixo.

| Operação | `admin` | `basic` |
|---|:-:|:-:|
| Consultar pallets e movimentações; ver o aviso de escassez | ✔ | ✔ |
| Registrar entrada, saída e inventário | ✔ | ✔ |
| Cadastrar/editar pallet (inclui `minimum_amount`) | ✔ | — |
| CRUD de usuários e alteração de `role` | ✔ | — |
| Editar o próprio perfil e avatar | ✔ | ✔ |

- Recuperação de acesso: fora do escopo do esquema atual. Se for exigida, acrescenta-se a tabela `password_resets (user_id, token_hash, expires_at, used_at)`.

### 3.8 Galeria de fotos (1:N)

Uma linha de `pallet_movements` tem várias fotos em `pallet_movement_photos`.

- **Formulário:** `<form enctype="multipart/form-data">` com `<input type="file" name="photos[]" accept="image/jpeg,image/png,image/webp" multiple>` e `<select name="photo_type">` (`order` = foto do pedido, `pallet` = foto do pallet).
- **Validação:** extensão `jpg`, `jpeg`, `png`, `webp`; MIME real conferido no servidor; tamanho `<= 5 MB` por arquivo (o PHP está em 40 MB, o limite da aplicação é menor).
- **Armazenamento:** nome gerado pelo servidor (nunca o nome enviado), em `public/assets/uploads/pallet_movement_photos/{id}/`. `url` guarda o caminho relativo; `original_name`, `mime_type` e `size_bytes` guardam os metadados.
- **Consulta:** `SELECT * FROM pallet_movement_photos WHERE pallet_movement_id = :id ORDER BY created_at`.
- **Remoção:** `DELETE` da linha e `unlink` do arquivo; só `admin`.

### 3.9 Relação N:N com Ajax

`pallet_movements` liga várias movimentações a vários pallets, com `UNIQUE (movement_id, pallet_id)` (o mesmo pallet aparece uma vez por movimentação). No formulário de lote:

1. O operador escolhe o pallet (autocomplete via `GET /pallets/search?q=`), informa a quantidade e o local, e a linha entra numa lista no navegador (nenhum dado é gravado ainda).
2. Ao confirmar, um único `POST` com JSON `{type, observation, lines: [{pallet_id, quantity, location}]}` abre a transação da seção 3.2.
3. Resposta de sucesso devolve `movement_id`; erro devolve a linha e o motivo (saldo insuficiente, linha duplicada) e nada é gravado.

## 4. Mapeamento de campos

Diagramas: **A1** = Atividade 1 (cadastro e verificação de formato), **A2** = Atividade 2 (entrada), **A3** = Atividade 3 (saída). Obrigatório: ✔ sim, — não.

| Formulário | Campo | Controle HTML | Tabela.coluna | Tipo | Obrig. | Validação | Diagrama |
|---|---|---|---|---|:-:|---|---|
| Login | E-mail | `input type=email` | `users.email` | VARCHAR(255) | ✔ | Formato de e-mail; usuário existente | Autenticação |
| Login | Senha | `input type=password` | `users.encrypted_password` (compara hash) | VARCHAR(255) | ✔ | `password_verify` | Autenticação |
| Usuário | Nome | `input type=text` | `users.name` | VARCHAR(255) | ✔ | 1–255 caracteres | CRUD |
| Usuário | E-mail | `input type=email` | `users.email` | VARCHAR(255) UNIQUE | ✔ | Formato; único | CRUD |
| Usuário | Senha | `input type=password` | `users.encrypted_password` | VARCHAR(255) (hash) | ✔ na criação | Gravada com `password_hash`; mínimo sugerido de 6 caracteres | CRUD |
| Usuário | Confirmação de senha | `input type=password` | — (não persiste) | — | ✔ na criação | Igual à senha (`Validations::passwordConfirmation`) | CRUD |
| Usuário | Perfil | `select` | `users.role` | ENUM(`admin`,`basic`) | ✔ | Valor do ENUM; padrão `basic` | CRUD |
| Usuário | Avatar | `input type=file` | `users.avatar_name` | VARCHAR(65) | — | Extensão de imagem; tamanho máx. | CRUD |
| Pallet | Item | `input type=text` | `pallets.item` | VARCHAR(100) | ✔ | 1–100 caracteres; tripla única (3.4) | A1 |
| Pallet | Largura (m) | `input type=number step=0.01 min=0.01` | `pallets.width` | DECIMAL(8,2) | ✔ | `> 0` | A1 |
| Pallet | Comprimento (m) | `input type=number step=0.01 min=0.01` | `pallets.length` | DECIMAL(8,2) | ✔ | `> 0` | A1 |
| Pallet | Local | `input type=text` | `pallets.location` | VARCHAR(100) | ✔ | 1–100 caracteres | A1, A2 |
| Pallet | Quantidade inicial | `input type=number step=1 min=0` | `pallets.amount` (via entrada inicial) | INT | ✔ | Inteiro `>= 0` | A1 |
| Pallet | Estoque mínimo | `input type=number step=1 min=0` | `pallets.minimum_amount` | INT | ✔ (padrão 0) | Inteiro `>= 0` | A1, A3 |
| Entrada | Pallet | `input type=text` + `input type=hidden` (autocomplete Ajax) | `pallet_movements.pallet_id` | INT FK | ✔ | Existe; sem repetição no lote | A2 |
| Entrada | Quantidade | `input type=number step=1 min=1` | `pallet_movements.quantity` | INT | ✔ | Inteiro `>= 1` | A2 |
| Entrada | Local | `input type=text` (preenchido com o local atual) | `pallets.location` | VARCHAR(100) | ✔ | 1–100 caracteres | A2 |
| Entrada | Observação | `textarea maxlength=500` | `movements.observation` | VARCHAR(500) | — | Até 500 caracteres | A2 |
| Saída | Pallet | `input type=text` + `input type=hidden` (autocomplete Ajax) | `pallet_movements.pallet_id` | INT FK | ✔ | Existe | A3 |
| Saída | Quantidade | `input type=number step=1 min=1 max=<saldo>` | `pallet_movements.quantity` | INT | ✔ | Inteiro `>= 1` e `<= amount` (revalidado no banco) | A3 |
| Saída | Observação | `textarea maxlength=500` | `movements.observation` | VARCHAR(500) | — | Até 500 caracteres | A3 |
| Inventário | Quantidade contada | `input type=number step=1 min=0` | `pallet_movements.quantity_after` | INT | ✔ | Inteiro `>= 0` | — |
| Movimentação | Tipo | `input type=hidden` / `select` | `movements.type` | ENUM(`inbound`,`outbound`,`inventory`) | ✔ | Valor do ENUM | A1, A2, A3 |
| Foto | Arquivo(s) | `input type=file multiple accept=image/*` | `pallet_movement_photos.url`, `original_name`, `mime_type`, `size_bytes` | VARCHAR(255), VARCHAR(255), VARCHAR(100), INT | — | jpg/jpeg/png/webp; `<= 5 MB`; MIME verificado | A2, A3 |
| Foto | Tipo da foto | `select` | `pallet_movement_photos.type` | ENUM(`order`,`pallet`) | ✔ por foto | Valor do ENUM | A2, A3 |

Campos preenchidos pelo sistema (sem controle no formulário):

| Tabela.coluna | Tipo | Origem | Diagrama |
|---|---|---|---|
| `movements.user_id` | INT FK | Usuário da sessão | A1, A2, A3 |
| `movements.created_at`, `pallet_movements.created_at`, `pallet_movement_photos.created_at` | TIMESTAMP | `CURRENT_TIMESTAMP` | A1, A2, A3 |
| `pallet_movements.movement_id` | INT FK | Movimentação da transação | A1, A2, A3 |
| `pallet_movements.quantity_before`, `quantity_after` | INT | Lidos com `FOR UPDATE` e calculados na transação | A1, A2, A3 |

---

### Link do Vídeo

[Miguel](https://youtu.be/uHLL1Oq_KBo)
[WIlliam](https://youtu.be/t7boF9jUPhI)

### Uso de Inteligência Artificial

Nessa etapa foi utilizado ia para tirar dúvidas sobre o relacionamento N para N do projeto e porque não seria melhor juntar tudo em uma unica tabela. 

**Exemplo de prompt e resposta** (isso já no contexto)

- agora explique pq nao juntar movement e pallet movement em uma tabela só?

-Essa é uma excelente pergunta e vai direto ao coração das Regras de Normalização de bancos de dados!

Juntar movements e pallet_movements em uma única tabela só faria sentido se cada movimentação tivesse sempre um único pallet.

Porém, como a sua regra de negócio permite múltiplos pallets por movimentação, juntar as duas tabelas traz 3 grandes problemas estruturais:

1. Repetição e Duplicação Desnecessária de Dados (Redundância)
Se juntássemos tudo em uma tabela única chamada movements, para registrar a entrada de 3 pallets diferentes em uma mesma operação (Carga #101), teríamos que repetir todos os dados do cabeçalho várias vezes:

Repare como o nome do usuário (João), o tipo (Entrada) e a data_hora se repetem em todas as linhas. Em um sistema real com milhares de movimentações diárias, isso gera um desperdício enorme de memória e espaço de armazenamento.



