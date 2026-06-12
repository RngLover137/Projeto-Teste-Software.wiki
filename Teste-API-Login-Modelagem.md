# Teste de Interface 1 — Tela de Login: Modelagem

## Tela Testada

`/login` — Tela de login do sistema **Saúde Unida**

---

## Campos da Interface

| Campo | ID HTML | Tipo |
|-------|---------|------|
| E-mail | `email` | `input[type=email]` |
| Senha | `password` | `input[type=password]` |
| Botão Entrar | `button[type=submit]` | `button` |
| Mensagem de erro | `div.bg-red-50` | `div` (visível apenas em erro) |

---

## Técnica: Tabela de Decisão

### Condições analisadas

- **C1:** E-mail preenchido com formato válido
- **C2:** Senha preenchida (não vazia)
- **C3:** Credenciais existem no banco

---

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|------------------|------|------|------|------|
| C1 — E-mail válido | S | N | S | S |
| C2 — Senha preenchida | S | S | N | S |
| C3 — Credenciais corretas | S | — | — | N |
| **Resultado esperado** | **Redirect `/rotinas`** | **Erro: e-mail inválido** | **Erro: informe a senha** | **Erro: credenciais incorretas** |

---

## Casos de Teste Derivados

### CT01 — Login com dados válidos

| Campo | Valor |
|-------|-------|
| E-mail | `teste@email.com` |
| Senha | `senha123` |

**Resultado esperado:** Usuário redirecionado para `/rotinas`

---

### CT02 — E-mail sem formato válido

| Campo | Valor |
|-------|-------|
| E-mail | `testeemail.com` |
| Senha | `senha123` |

**Resultado esperado:** Mensagem de erro `E-mail inválido` visível na tela

---

### CT03 — Senha em branco

| Campo | Valor |
|-------|-------|
| E-mail | `teste@email.com` |
| Senha | *(vazio)* |

**Resultado esperado:** Mensagem de erro `Informe a senha` visível na tela

---

### CT04 — Credenciais incorretas (senha errada)

| Campo | Valor |
|-------|-------|
| E-mail | `teste@email.com` |
| Senha | `senhaErrada` |

**Resultado esperado:** Mensagem de erro `E-mail ou senha incorretos.` visível na tela

---

## Resumo dos Casos de Teste

| ID | C1 | C2 | C3 | Resultado Esperado |
|----|----|----|----|--------------------|
| CT01 | S | S | S | Redirect para /rotinas |
| CT02 | N | S | — | Erro: e-mail inválido |
| CT03 | S | N | — | Erro: informe a senha |
| CT04 | S | S | N | Erro: credenciais incorretas |
