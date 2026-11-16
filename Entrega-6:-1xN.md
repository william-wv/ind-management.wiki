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



## Link para o Pull Request


[LINK DO PR] — 
