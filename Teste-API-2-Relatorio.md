# Relatório de Execução de Testes — API de Criação de Tarefa

## Endpoint testado

`POST /tarefas`

---

## Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:8080 |
| Data de execução | 26/05/2026 |

---

## Casos de Teste e Evidências

### CT01 — Todos os campos válidos (medicacao)

- **Resultado esperado:** `201` — Tarefa criada com sucesso
- **Resultado obtido:** `201` — Tarefa criada com sucesso
- **Status:** Aprovado

**Evidência (Response Body — Postman)**

```json
{
  "status": "sucesso",
  "mensagem": "Tarefa criada com sucesso",
  "dados": {
    "id": "8c67e7ca-18d4-4c11-aac4-8cd393937063",
    "titulo": "Administrar insulina",
    "tipo": "medicacao",
    "horario": "08:00",
    "responsavelId": "abc123",
    "assistidoId": "xyz456",
    "observacao": "",
    "status": "pendente",
    "dataCriacao": "2026-05-26T10:31:17Z"
  }
}
```

---

### CT02 — Título ausente

- **Resultado esperado:** `400` — Título da tarefa é obrigatório
- **Resultado obtido:** `400` — Título da tarefa é obrigatório
- **Status:** Aprovado

**Evidência (Response Body — Postman)**

```json
{
  "status": "erro",
  "mensagem": "Título da tarefa é obrigatório",
  "codigoErro": "TITULO_OBRIGATORIO",
  "timestamp": "2026-05-26T10:31:40Z"
}
```

---

### CT03 — Tipo inválido

- **Resultado esperado:** `400` — Tipo inválido
- **Resultado obtido:** `400` — Tipo inválido
- **Status:** Aprovado

**Evidência (Response Body — Postman)**

```json
{
  "status": "erro",
  "mensagem": "Tipo inválido. Use: medicacao, alimentacao, consulta, higiene, outro",
  "codigoErro": "TIPO_INVALIDO",
  "timestamp": "2026-05-26T10:31:58Z"
}
```

---

### CT04 — Horário ausente

- **Resultado esperado:** `400` — Horário é obrigatório
- **Resultado obtido:** `400` — Horário é obrigatório
- **Status:** Aprovado

**Evidência (Response Body — Postman)**

```json
{
  "status": "erro",
  "mensagem": "Horário é obrigatório",
  "codigoErro": "HORARIO_OBRIGATORIO",
  "timestamp": "2026-05-26T10:32:10Z"
}
```

---

### CT05 — Todos os campos válidos (consulta)

- **Resultado esperado:** `201` — Tarefa criada com sucesso
- **Resultado obtido:** `201` — Tarefa criada com sucesso
- **Status:** Aprovado

**Evidência (Response Body — Postman)**

```json
{
  "status": "sucesso",
  "mensagem": "Tarefa criada com sucesso",
  "dados": {
    "id": "3a12f9bc-77d2-4e88-bd31-cc2948104f71",
    "titulo": "Consulta cardiologista",
    "tipo": "consulta",
    "horario": "14:30",
    "responsavelId": null,
    "assistidoId": null,
    "observacao": "",
    "status": "pendente",
    "dataCriacao": "2026-05-26T10:32:30Z"
  }
}
```

---

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 5 | 5 | 0 |

---

## Conclusão

Os testes executados sobre o endpoint `POST /tarefas` com a técnica de Tabela de Decisão apresentaram conformidade com o comportamento esperado. O sistema rejeitou corretamente todas as combinações com campos obrigatórios ausentes ou inválidos, e criou a tarefa com sucesso nas combinações válidas.
