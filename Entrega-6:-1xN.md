# Feature: Galeria de Fotos do Pallet (Relação 1xN)

## Descrição Geral

Esta entrega implementa o upload, visualização e remoção de fotos vinculadas a um Pallet,
estabelecendo uma relação **um-para-muitos (1xN)**: um Pallet pode ter várias fotos, e cada
foto pertence a exatamente um Pallet.

**Principais pontos da implementação:**

- **Modelagem**: nova tabela `pallet_sell_orders_photos`, com chave estrangeira `pallet_id`
  referenciando `pallets(id)` e `ON DELETE CASCADE` (apagar o pallet remove os registros de
  foto automaticamente no banco).
- **Relacionamento no ORM**: `Pallet::photos()` (HasMany) e `Photo::pallet()` (BelongsTo),
  usando o ActiveRecord do próprio framework do projeto.
- **Upload**: formulário com `enctype="multipart/form-data"`, validação de tipo de arquivo
  pelo MIME real (via `fileinfo`, não pela extensão do nome) e limite de tamanho (2MB).
- **Armazenamento**: arquivos salvos em `public/assets/uploads/pallets/{id}/`, com nome
  aleatório gerado no servidor (evita colisão e não expõe o nome original do arquivo).
- **Remoção**: exclui o arquivo físico e o registro no banco; ao excluir o pallet, todas as
  fotos (arquivo + registro) são removidas também.
- **Testes**: cobertura unitária (model `Photo`, validações do serviço de upload),
  integração (fluxo completo via HTTP: upload → visualização → remoção) e de acesso
  (rotas exigem autenticação).

## Uso de Inteligência artificial

Utilizei o **Claude Code** (Anthropic) como assistente de desenvolvimento ao longo desta
entrega, nas seguintes frentes:

- **Implementação da feature**: apoio na escrita do serviço `UploaderPhotos`, do model
  `Photo` e da relação `HasMany`/`BelongsTo` com `Pallet`, seguindo os padrões já existentes
  no framework do próprio projeto.
- **Escrita de testes**: criação dos testes unitários (`PhotoTest`, `UploaderPhotosTest`,
  `UploaderPhotosPersistenceTest`) e do teste de integração do fluxo completo de upload/
  visualização/remoção de fotos.
- **Depuração de CI**: diagnóstico de duas falhas reais no pipeline do GitHub Actions antes
  do push — (1) um bug pré-existente na validação de unicidade (`Lib\Validations`) que
  comparava valores de colunas `DECIMAL` em formatos diferentes, e (2) uma falha nos testes
  de integração causada por uma pasta de upload criada com dono `root` por um teste unitário,
  que depois bloqueava a escrita do processo `www-data` responsável pelo upload real. Para
  investigar essa segunda causa, a IA reproduziu o pipeline do zero (clone limpo, mesma ordem
  de passos do workflow) até isolar exatamente onde a permissão quebrava.


## Referências Bibliográficas

**Chave Estrangeira (FK) e Integridade Referencial**
> ELMASRI, Ramez; NAVATHE, Shamkant B. **Fundamentals of Database Systems**. 7ª ed. Pearson, 2015.
> — Capítulo "The Relational Data Model and Relational Database Constraints".

> SILBERSCHATZ, Abraham; KORTH, Henry F.; SUDARSHAN, S. **Database System Concepts**. 7ª ed. McGraw-Hill, 2019.
> — Capítulo sobre o modelo relacional em SQL, seção de integridade referencial (foreign key constraints).

**Ações referenciais (CASCADE / SET NULL / RESTRICT)**
> ELMASRI; NAVATHE, op. cit. — seção sobre "referential triggered actions" (SET NULL, CASCADE, RESTRICT).

> Oracle Corporation. **MySQL 8.4 Reference Manual** — seção "FOREIGN KEY Constraints". Disponível em: https://dev.mysql.com/doc/refman/8.4/en/create-table-foreign-keys.html

**multipart/form-data (enctype)**
> GOURLEY, David; TOTTY, Brian. **HTTP: The Definitive Guide**. O'Reilly, 2002.
> — Capítulo sobre entidades HTTP e tipos de conteúdo.

> WELLING, Luke; THOMSON, Laura. **PHP and MySQL Web Development**. 5ª ed. Addison-Wesley, 2016.
> — Capítulo sobre manipulação de formulários e upload de arquivos (`enctype="multipart/form-data"`, `$_FILES`).

**MIME Type**
> GOURLEY; TOTTY, op. cit. — capítulo sobre negociação de conteúdo e tipos MIME (`Content-Type`).

> KUROSE, James F.; ROSS, Keith W. **Computer Networking: A Top-Down Approach**. 8ª ed. Pearson, 2021.
> — Capítulo da camada de aplicação, seção sobre HTTP e o cabeçalho `Content-Type`.

**RFCs (normas técnicas, caso aceitas como referência)**
> IETF. RFC 7578 — *Returning Values from Forms: multipart/form-data*.
> IETF. RFC 2045/2046 — *Multipurpose Internet Mail Extensions (MIME)*.


## Video
- [acesse aqui](https://youtu.be/eo-BQ7GyUe8)

- [LINK DO PR](https://github.com/william-wv/ind-management/pull/11)
