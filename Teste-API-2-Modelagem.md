# Modelagem de Teste de API — Tabela de Decisão

## Endpoint

`POST /tarefas`

---

## Técnica: Tabela de Decisão — Criação de Tarefa

A técnica de Tabela de Decisão é aplicada sobre o endpoint de criação de tarefas. As condições avaliadas são a presença dos três campos obrigatórios: `titulo`, `tipo` e `horario`. O campo `tipo` também é avaliado quanto à validade do valor informado.

---

## Tabela de Decisão

| Condição / Regra | CT01 | CT02 | CT03 | CT04 | CT05 |
|-----------------|------|------|------|------|------|
| R1 — `titulo` preenchido | S | N | S | S | S |
| R2 — `tipo` válido | S | S | N | S | S |
| R3 — `horario` preenchido | S | S | S | N | S |
| R4 — `tipo` com valor inválido | — | — | S | — | — |
| **Resultado esperado** | **201 Criada** | **400 Título obrigatório** | **400 Tipo inválido** | **400 Horário obrigatório** | **201 Criada** |

> CT05 representa um caso com `tipo` diferente de CT01 (`consulta` em vez de `medicacao`) para cobrir outra partição válida.

---

## Casos de Teste

### CT01 — Todos os campos válidos (medicacao)

```json
{
  "titulo": "Administrar insulina",
  "tipo": "medicacao",
  "horario": "08:00",
  "responsavelId": "abc123",
  "assistidoId": "xyz456"
}
```

**Resultado esperado:** `201` — Tarefa criada com sucesso

---

### CT02 — Título ausente

```json
{
  "titulo": "",
  "tipo": "medicacao",
  "horario": "08:00"
}
```

**Resultado esperado:** `400` — Título da tarefa é obrigatório

---

### CT03 — Tipo inválido

```json
{
  "titulo": "Administrar insulina",
  "tipo": "invalido",
  "horario": "08:00"
}
```

**Resultado esperado:** `400` — Tipo inválido

---

### CT04 — Horário ausente

```json
{
  "titulo": "Administrar insulina",
  "tipo": "medicacao",
  "horario": ""
}
```

**Resultado esperado:** `400` — Horário é obrigatório

---

### CT05 — Todos os campos válidos (consulta)

```json
{
  "titulo": "Consulta cardiologista",
  "tipo": "consulta",
  "horario": "14:30"
}
```

**Resultado esperado:** `201` — Tarefa criada com sucesso
