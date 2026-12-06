# Sistema de administração em PHP

Sistema web de administração para o **Cantinho do Sabor**. Centraliza a gestão do negócio em um só painel: clientes, produtos, pedidos, compras, gastos, faturas e usuários, com acesso por login.

## O que o sistema faz

- **Clientes:** cadastro, consulta e edição de clientes (`clientes.php`, `novo_cliente.php`).
- **Produtos:** cadastro e gestão de produtos (`productos.php`).
- **Pedidos:** criação de novos pedidos (`novo_pedido.php`).
- **Compras:** registro e acompanhamento de compras (`compras.php`).
- **Gastos:** controle de gastos (`gastos.php`).
- **Faturas:** consulta e edição de faturas (`Inicio.php`, `editar_factura.php`).
- **Relatórios:** emissão de relatórios (`reporte.php`).
- **Usuários e perfil:** gestão de usuários e do perfil do usuário logado (`usuarios.php`, `perfil.php`).
- **Login:** acesso restrito por usuário e senha (`login.php`); as páginas internas exigem sessão ativa.

## Tecnologias

- PHP (o código de login exige PHP 5.3.7 ou superior)
- MySQL (scripts de banco incluídos: `Mysql.sql` e `127_0_0_1.sql`)
- Bootstrap 4 e Material Design Lite (interface)
- Font Awesome e jQuery

## Como executar

1. Prepare um ambiente PHP com MySQL (por exemplo, XAMPP/WAMP no Windows ou Apache + PHP + MySQL no Linux).
2. Importe o banco de dados a partir de `Mysql.sql` (ou `127_0_0_1.sql`) no MySQL.
3. Coloque os arquivos do projeto na pasta do servidor web (por exemplo, `htdocs` no XAMPP).
4. Abra o projeto no navegador. `index.php` redireciona para `Inicio.php`, que exige login.

> **Atenção:** o `login.php` referencia `config/db.php` (conexão com o banco) e `classes/Login.php` (classe de login), e o `head.php` referencia arquivos em `assets/`. Esses arquivos e pastas **não estão neste repositório** — é preciso fornecê-los, com os dados de conexão do seu MySQL, antes de executar o login.

## Estrutura do repositório

```
sistema-administracion-php/
├── index.php            # Redireciona para Inicio.php
├── Inicio.php           # Painel inicial (exige sessão de login)
├── login.php            # Tela e lógica de login
├── clientes.php         # Listagem de clientes
├── novo_cliente.php     # Cadastro de cliente
├── productos.php        # Gestão de produtos
├── novo_pedido.php      # Criação de pedidos
├── compras.php          # Gestão de compras
├── gastos.php           # Controle de gastos
├── editar_factura.php   # Edição de faturas
├── reporte.php          # Relatórios
├── usuarios.php         # Gestão de usuários
├── perfil.php           # Perfil do usuário logado
├── navbar.php           # Menu de navegação
├── head.php / footer.php# Cabeçalho e rodapé do painel
├── funciones.php        # Funções auxiliares de consulta
├── Mysql.sql            # Script do banco de dados
└── 127_0_0_1.sql        # Script alternativo do banco de dados
```

## Limitações

- O repositório é um retrato do projeto: alguns arquivos referenciados pelo código (`config/db.php`, `classes/Login.php`, `assets/`) não estão incluídos, conforme observado acima.
- Os scripts SQL são de 2016 (dump do phpMyAdmin, MySQL 5.6); revise a estrutura antes de importar em versões atuais do MySQL.
- Os textos da interface misturam português e espanhol, como estavam no projeto original.

---

*Eliecer Franco — Analista de Infraestrutura | DevOps e Automação com Python | Fundador STC FRANCO — https://github.com/STCFRANCO*
