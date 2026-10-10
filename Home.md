# Ind-management

Sistema web de gestão de estoque de pallets, desenvolvido para o setor de embalagens da **Papers EW**. Ele substitui o controle em planilhas por um registro centralizado de entradas, saídas e inventários, com histórico completo de quem alterou o quê.

> Projeto acadêmico · Sistemas para Internet · UTFPR Guarapuava · 2026

---

## O problema

Hoje o estoque de pallets é controlado em planilhas. Isso leva a:

- saldo desatualizado ou divergente da realidade;
- nenhum registro de quem fez cada alteração;
- falta de aviso quando um pallet está acabando.

## A solução

| Funcionalidade | O que faz |
|---|---|
| **Cadastro de pallets** | Registra item, medidas, local e estoque mínimo, sem formatos duplicados |
| **Entrada e saída** | Movimenta um ou vários pallets por operação, com validação de saldo |
| **Inventário** | Ajusta o saldo para o valor contado fisicamente |
| **Alerta de escassez** | Avisa quando o saldo chega ao mínimo definido |
| **Auditoria** | Guarda usuário, data, saldo anterior e posterior de cada movimentação |
| **Fotos** | Anexa fotos do pedido e do pallet a cada movimentação |
| **Perfis de acesso** | `admin` gerencia cadastros e usuários; `basic` registra movimentações |

## Tecnologias

| Camada | Tecnologia |
|---|---|
| Back-end | PHP orientado a objetos, arquitetura MVC |
| Banco de dados | MySQL |
| Front-end | HTML, CSS, JavaScript (Ajax) |
| Modelagem | dbdiagram.io (DBML), UML |

## Documentação

| Entrega | Conteúdo |
|---|---|
| [1. Sobre o projeto](Entrega-1%3A-Sobre-o-projeto) | Contexto, requisitos funcionais e não funcionais |
| [2. Diagramas](Entrega-2%3A-Diagramas) | Diagramas de atividades dos fluxos principais |
| [3. Banco de Dados](Entrega-3%3A-Banco-de-Dados) | Modelagem, regras de negócio e mapeamento de campos |

## Equipe

| Nome | GitHub |
|---|---|
| William Wendling Veiga | [william-wv](https://github.com/william-wv) |
| Miguel Eduardo da Silva Michalczyszyn | [migueleduh](https://github.com/migueleduh) |

Mais detalhes em [Mantenedores](Mantenedores.md).