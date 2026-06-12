# Relatório de Execução — Teste de API 2: Login de Usuário

## Endpoint Testado

```
POST /api/login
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

### CT01 — Login com credenciais válidas

| Item | Valor |
|------|-------|
| Resultado esperado | `200` — Login realizado com sucesso |
| Resultado obtido | `200` — Login realizado com sucesso |
| Status | ✅ **Aprovado** |

**Evidência — Response Body:**
```json
{
  "success": true
}
```

---

### CT02 — E-mail com formato inválido

| Item | Valor |
|------|-------|
| Resultado esperado | `400` — E-mail inválido |
| Resultado obtido | `400` — E-mail inválido |
| Status | ✅ **Aprovado** |

**Evidência — Response Body:**
```json
{
  "success": false,
  "error": "E-mail inválido"
}
```

---

### CT03 — E-mail não cadastrado

| Item | Valor |
|------|-------|
| Resultado esperado | `401` — E-mail ou senha incorretos. |
| Resultado obtido | `401` — E-mail ou senha incorretos. |
| Status | ✅ **Aprovado** |

**Evidência — Response Body:**
```json
{
  "success": false,
  "error": "E-mail ou senha incorretos."
}
```

---

### CT04 — E-mail correto, senha errada

| Item | Valor |
|------|-------|
| Resultado esperado | `401` — E-mail ou senha incorretos. |
| Resultado obtido | `401` — E-mail ou senha incorretos. |
| Status | ✅ **Aprovado** |

**Evidência — Response Body:**
```json
{
  "success": false,
  "error": "E-mail ou senha incorretos."
}
```

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4 | 4 | 0 |

---

## Conclusão

Os testes de autenticação do endpoint de login apresentaram conformidade com o comportamento esperado. Destaca-se que a API adota corretamente a prática de segurança de retornar a mesma mensagem genérica para e-mail inexistente e senha incorreta (CT03 e CT04), impedindo enumeração de usuários.
