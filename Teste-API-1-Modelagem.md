# Modelagem de Teste de API — Valor de Borda

## Endpoint

`POST /login`

---

## Técnica: Valor de Borda — Campo Senha

A técnica de Valor de Borda é aplicada sobre o campo `senha` no endpoint de login. O limite relevante é o comprimento mínimo aceito: **8 caracteres**. Os valores de borda testados são: 7 caracteres (abaixo do mínimo), 8 caracteres (no limite válido) e 9 caracteres (acima do limite).

---

## Valores de Borda — Comprimento da Senha

| Índice | Valor | Comprimento | Descrição | Resultado Esperado |
|--------|-------|-------------|-----------|-------------------|
| VB1 | `"1234567"` | 7 | Abaixo do mínimo | Credenciais inválidas |
| VB2 | `"12345678"` | 8 | Exatamente no limite | Login realizado com sucesso |
| VB3 | `"123456789"` | 9 | Acima do mínimo | Login realizado com sucesso |

---

## Casos de Teste

### CT01 — VB1: Senha abaixo do mínimo (7 caracteres)

```json
{
  "email": "usuario@email.com",
  "senha": "1234567"
}
```

**Resultado esperado:** `401` — Credenciais inválidas

---

### CT02 — VB2: Senha no limite mínimo (8 caracteres)

```json
{
  "email": "usuario@email.com",
  "senha": "12345678"
}
```

**Resultado esperado:** `200` — Login realizado com sucesso

---

### CT03 — VB3: Senha acima do mínimo (9 caracteres)

```json
{
  "email": "usuario@email.com",
  "senha": "123456789"
}
```

**Resultado esperado:** `200` — Login realizado com sucesso
