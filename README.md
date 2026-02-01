# Norte

## UC-01 – Criar conta

### Atores
Cliente

### Objetivo
Permitir que o cliente registre uma nova conta via email e senha ou Oauth2.

### Pré-condições
- NA

### Fluxo principal
1. Cliente seleciona o tipo de cadastro (Oauth ou basic)
2. Cliente preenche cadastro.
3. Sistema verifica cadastro.
4. Sistema cria cadastro.

### Fluxos alternativos
A1 – Cadastro existente
→ Sistema retorna erro e informa que cadastro já existe.

### Pós-condições
- Cliente persistido no banco.
- Cliente logado automaticamente.


## UC-02 – Cliente criar uma wallet

### Objetivo
Permitir que o cliente registre uma nova wallet de investimentos.

### Pré-condições
- Cliente autenticado

### Fluxo principal
1. Cliente nomeia a wallet.
2. Sistema valida existência de wallet com o mesmo nome e usuário.

### Fluxos alternativos
A1 – Wallet existente
→ Sistema retorna erro e informa que wallet já existe.

### Pós-condições
- Wallet criada.

