<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem do Teste de Interface Web — Tela de Login</h1><h2>Técnica de Teste Utilizada</h2><p>Tabela de Decisão</p><h2>Objetivo</h2><p>Validar o comportamento da tela de login considerando diferentes combinações de preenchimento dos campos obrigatórios.</p><hr><h1>Interface Testada</h1><p>Tela de Login do Sistema</p><p>Campos disponíveis:</p><ul><li><p>Email</p></li><li><p>Senha</p></li><li><p>Botão "Entrar"</p></li></ul><hr><h1>Tabela de Decisão</h1>
Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05
-- | -- | -- | -- | -- | --
R1 — Email preenchido | S | N | S | S | S
R2 — Email válido | S | S | N | S | S
R3 — Senha preenchida | S | S | S | N | S
R4 — Senha correta | S | S | S | S | N
Resultado esperado | Login realizado | Email obrigatório | Email inválido | Senha obrigatória | Credenciais inválidas

<h3>Resultado esperado</h3><p>Credenciais inválidas.</p><hr><h1>Conclusão</h1><p>A modelagem de testes utilizando a técnica de Tabela de Decisão permitiu identificar os principais cenários de validação da tela de login, cobrindo casos positivos e negativos relacionados às regras de autenticação do sistema.</p></body></html><!--EndFragment-->
</body>
</html># Modelagem do Teste de Interface Web — Tela de Login

## Técnica de Teste Utilizada

Tabela de Decisão

## Objetivo

Validar o comportamento da tela de login considerando diferentes combinações de preenchimento dos campos obrigatórios.

---

# Interface Testada

Tela de Login do Sistema

Campos disponíveis:

* Email
* Senha
* Botão "Entrar"

---

# Tabela de Decisão

| Condição / Regra      | CT01            | CT02              | CT03           | CT04              | CT05                  |
| --------------------- | --------------- | ----------------- | -------------- | ----------------- | --------------------- |
| R1 — Email preenchido | S               | N                 | S              | S                 | S                     |
| R2 — Email válido     | S               | S                 | N              | S                 | S                     |
| R3 — Senha preenchida | S               | S                 | S              | N                 | S                     |
| R4 — Senha correta    | S               | S                 | S              | S                 | N                     |
| Resultado esperado    | Login realizado | Email obrigatório | Email inválido | Senha obrigatória | Credenciais inválidas |

---

# Casos de Teste Derivados da Tabela de Decisão

## CT01 — Login com dados válidos

| Campo | Valor                                         |
| ----- | --------------------------------------------- |
| Email | [[usuario@email.com](mailto:usuario@email.com)](mailto:usuario@email.com) |
| Senha | 12345678                                      |

### Resultado esperado

Login realizado com sucesso.

---

## CT02 — Validação de email obrigatório

| Campo | Valor    |
| ----- | -------- |
| Email | (vazio)  |
| Senha | 12345678 |

### Resultado esperado

Email obrigatório.

---

## CT03 — Validação de email inválido

| Campo | Valor            |
| ----- | ---------------- |
| Email | usuarioemail.com |
| Senha | 12345678         |

### Resultado esperado

Email inválido.

---

## CT04 — Validação de senha obrigatória

| Campo | Valor                                         |
| ----- | --------------------------------------------- |
| Email | [[usuario@email.com](mailto:usuario@email.com)](mailto:usuario@email.com) |
| Senha | (vazio)                                       |

### Resultado esperado

Senha obrigatória.

---

## CT05 — Validação de credenciais inválidas

| Campo | Valor                                         |
| ----- | --------------------------------------------- |
| Email | [[usuario@email.com](mailto:usuario@email.com)](mailto:usuario@email.com) |
| Senha | senhaerrada                                   |

### Resultado esperado

Credenciais inválidas.

---

# Conclusão

A modelagem de testes utilizando a técnica de Tabela de Decisão permitiu identificar os principais cenários de validação da tela de login, cobrindo casos positivos e negativos relacionados às regras de autenticação do sistema.