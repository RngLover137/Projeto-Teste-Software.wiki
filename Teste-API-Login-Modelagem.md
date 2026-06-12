# Teste de API 2 — Login de Usuário: Modelagem

## Endpoint

```
POST /api/login
```

(Implementado como Server Action: `loginAction` em `src/lib/actions/auth.ts`)

---

## Técnica: Tabela de Decisão

O endpoint de login possui duas condições independentes que determinam o resultado da autenticação:

- **C1:** E-mail possui formato válido
- **C2:** Usuário existe no banco e senha está correta

---

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|------------------|------|------|------|------|
| C1 — E-mail com formato válido | S | N | S | S |
| C2 — Credenciais corretas (e-mail cadastrado + senha certa) | S | — | N | N* |
| **Resultado esperado** | **Login realizado** | **E-mail inválido** | **E-mail ou senha incorretos** | **E-mail ou senha incorretos** |

> *CT04: e-mail existe mas senha está errada.  
> `—` = não se aplica (formato inválido impede a consulta ao banco).

---

## Casos de Teste Derivados

### CT01 — Credenciais válidas (login com sucesso)

**Pré-condição:** Usuário `joao@email.com` já cadastrado com senha `senha123`

**Entrada:**
```json
{
  "email": "joao@email.com",
  "password": "senha123"
}
```

**Resultado esperado:** Login realizado — redirecionamento para `/rotinas`

---

### CT02 — E-mail com formato inválido

**Entrada:**
```json
{
  "email": "joaoemail.com",
  "password": "senha123"
}
```

**Resultado esperado:**
```json
{ "success": false, "error": "E-mail inválido" }
```

---

### CT03 — E-mail não cadastrado

**Entrada:**
```json
{
  "email": "naoexiste@email.com",
  "password": "senha123"
}
```

**Resultado esperado:**
```json
{ "success": false, "error": "E-mail ou senha incorretos." }
```

---

### CT04 — E-mail correto, senha errada

**Pré-condição:** Usuário `joao@email.com` já cadastrado com senha `senha123`

**Entrada:**
```json
{
  "email": "joao@email.com",
  "password": "senhaErrada"
}
```

**Resultado esperado:**
```json
{ "success": false, "error": "E-mail ou senha incorretos." }
```

> **Observação de segurança:** Os casos CT03 e CT04 retornam a mesma mensagem propositalmente para não revelar se o e-mail está cadastrado (proteção contra enumeração de usuários).

---

## Resumo dos Casos de Teste

| ID | Condições | Entrada | Resultado Esperado |
|----|-----------|---------|-------------------|
| CT01 | C1=S, C2=S | E-mail válido + senha correta | Sucesso / redirect |
| CT02 | C1=N | E-mail sem `@` | Erro: e-mail inválido |
| CT03 | C1=S, C2=N (e-mail não existe) | E-mail inexistente | Erro: credenciais incorretas |
| CT04 | C1=S, C2=N (senha errada) | E-mail certo + senha errada | Erro: credenciais incorretas |
