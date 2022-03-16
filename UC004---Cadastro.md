
# Atores

### Usuário

# Descrição

### Um usuário se cadastra no sistema.

# Pré condição

### Usuário requisita o cadastro no sistema e preenche os dados requisitados.

# Pós condição

### Usuário cadastrado no sistema.

# Fluxo principal

Ação do ator| Ações do sistema
---------------------------         | ---------------------------
(1) Usuário preenche seus dados.    |
---------------------------         | (2) Sistema verifica se todos os dados foram preenchidos.
---------------------------         | (3) [UC002 - Escolha do plano](https://github.com/brunoorlandin/projetocc5511/wiki/Escolha-do-plano)
(4) Usuário escolhe suas habilidades. | ---------------------------
---------------------------          | (5) Sistema verifica se pelo menos uma habilidade foi escolhida.
---------------------------          | (6) Sistema finaliza o cadastro e notifica o usuário.

# Fluxo alternativo 1

### 1a. Sistema verifica que o usuário não preencheu corretamente os dados requisitados.
* 1a1. Sistema notifica usuário que deve preencher corretamente seus dados.
* 1a2. Usuário confirma seus dados.

# Fluxo alternativo 2

### 5a. Sistema verifica que o usuário não preencheu corretamente os dados requisitados.
* 5a1. Sistema notifica usuário que deve escolher pelo menos uma habilidade.
* 5a2. Usuário confirma suas habilidades.