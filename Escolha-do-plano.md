
# Atores

### Usuário (Pessoa com interesse ou administrador de projeto)

# Descrição

### Um usuário que está se cadastrando ou está trocando de plano dentro do sistema.

# Pré condição

### Já ser um usuário cadastrado, ou ter terminado o cadastro do usuário.

# Pós condição

### Usuário com pagamento validado

# Fluxo principal

Ação do ator| Ações do sistema
---------------------------          | ---------------------------
---------------------------          | (1.) Sistema mostra as opções de plano.
(2.)Usuário escolhe a opção de plano. | ---------------------------
---------------------------          | (3.1) Sistema pede os dados de pagamento do usuário.
(4.) Usuário informa os dados de pagamento. | ---------------------------
---------------------------          | (5.1) Sistema válida dados de pagamento e gera ordem de pagamento.

# Fluxo alternativo 1
(3.1) Sistema pede os dados de pagamento do usuário
Ação do ator                  | Ações do sistema
---------------------------   | ---------------------------
---------------------------   | (1.) Sistema válida os dados de pagamento do usuário.
(2.) Usuário confirma dados de pagamento.   | ---------------------------
---------------------------                 | (3.) Sistema válida os dados de pagamento e gera ordem de pagamento.

# Fluxo alternativo 2

(5.1) Sistema válida dados de pagamento e gera ordem de pagamento.
Ação do ator                  | Ações do sistema
---------------------------   | ---------------------------
---------------------------                 | (1.) Sistema nega os dados de pagamento do usuário.
---------------------------                 | (2.) Usuário confirma dados de pagamento.
