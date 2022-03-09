# Atores

### Administrador do Projeto (Usuário que criou o projeto e procura interessados).

# Descrição

### A partir de um projeto criado pelo administrador, solicitações para participações aparecerão para que, o administrador, possa aceitar ou negar o interessado.

# Pré condição

### Projeto criado (aceitando participantes) e candidatura do interessado registrada.

# Pós condição

### Finalizção das escolhas e início de um planejamento de projeto

# Fluxo principal

Ação do ator| Ações do sistema
---------------------------          | ---------------------------
---------------------------          | (1.) Sistema mostra todos os candidatos pendentes, aceitos e negados.
(2.1) Aprova candidato pendente. | ---------------------------
---------------------------          | (3) Sistema altera estado do usuário para aprovado.
(4.) Ator inicia o projeto. | ---------------------------
---------------------------          | (5) Confirma a escolha.
(6.) Confirma inicio de projeto. | ---------------------------
---------------------------          | (7) Informa o candidato que ele foi aprovado.
(8.) Inicio do projeto. | ---------------------------



# Fluxo alternativo 1

(2.1) Administrador altera estado definido anteriormente.
Ação do ator| Ações do sistema
---------------------------          | ---------------------------
---------------------------          | (1.) Sistema mostra todos os candidatos pendentes, aceitos e negados.
(2.1) Ator aprova candidato Negado. | ---------------------------
---------------------------          | (3) Sistema altera estado do usuário de Negado para aprovado.
(4.) Ator inicia o projeto. | ---------------------------
---------------------------          | (5) Confirma a escolha.
(6.) Confirma inicio de projeto. | ---------------------------
---------------------------          | (7) Informa o candidato que ele foi aprovado.
(8.) Inicio do projeto. | ---------------------------

# Fluxo alternativo 2

(2.1) Administrador altera estado definido anteriormente.
Ação do ator| Ações do sistema
---------------------------          | ---------------------------
---------------------------          | (1.) Sistema mostra todos os candidatos pendentes, aceitos e negados.
(2.1) Ator Nega candidato Aprovado. | ---------------------------
---------------------------          | (3) Sistema altera estado do usuário de Aprovado para Negado.
(4.) Ator inicia o projeto. | ---------------------------
---------------------------          | (5) Confirma a escolha.
(6.) Confirma inicio de projeto. | ---------------------------
---------------------------          | (7) Informa o candidato que ele foi aprovado.
(8.) Inicio do projeto. | ---------------------------