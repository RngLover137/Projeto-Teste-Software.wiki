# Modelagem de Teste de API — Particionamento de Equivalência

## Endpoint

`PUT /api/rotinas/[id]`

`DELETE /api/rotinas/[id]`

---

## Partições de Equivalência — Edição de Rotina

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Nome inválido | Nome com menos de 2 caracteres | Nome deve ter ao menos 2 caracteres |
| P2 | Sem autenticação | Requisição sem sessão ativa | Não autenticado. |
| P3 | Sem permissão | Usuário não é administrador | Apenas administradores podem editar a rotina. |
| P4 | Dados válidos | Nome com 2 ou mais caracteres, usuário admin | Rotina atualizada. |

## Partições de Equivalência — Exclusão de Rotina

| Índice | Partição | Descrição | Resultado Esperado |
|---|---|---|---|
| P1 | Sem autenticação | Requisição sem sessão ativa | Não autenticado. |
| P2 | Sem permissão | Usuário não é administrador | Apenas administradores podem apagar a rotina. |
| P3 | Exclusão válida | Usuário admin, rotina existente | Redirecionamento para /rotinas |

---

## Casos de Teste

### CT01 — Nome inválido (P1 - Edição)

```json
{
  "name": "A",
  "description": "Rotina de teste"
}
```

**Resultado esperado:** `Nome deve ter ao menos 2 caracteres`

---

### CT02 — Sem autenticação (P2 - Edição)

Requisição enviada sem o cookie `su_session`.

**Resultado esperado:** `Não autenticado.`

---

### CT03 — Sem permissão para editar (P3 - Edição)

Requisição enviada por usuário com papel `viewer` ou `editor`.

**Resultado esperado:** `Apenas administradores podem editar a rotina.`

---

### CT04 — Edição válida (P4 - Edição)

```json
{
  "name": "Rotina Atualizada",
  "description": "Nova descrição"
}
```

**Resultado esperado:** `Rotina atualizada.`

---

### CT05 — Sem autenticação (P1 - Exclusão)

Requisição enviada sem o cookie `su_session`.

**Resultado esperado:** `Não autenticado.`

---

### CT06 — Sem permissão para excluir (P2 - Exclusão)

Requisição enviada por usuário com papel `viewer` ou `editor`.

**Resultado esperado:** `Apenas administradores podem apagar a rotina.`

---

### CT07 — Exclusão válida (P3 - Exclusão)

Requisição `DELETE` enviada por usuário administrador.

**Resultado esperado:** Redirecionamento para `/rotinas`