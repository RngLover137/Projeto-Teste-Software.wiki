# Relatório de Execução — Teste de API: Edição e Exclusão de Rotina

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Postman |
| Ambiente | Localhost |
| Base URL | http://localhost:3000 |
| Data de execução | 14/06/2026 |
| Projeto | Saúde Unida |

---

## Comando de Execução

`PUT http://localhost:3000/api/rotinas/{id}`

`DELETE http://localhost:3000/api/rotinas/{id}`

---

## Casos de Teste e Evidências

### CT01 — Nome inválido

**Resultado esperado:** `400 — Nome deve ter ao menos 2 caracteres`
**Resultado obtido:** `400 — Nome deve ter ao menos 2 caracteres`
**Status:** ✅ Aprovado

**Evidência (Response Body):**
```json
{
  "success": false,
  "error": "Nome deve ter ao menos 2 caracteres"
}
```

---

### CT02 — Sem autenticação (Edição)

**Resultado esperado:** `401 — Não autenticado.`
**Resultado obtido:** `401 — Não autenticado.`
**Status:** ✅ Aprovado

**Evidência (Response Body):**
```json
{
  "success": false,
  "error": "Não autenticado."
}
```

---

### CT03 — Sem permissão para editar

**Resultado esperado:** `403 — Apenas administradores podem editar a rotina.`
**Resultado obtido:** `403 — Apenas administradores podem editar a rotina.`
**Status:** ✅ Aprovado

**Evidência (Response Body):**
```json
{
  "success": false,
  "error": "Apenas administradores podem editar a rotina."
}
```

---

### CT04 — Edição válida

**Resultado esperado:** `200 — Rotina atualizada.`
**Resultado obtido:** `200 — Rotina atualizada.`
**Status:** ✅ Aprovado

**Evidência (Response Body):**
```json
{
  "success": true,
  "message": "Rotina atualizada."
}
```

---

### CT05 — Sem autenticação (Exclusão)

**Resultado esperado:** `401 — Não autenticado.`
**Resultado obtido:** `401 — Não autenticado.`
**Status:** ✅ Aprovado

**Evidência (Response Body):**
```json
{
  "success": false,
  "error": "Não autenticado."
}
```

---

### CT06 — Sem permissão para excluir

**Resultado esperado:** `403 — Apenas administradores podem apagar a rotina.`
**Resultado obtido:** `403 — Apenas administradores podem apagar a rotina.`
**Status:** ✅ Aprovado

**Evidência (Response Body):**
```json
{
  "success": false,
  "error": "Apenas administradores podem apagar a rotina."
}
```

---

### CT07 — Exclusão válida

**Resultado esperado:** `200 — Exclusão realizada com sucesso`
**Resultado obtido:** `200 — Exclusão realizada com sucesso`
**Status:** ✅ Aprovado

**Evidência (Response Body):**
```json
{
  "success": true
}
```

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 7 | 7 | 0 |

---

## Conclusão

Os testes executados no Postman apresentaram conformidade com o comportamento esperado dos endpoints de edição e exclusão de rotina, sem divergências entre os resultados esperados e os resultados obtidos. O sistema validou corretamente as regras de autenticação, permissão e validação de dados.