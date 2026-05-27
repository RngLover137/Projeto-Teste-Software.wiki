# Documentação da API — Criação de Tarefa

## Endpoint

`POST /tarefas`

## Descrição

Responsável pelo cadastro de novas tarefas na rotina de um assistido. Cada tarefa representa uma atividade programada como administração de medicamento, alimentação, consulta médica, higiene ou outro tipo.

---

## Requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Body

```json
{
  "titulo": "string",
  "tipo": "medicacao | alimentacao | consulta | higiene | outro",
  "horario": "HH:MM",
  "responsavelId": "string (opcional)",
  "assistidoId": "string (opcional)",
  "observacao": "string (opcional)"
}
```

---

## Respostas

### 201 — Tarefa criada com sucesso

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
    "dataCriacao": "2026-05-26T10:15:30Z"
  }
}
```

### 400 — Título obrigatório

```json
{
  "status": "erro",
  "mensagem": "Título da tarefa é obrigatório",
  "codigoErro": "TITULO_OBRIGATORIO",
  "timestamp": "2026-05-26T10:15:30Z"
}
```

### 400 — Tipo inválido

```json
{
  "status": "erro",
  "mensagem": "Tipo inválido. Use: medicacao, alimentacao, consulta, higiene, outro",
  "codigoErro": "TIPO_INVALIDO",
  "timestamp": "2026-05-26T10:15:30Z"
}
```

### 400 — Horário obrigatório

```json
{
  "status": "erro",
  "mensagem": "Horário é obrigatório",
  "codigoErro": "HORARIO_OBRIGATORIO",
  "timestamp": "2026-05-26T10:15:30Z"
}
```
