# Modelagem de Teste de Interface — Particionamento de Equivalência

## Tela testada

`/login` — Tela de Login do SaudeUnida

---

## Técnica: Particionamento de Equivalência — Campo Email

As partições são definidas sobre o campo `email` da tela de login, considerando as categorias: email em formato inválido (sem `@`), email não cadastrado (formato válido, mas inexistente) e email cadastrado (formato válido e existente).

---

## Partições de Equivalência — Campo Email

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Email com formato inválido | Email sem `@` | Email inválido |
| P2 | Email não cadastrado | Formato válido, mas não existe no sistema | Email ou senha incorretos |
| P3 | Email válido e cadastrado | Formato válido e existente no sistema | Login realizado com sucesso |

---

## Casos de Teste

### CT01 — P1: Email com formato inválido

| Campo | Valor |
|-------|-------|
| Email | `usuarioemail.com` |
| Senha | `12345678` |

**Resultado esperado:** Mensagem "Email inválido" exibida na tela.

---

### CT02 — P2: Email não cadastrado

| Campo | Valor |
|-------|-------|
| Email | `naoexiste@email.com` |
| Senha | `12345678` |

**Resultado esperado:** Mensagem "Email ou senha incorretos" exibida na tela.

---

### CT03 — P3: Email válido e cadastrado

| Campo | Valor |
|-------|-------|
| Email | `usuario@email.com` |
| Senha | `12345678` |

**Resultado esperado:** Mensagem "Login realizado com sucesso" exibida na tela.
