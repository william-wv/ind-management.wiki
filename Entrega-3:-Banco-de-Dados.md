# Sobre o Modelo do Banco

O modelo do banco de dados é pensado e projetado para suprir as necessidades essenciais de uma empresa onde a principal funcionalidade é ter o controle total dos pallets da empresa. 

<img width="859" height="585" alt="image" src="https://github.com/user-attachments/assets/51eef5db-ff4e-45cc-8536-c7785617c3f8" />

[Link da modelagem](https://dbdiagram.io/d/6ab98cb45869425612aaa84c)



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



