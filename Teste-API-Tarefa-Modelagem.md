# Modelagem de Teste de API — Tabela de Decisão

## Endpoint

`POST /api/rotinas/[id]/tarefas`

`DELETE /api/tarefas/[id]`

---

## Tabela de Decisão — Criação de Tarefa

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| Usuário autenticado | S | N | S | S |
| Usuário com permissão (admin/editor) | S | - | N | S |
| Título preenchido | S | - | - | N |
| **Resultado esperado** | **Tarefa criada.** | **Não autenticado.** | **Sem permissão para criar tarefas.** | **Título é obrigatório** |

## Tabela de Decisão — Exclusão de Tarefa

| Condição / Regra | CT05 | CT06 | CT07 |
|---|---|---|---|
| Usuário autenticado | S | N | S |
| Usuário com permissão (admin/editor) | S | - | N |
| **Resultado esperado** | **Tarefa removida.** | **Não autenticado.** | **Sem permissão para apagar tarefas.** |

---

## Casos de Teste Derivados

### CT01 — Criação válida

```json
{
  "title": "Tomar remédio",
  "description": "Remédio da pressão",
  "weekday": "monday",
  "estimatedMinutes": 5
}
```

**Resultado esperado:** `Tarefa criada.`

---

### CT02 — Sem autenticação (Criação)

Requisição enviada sem o cookie `su_session`.

```json
{
  "title": "Tomar remédio",
  "weekday": "monday"
}
```

**Resultado esperado:** `Não autenticado.`

---

### CT03 — Sem permissão para criar

Requisição enviada por usuário com papel `viewer`.

```json
{
  "title": "Tomar remédio",
  "weekday": "monday"
}
```

**Resultado esperado:** `Você não tem permissão para criar tarefas.`

---

### CT04 — Título vazio

```json
{
  "title": "",
  "weekday": "monday"
}
```

**Resultado esperado:** `Título é obrigatório`

---

### CT05 — Exclusão válida

Requisição `DELETE` enviada por usuário com papel `admin` ou `editor`.

**Resultado esperado:** `Tarefa removida.`

---

### CT06 — Sem autenticação (Exclusão)

Requisição enviada sem o cookie `su_session`.

**Resultado esperado:** `Não autenticado.`

---

### CT07 — Sem permissão para excluir

Requisição enviada por usuário com papel `viewer`.

**Resultado esperado:** `Você não tem permissão para apagar tarefas.`