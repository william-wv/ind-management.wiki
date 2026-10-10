# Banco de dados — ind-management

Modelo de banco para controle de estoque de pallets: cadastro, entradas, saídas, inventário, histórico auditável e alerta de escassez.

<img width="1039" height="822" alt="image" src="https://github.com/user-attachments/assets/a0d89574-bf6e-4d53-b22f-df44be7da0cc" />

[Link da modelagem](https://dbdiagram.io/d/69e191e68089629684bb16f6)

## 1. Arquivos

| Arquivo | Uso |
|---|---|
| `database/schema.dbml` | Fonte do diagrama (dbdiagram.io) |
| `database/schema.sql` | DDL MySQL usado por `./run db:reset` e `Database::migrate()` |

## 2. Padronização

- Tabelas em inglês, plural e `snake_case`.
- PK `id INT AUTO_INCREMENT` em todas as tabelas.
- FKs no formato `<entidade>_id` (`user_id`, `movement_id`, `pallet_id`, `pallet_movement_id`).
- Prefixos: `uq_` (único), `idx_` (índice), `fk_` (chave estrangeira), `ck_` (CHECK).
- Saldo do pallet em `pallets.amount`; variação de cada movimentação em `pallet_movements.quantity`.

| FK | ON DELETE | Motivo |
|---|---|---|
| `movements.user_id → users` | RESTRICT | Preserva o histórico do usuário |
| `pallet_movements.movement_id → movements` | RESTRICT | Movimentação é imutável |
| `pallet_movements.pallet_id → pallets` | RESTRICT | Preserva o histórico do pallet |
| `pallet_movement_photos.pallet_movement_id → pallet_movements` | CASCADE | Foto não existe sem a movimentação |

## 3. Regras de negócio

### 3.1 Movimentações

| Tipo | Efeito no saldo | `quantity` | Validação |
|---|---|---|---|
| `inbound` | `amount + quantity` | Unidades recebidas | `>= 1` |
| `outbound` | `amount - quantity` | Unidades retiradas | `>= 1` e `<= amount` |
| `inventory` | `amount = contado` | `ABS(contado - antes)` | contado `>= 0` |

- Toda linha grava `quantity_before` e `quantity_after`.
- Movimentações são imutáveis: erro de lançamento se corrige com nova movimentação (estorno).

### 3.2 Transação

Cada operação (inclusive um lote com vários pallets) é uma única transação: 1 `movements` + N `pallet_movements` + N `UPDATE` em `pallets`. Se qualquer linha falhar, acontece `ROLLBACK` de tudo.

```sql
START TRANSACTION;
INSERT INTO movements (type, user_id, observation) VALUES (...);
SELECT amount FROM pallets WHERE id = :pallet_id FOR UPDATE;   -- trava a linha
UPDATE pallets SET amount = amount - :qty
 WHERE id = :pallet_id AND amount >= :qty;                     -- 0 linhas = saldo insuficiente
INSERT INTO pallet_movements (...) VALUES (...);
COMMIT;
```

- Os pallets são processados em ordem crescente de `id`, para evitar deadlock.
- No cadastro de pallet, ele é criado com `amount = 0` e em seguida recebe uma entrada `inbound` com a quantidade inicial, na mesma transação.

### 3.3 Alerta de escassez

- Limiar definido por pallet em `minimum_amount`, configurado pelo `admin`.
- O alerta é calculado, sem tabela nem flag própria:

```sql
SELECT id, item, location, amount, minimum_amount
  FROM pallets WHERE amount <= minimum_amount
 ORDER BY amount - minimum_amount;
```

- Uma saída ou inventário que deixe o pallet abaixo do limiar avisa o operador na própria resposta.

### 3.4 Duplicidade

- Pallet único por `item + width + length` (`uq_pallets_format`). Se o formato já existe, o fluxo vira entrada em vez de novo cadastro.
- `location` não faz parte da identidade: é o local atual do pallet.
- Medidas em `DECIMAL(8,2)` para permitir comparação exata.
- A comparação de `item` ignora maiúsculas e acentos (collation `utf8mb4_0900_ai_ci`).

### 3.5 Auditoria e exclusão

Cada `pallet_movements` registra quem (`user_id`), quando (`created_at`), o quê (`type`), o saldo antes e depois e a observação.

| Entidade | Pode excluir? |
|---|---|
| `users`, `pallets` | Só se não tiverem movimentações |
| `movements`, `pallet_movements` | Não |
| `pallet_movement_photos` | Sim (só `admin`) |

### 3.6 Autenticação e perfis

- `email` único; senha salva somente como hash (`password_hash` / `password_verify`).

| Operação | admin | basic |
|---|:-:|:-:|
| Consultar pallets, movimentações e alertas | ✔ | ✔ |
| Registrar entrada, saída e inventário | ✔ | ✔ |
| Cadastrar/editar pallet | ✔ | — |
| Gerenciar usuários | ✔ | — |
| Editar o próprio perfil | ✔ | ✔ |

### 3.7 Fotos (1:N)

- Várias fotos por `pallet_movements`, do tipo `order` (pedido) ou `pallet`.
- Formatos jpg, png e webp, até 5 MB, com MIME verificado no servidor.
- O nome do arquivo é gerado pelo servidor e salvo em `uploads/pallet_movement_photos/{id}/`.

### 3.8 Lote com Ajax (N:N)

1. O operador adiciona pallets à lista usando autocomplete (`GET /pallets/search?q=`). Nada é gravado ainda.
2. Ao confirmar, um único `POST` com `{type, observation, lines: [{pallet_id, quantity, location}]}` executa a transação da seção 3.2.
3. Retorna `movement_id` em caso de sucesso, ou a linha e o motivo do erro, sem gravar nada.

## 4. Mapeamento de campos

A1 = cadastro · A2 = entrada · A3 = saída

| Formulário | Campo | Controle | Coluna | Obrig. | Validação | Diag. |
|---|---|---|---|:-:|---|---|
| Login | E-mail | `email` | `users.email` | ✔ | Formato válido | Auth |
| Login | Senha | `password` | `users.encrypted_password` | ✔ | `password_verify` | Auth |
| Usuário | Nome | `text` | `users.name` | ✔ | 1–255 | CRUD |
| Usuário | E-mail | `email` | `users.email` | ✔ | Único | CRUD |
| Usuário | Senha / confirmação | `password` | `users.encrypted_password` | ✔ | Mín. 6; iguais | CRUD |
| Usuário | Perfil | `select` | `users.role` | ✔ | `admin`/`basic` | CRUD |
| Usuário | Avatar | `file` | `users.avatar_name` | — | Imagem | CRUD |
| Pallet | Item | `text` | `pallets.item` | ✔ | 1–100; formato único | A1 |
| Pallet | Largura / Comprimento (m) | `number step=0.01` | `pallets.width`, `length` | ✔ | `> 0` | A1 |
| Pallet | Local | `text` | `pallets.location` | ✔ | 1–100 | A1, A2 |
| Pallet | Qtd. inicial | `number min=0` | `pallets.amount` (via entrada) | ✔ | `>= 0` | A1 |
| Pallet | Estoque mínimo | `number min=0` | `pallets.minimum_amount` | ✔ | `>= 0` | A1, A3 |
| Entrada/Saída | Pallet | autocomplete + `hidden` | `pallet_movements.pallet_id` | ✔ | Existe; sem repetir no lote | A2, A3 |
| Entrada | Quantidade | `number min=1` | `pallet_movements.quantity` | ✔ | `>= 1` | A2 |
| Saída | Quantidade | `number min=1 max=saldo` | `pallet_movements.quantity` | ✔ | `1..amount` | A3 |
| Entrada/Saída | Observação | `textarea` | `movements.observation` | — | Até 500 | A2, A3 |
| Inventário | Qtd. contada | `number min=0` | `pallet_movements.quantity_after` | ✔ | `>= 0` | — |
| Foto | Arquivos | `file multiple` | `pallet_movement_photos.*` | — | jpg/png/webp, 5 MB | A2, A3 |
| Foto | Tipo | `select` | `pallet_movement_photos.type` | ✔ | `order`/`pallet` | A2, A3 |

Preenchidos pelo sistema: `movements.user_id` (sessão), `*.created_at` (`CURRENT_TIMESTAMP`), `movement_id`, `quantity_before` e `quantity_after` (calculados na transação).

---

### Vídeos

- [Miguel](https://youtu.be/uHLL1Oq_KBo)
- [William](https://youtu.be/t7boF9jUPhI)

### Uso de IA

Usamos IA para tirar dúvidas sobre o relacionamento N:N, principalmente por que não unir `movements` e `pallet_movements` numa tabela só.

**Prompt:** "explique por que não juntar movement e pallet_movement em uma tabela só"

**Resumo da resposta:** como uma movimentação pode ter vários pallets, uma tabela única repetiria o cabeçalho (usuário, tipo, data, observação) em cada linha. Isso gera redundância e risco de inconsistência, e separar as tabelas segue a normalização.