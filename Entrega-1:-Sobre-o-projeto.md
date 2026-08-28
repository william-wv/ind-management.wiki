#  Tema, Descrição do Sistema, Requisitos Funcionais e Não Funcionais.

### 1. O tema do sistema:
O setor de embalagens da empresa **Papers EW** sente a necessidade de um melhor controle do fluxo de entrada e saida dos seus palets assim como o gerenciamento completo de seu estoque.
A idéia é eliminar o uso das **planilhas** facilitando a usabilidade e o controle desses materiais por meio de um sistema confiável de fácil acesso e com o rastreio de qualquer tipo de movimentação.

### 2. Descrição do Sistema:
O **Ind-management** é composto por diversas funcionalidades que impactam no dia a dia do colaborador onde o mesmo poderá: 

1. Cadastro de pallet;
2. Alteração de dados dos pallet;
3. Auditoria dos pallet;
4. Notificação de escassez dos itens;

A aplicação nada mais é que um gerenciador de estoque que controla os itens, salva as movimentações, e avisa quando os itens estão escassos.

### 3. Impacto Esperado:
Com a implementação do Ind-management, espera-se eliminar o uso de planilhas manuais, substituindo-as por uma base de dados centralizada e confiável. Isso deve reduzir erros de digitação, diminuir a inconsistência de dados entre os setores e agilizar o controle de entrada e saída dos pallets. Além dite asso, a rastreabilidade das movimentações e as notificações de escassez permitem uma gestão de estoque mais ágil e preventiva, aumentando a confiabilidade das informações usadas nas decisões operacionais do setor de embalagens.

### 4. Requisitos Funcionais:
1. RF01: A aplicação deve permitir o cadastro de usuários por meio de nome, email e senha;
2. RF02: A aplicação deve permitir o cadastro de pallets, por meio do item, largura, comprimento e quantidade;
3. RF03: A aplicação deve registrar mostrar um histórico de todas as movimentações de entrada e saida de pallets, contendo data da movimentação, quem movimentou, oque foi movimentado, e quantidade;
4. RF04: A aplicação deve apresentar estatisticas sobre o estoque como quantidade total, formats de pallet mais utilizados no mês ....
5. RF05: A aplicação deve notificar quando o os itens do estoque estiverem escassos ajudando a prevenir a falta de materiais no estoque.
6. RF06: A aplicação deve realizar a integração dos itens no sistema, com a quatidade respectiva e deve registrar consumo quando aqueles itens forem utilizados pelo setor;
7. RF07: A aplicação deve permitir que os usuários pesquisem determinados pallets, pelo item ou por seus formatos.(comprimento, largura).
8. RF08: O sistema deve realizar autenticação com base nos dados de login do usuário, não permitindo a entrada de usuários não cadastrados;

### 5. Requisitos Não Funcionais.

1. RNF01: A senha do usuário deve ser armazenada em forma de hash;
2. RNF02: O sistema deve ser baseado no padrão de arquitetura MVC orientado a objetos; 
3. RNF03: O sistema deve fazer tratamento de erros, informando o usuário e evitando a queda da aplicação;
4. RNF04: A aplicação deve ser responsiva de forma que se adpte a diferentes tamanhos de tela;
5. RNF05: Somente usuários administradores podem cadastrar pallets e usuarios no sistema;

### 6 Requisitos Técnicos.

  









