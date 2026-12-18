# Projeto Quentinhas — Controle de Estoque

Sistema desktop para controle de estoque desenvolvido em projeto de extensão universitária, utilizando **Java (Swing)** e banco de dados **SQLite (JDBC)**.

## Funcionalidades

- **Autenticação e Permissões:** Login com diferenciação de acesso entre administrador (`Root`) e usuários padrão.
- **Gestão de Produtos:** Cadastro, consulta e atualização de quantidades em estoque via interface gráfica Swing.
- **Auditoria de Movimentações:** Registro e visualização de logs de entrada e saída no banco de dados.
- **Persistência Local:** Criação automática das tabelas `produtos`, `usuarios` e `logs` em SQLite (`estoque.db`).

## Tecnologias

- **Java** (Swing / AWT)
- **SQLite** com driver **JDBC**

## Estrutura Principal

- `EstoqueQuentinha/DBHelper.java` — Conexão e inicialização do schema SQLite
- `EstoqueQuentinha/EstoqueGUI.java` — Interface principal de gestão de estoque e visualização de logs
- `EstoqueQuentinha/LoginGUI.java` — Tela de autenticação
- `EstoqueQuentinha/GerenciadorUsuarios.java` — Regras de usuários e acesso
- `EstoqueQuentinha/Produto.java` & `LogEntrada.java` — Modelos de domínio
