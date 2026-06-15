# Implementação no Postman — Teste de API: Criação e Exclusão de Tarefa

## Endpoint

`POST http://localhost:3000/api/rotinas/[id]/tarefas`

`DELETE http://localhost:3000/api/tarefas/[id]`

---

## Configuração da Requisição

### Headers

| Key | Value |
|---|---|
| `Content-Type` | `application/json` |
| `Cookie` | `su_session=<token>` |

### Autenticação

Autenticação via cookie `su_session` obtido após login. Para obter o token:

1. Acesse `http://localhost:3000/login` no navegador
2. Faça login com uma conta administradora
3. Abra o DevTools (`F12`) → **Application** → **Cookies** → **localhost:3000**
4. Copie o valor do cookie `su_session`

---

## Pré-condição

Antes de executar os testes, certifique-se de:

1. Iniciar o servidor: `npm run dev`
2. Ter uma conta com papel **administrador** ou **editor** em uma rotina
3. Ter o ID de uma rotina existente (disponível na URL ao acessar a rotina)
4. Ter uma conta com papel **viewer** para os testes de permissão

---

## Casos de Teste

### CT01 — Criação válida

**Método:** `POST`
**URL:** `http://localhost:3000/api/rotinas/{id}/tarefas`

**Body:**
```json
{
  "title": "Tomar remédio da pressão",
  "description": "Remédio em jejum",
  "weekday": "monday",
  "estimatedMinutes": 5
}
```

**Testes (Postman — aba Tests):**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Tarefa criada com sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(true);
    pm.expect(json.message).to.eql("Tarefa criada.");
});
```

---

### CT02 — Sem autenticação (Criação)

**Método:** `POST`
**URL:** `http://localhost:3000/api/rotinas/{id}/tarefas`
**Remova o cookie `su_session` dos headers**

**Body:**
```json
{
  "title": "Tomar remédio da pressão",
  "weekday": "monday"
}
```

**Testes (Postman — aba Tests):**
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de não autenticado", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(false);
    pm.expect(json.error).to.eql("Não autenticado.");
});
```

---

### CT03 — Sem permissão para criar

**Método:** `POST`
**URL:** `http://localhost:3000/api/rotinas/{id}/tarefas`
**Use o token de um usuário com papel `viewer`**

**Body:**
```json
{
  "title": "Tomar remédio da pressão",
  "weekday": "monday"
}
```

**Testes (Postman — aba Tests):**
```javascript
pm.test("Status code deve ser 403", function () {
    pm.response.to.have.status(403);
});

pm.test("Mensagem de sem permissão", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(false);
    pm.expect(json.error).to.eql("Você não tem permissão para criar tarefas.");
});
```

---

### CT04 — Título vazio

**Método:** `POST`
**URL:** `http://localhost:3000/api/rotinas/{id}/tarefas`

**Body:**
```json
{
  "title": "",
  "weekday": "monday"
}
```

**Testes (Postman — aba Tests):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de título obrigatório", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(false);
    pm.expect(json.error).to.eql("Título é obrigatório");
});
```

---

### CT05 — Exclusão válida

**Método:** `DELETE`
**URL:** `http://localhost:3000/api/tarefas/{id}`

**Testes (Postman — aba Tests):**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Tarefa removida com sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(true);
    pm.expect(json.message).to.eql("Tarefa removida.");
});
```

---

### CT06 — Sem autenticação (Exclusão)

**Método:** `DELETE`
**URL:** `http://localhost:3000/api/tarefas/{id}`
**Remova o cookie `su_session` dos headers**

**Testes (Postman — aba Tests):**
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de não autenticado", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(false);
    pm.expect(json.error).to.eql("Não autenticado.");
});
```

---

### CT07 — Sem permissão para excluir

**Método:** `DELETE`
**URL:** `http://localhost:3000/api/tarefas/{id}`
**Use o token de um usuário com papel `viewer`**

**Testes (Postman — aba Tests):**
```javascript
pm.test("Status code deve ser 403", function () {
    pm.response.to.have.status(403);
});

pm.test("Mensagem de sem permissão", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(false);
    pm.expect(json.error).to.eql("Você não tem permissão para apagar tarefas.");
});
```

---

## Passo a Passo — Configuração e Execução

1. Instale e abra o **Postman**
2. Crie uma nova **Collection** chamada `Saúde Unida - Testes`
3. Crie uma pasta `Teste API - Tarefa`
4. Para cada CT, crie um Request com:
   - Método: `POST` ou `DELETE`
   - URL correspondente ao caso de teste
   - Aba **Headers** → adicione `Content-Type` e `Cookie`
   - Aba **Body** → raw → JSON → cole o body (quando necessário)
   - Aba **Tests** → cole o script
5. Inicie o servidor: `npm run dev`
6. Execute os requests e verifique os resultados em **Test Results**