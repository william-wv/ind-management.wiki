#  Tema, Descrição do Sistema, Requisitos Funcionais e Não Funcionais.

### 1. O tema do sistema:
O setor de embalagens da empresa **Papers EW** sente a necessidade de um melhor controle do fluxo de entrada e saida dos seus palets assim como o gerenciamento completo de seu estoque.
A idéia é eliminar o uso das **planilhas**, que não fazem validação de acesso, não tem histórico de alteração, e facilita a duplicidade de dados.  A aplicação contribuirá na usabilidade e o controle desses materiais por meio de um sistema confiável de fácil acesso e com o rastreio de qualquer tipo de movimentação.

### 2. Descrição do Sistema:
O **Ind-management** é composto por diversas funcionalidades que impactam no dia a dia do colaborador onde o mesmo poderá: 

1. Cadastro de pallet;
2. Alteração de dados dos pallet;
3. Auditoria dos pallet;
4. Notificação de escassez dos itens;

A aplicação nada mais é que um gerenciador de estoque que controla os itens, salva as movimentações, e avisa quando os itens estão escassos.

### 3. Impacto Esperado:
Com a implementação do Ind-management, espera-se eliminar o uso de planilhas manuais, substituindo-as por um sistema web de interface amigavel e com rastreamento de todas as movimentações possiveis. Isso deve reduzir erros de digitação, diminuir a inconsistência de dados entre os setores e agilizar o controle de entrada e saída dos pallets. Além dite asso, a rastreabilidade das movimentações e as notificações de escassez permitem uma gestão de estoque mais ágil e preventiva, aumentando a confiabilidade das informações usadas nas decisões operacionais do setor de embalagens.

### 4. Requisitos Funcionais:
1. RF01: A aplicação deve permitir o cadastro de usuários por meio de nome, email e senha;
2. RF02: A aplicação deve permitir o cadastro de pallets, por meio do item, largura, comprimento e quantidade zerada (inserindo apenas o pallet no sistema sem quantidade, criando para que fique visivel no sistema);
3. RF03: A aplicação deve registrar mostrar um histórico de todas as movimentações de entrada e saida de pallets, contendo data da movimentação, quem movimentou, oque foi movimentado, e quantidade;
4. RF04: A aplicação deve apresentar estatisticas sobre o estoque como quantidade total, formatos de pallet mais utilizados no mês ....
5. RF05: A aplicação deve notificar quando o os itens do estoque estiverem em uma quantidade X, ajudando a prevenir a falta de materiais no estoque (a quantidade ainda a será definida).
6. RF06: A aplicação deve realizar a integração dos itens no sistema, com a quatidade respectiva e deve registrar consumo quando aqueles itens forem utilizados pelo setor (aqui o pallet ja existe no sistema e o colaborador vai editar a quantidade atual, somando o valor atual ou subtraindo);
7. RF07: A aplicação deve permitir que os usuários pesquisem determinados pallets, pelo item ou por seus formatos.(comprimento, largura).
8. RF08: O sistema deve realizar autenticação com base no email e senha do usuário, não permitindo a entrada de usuários não cadastrados;

### 5. Requisitos Não Funcionais.

1. RNF01: A senha do usuário deve ser armazenada em forma de hash;
2. RNF02: O sistema deve ser baseado no padrão de arquitetura MVC orientado a objetos; 
3. RNF03: O sistema deve fazer tratamento de erros no login em caso de queda do servidor ou falha na conexão do usuário, congelando o botão de acesso, e informando o usuário com uma mensagem na tela;
4. RNF04: A aplicação deve ser responsiva de forma que se adpte a tablets, smartphones e desktops;
5. RNF05: Somente usuários administradores podem cadastrar pallets e usuarios no sistema,é uma medida de segurança para restringir e centralizar a criação  dos itens e usuários;

### 6 Requisitos Técnicos.

Linguagem: PHP;

### Equipe de Desenvolvimento

**Integrantes:**

1. Miguel Eduardo da Silva Michalczyszyn
2. William W.

Video: https://youtube.com/watch?v=4G_WGa704kg&is=59JImICZSBX4nlCx
  









