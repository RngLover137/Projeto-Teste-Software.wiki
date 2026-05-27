# Implementação no Postman — Criação de Tarefa

## Endpoint

`POST http://localhost:8080/tarefas`

---

## Configuração padrão da requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Autenticação

Não aplicável.

---

## Caso de Teste 01 — Todos os campos válidos (medicacao)

### Body (Request)

```json
{
  "titulo": "Administrar insulina",
  "tipo": "medicacao",
  "horario": "08:00",
  "responsavelId": "abc123",
  "assistidoId": "xyz456"
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Tarefa criada com sucesso");
});

pm.test("Tarefa criada com status pendente", function () {
    var json = pm.response.json();
    pm.expect(json.dados.status).to.eql("pendente");
});
```

---

## Caso de Teste 02 — Título ausente

### Body (Request)

```json
{
  "titulo": "",
  "tipo": "medicacao",
  "horario": "08:00"
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de título obrigatório", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Título da tarefa é obrigatório");
});
```

---

## Caso de Teste 03 — Tipo inválido

### Body (Request)

```json
{
  "titulo": "Administrar insulina",
  "tipo": "invalido",
  "horario": "08:00"
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Código de erro de tipo inválido", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("TIPO_INVALIDO");
});
```

---

## Caso de Teste 04 — Horário ausente

### Body (Request)

```json
{
  "titulo": "Administrar insulina",
  "tipo": "medicacao",
  "horario": ""
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de horário obrigatório", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Horário é obrigatório");
});
```

---

## Caso de Teste 05 — Todos os campos válidos (consulta)

### Body (Request)

```json
{
  "titulo": "Consulta cardiologista",
  "tipo": "consulta",
  "horario": "14:30"
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Tarefa criada com sucesso");
});

pm.test("Tipo correto na resposta", function () {
    var json = pm.response.json();
    pm.expect(json.dados.tipo).to.eql("consulta");
});
```
