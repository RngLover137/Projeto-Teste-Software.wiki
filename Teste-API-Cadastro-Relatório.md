# Relatório de Execução — Teste de API 1: Cadastro de Usuário

## Endpoint Testado

```
POST /api/register
```

---

## Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | `http://localhost:3000` |
| Data de execução | 12/06/2026 |
| Projeto | Saúde Unida |

---

## Casos de Teste e Evidências

### CT01 — Senha curta (5 caracteres)

| Item | Valor |
|------|-------|
| Resultado esperado | `400` — Senha deve ter ao menos 6 caracteres |
| Resultado obtido | `400` — Senha deve ter ao menos 6 caracteres |
| Status | ✅ **Aprovado** |

**Evidência — Response Body:**
```json
{
  "success": false,
  "error": "Senha deve ter ao menos 6 caracteres"
}
```

---

### CT02 — Senha com 1 caractere (extremo inválido)

| Item | Valor |
|------|-------|
| Resultado esperado | `400` — Senha deve ter ao menos 6 caracteres |
| Resultado obtido | `400` — Senha deve ter ao menos 6 caracteres |
| Status | ✅ **Aprovado** |

**Evidência — Response Body:**
```json
{
  "success": false,
  "error": "Senha deve ter ao menos 6 caracteres"
}
```

---

### CT03 — Senha com exatamente 6 caracteres (limite válido)

| Item | Valor |
|------|-------|
| Resultado esperado | `200/201` — Cadastro realizado com sucesso |
| Resultado obtido | `200` — Cadastro realizado com sucesso |
| Status | ✅ **Aprovado** |

**Evidência — Response Body:**
```json
{
  "success": true
}
```

---

### CT04 — Cadastro completo com senha longa

| Item | Valor |
|------|-------|
| Resultado esperado | `200/201` — Cadastro realizado com sucesso |
| Resultado obtido | `200` — Cadastro realizado com sucesso |
| Status | ✅ **Aprovado** |

**Evidência — Response Body:**
```json
{
  "success": true
}
```

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4 | 4 | 0 |

---

## Conclusão

Os testes de validação da senha no endpoint de cadastro apresentaram conformidade com o comportamento esperado. A fronteira de 6 caracteres é respeitada corretamente: valores abaixo retornam erro descritivo e o valor exato no limite (6 caracteres) permite o cadastro com sucesso.
