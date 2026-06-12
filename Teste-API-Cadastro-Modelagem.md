# Teste de API 1 — Cadastro de Usuário: Modelagem

## Endpoint

```
POST /api/auth/register
```

(Implementado como Server Action: `registerAction` em `src/lib/actions/auth.ts`)

---

## Técnica: Particionamento de Equivalência

O campo analisado é **senha** (`password`), que possui a seguinte regra de validação:

> Senha deve ter ao menos 6 caracteres (`z.string().min(6, "Senha deve ter ao menos 6 caracteres")`)

---

## Partições de Equivalência — Senha

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Senha inválida (curta) | Senha com menos de 6 caracteres | `Senha deve ter ao menos 6 caracteres` |
| P2 | Senha válida | Senha com 6 ou mais caracteres | Cadastro realizado / redirecionamento para `/rotinas` |

---

## Análise de Valor Limite aplicada à mesma fronteira

| Índice | Valor | Qtd. de caracteres | Resultado Esperado |
|--------|-------|--------------------|--------------------|
| L1 | `"12345"` | 5 (abaixo do limite) | Senha deve ter ao menos 6 caracteres |
| L2 | `"123456"` | 6 (no limite) | Cadastro realizado com sucesso |
| L3 | `"1234567"` | 7 (acima do limite) | Cadastro realizado com sucesso |

---

## Casos de Teste Derivados

### CT01 — P1: Senha curta (limite inferior — 5 caracteres)

**Entrada:**
```json
{
  "name": "Maria Silva",
  "email": "maria@email.com",
  "password": "12345"
}
```

**Resultado Esperado:** `{ "success": false, "error": "Senha deve ter ao menos 6 caracteres" }`

---

### CT02 — P1/L1: Senha com exatamente 1 caractere (extremo inferior)

**Entrada:**
```json
{
  "name": "Maria Silva",
  "email": "maria@email.com",
  "password": "a"
}
```

**Resultado Esperado:** `{ "success": false, "error": "Senha deve ter ao menos 6 caracteres" }`

---

### CT03 — P2/L2: Senha com exatamente 6 caracteres (no limite)

**Entrada:**
```json
{
  "name": "Maria Silva",
  "email": "maria@email.com",
  "password": "abc123"
}
```

**Resultado Esperado:** Cadastro criado com sucesso — redirecionamento para `/rotinas`

---

### CT04 — P2: Senha válida longa

**Entrada:**
```json
{
  "name": "Maria Silva",
  "email": "maria@email.com",
  "password": "minhaSenhaSegura99"
}
```

**Resultado Esperado:** Cadastro criado com sucesso — redirecionamento para `/rotinas`

---

## Resumo dos Casos de Teste

| ID | Partição | Senha | Resultado Esperado |
|----|----------|-------|-------------------|
| CT01 | P1 (inválida) | `"12345"` (5 chars) | Erro: senha curta |
| CT02 | P1 extremo | `"a"` (1 char) | Erro: senha curta |
| CT03 | P2 / limite | `"abc123"` (6 chars) | Sucesso |
| CT04 | P2 (válida) | `"minhaSenhaSegura99"` (18 chars) | Sucesso |
