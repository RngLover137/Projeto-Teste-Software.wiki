# Implementação no Postman — Teste de API: Edição e Exclusão de Rotina

## Endpoint

`PUT http://localhost:3000/api/rotinas/[id]`

`DELETE http://localhost:3000/api/rotinas/[id]`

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
2. Ter uma conta com papel **administrador** em uma rotina
3. Ter o ID de uma rotina existente (disponível na URL ao acessar a rotina)
4. Ter uma conta com papel **viewer** para os testes de permissão

---

## Casos de Teste

### CT01 — Nome inválido

**Método:** `PUT`
**URL:** `http://localhost:3000/api/rotinas/{id}`

**Body:**
```json
{
  "name": "A",
  "description": "Rotina de teste"
}
```

**Testes (Postman — aba Tests):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de nome", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(false);
    pm.expect(json.error).to.eql("Nome deve ter ao menos 2 caracteres");
});
```

---

### CT02 — Sem autenticação (Edição)

**Método:** `PUT`
**URL:** `http://localhost:3000/api/rotinas/{id}`
**Remova o cookie `su_session` dos headers**

**Body:**
```json
{
  "name": "Rotina Atualizada",
  "description": "Teste"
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

### CT03 — Sem permissão para editar

**Método:** `PUT`
**URL:** `http://localhost:3000/api/rotinas/{id}`
**Use o token de um usuário com papel `viewer`**

**Body:**
```json
{
  "name": "Rotina Atualizada",
  "description": "Teste"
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
    pm.expect(json.error).to.eql("Apenas administradores podem editar a rotina.");
});
```

---

### CT04 — Edição válida

**Método:** `PUT`
**URL:** `http://localhost:3000/api/rotinas/{id}`

**Body:**
```json
{
  "name": "Rotina Atualizada",
  "description": "Nova descrição"
}
```

**Testes (Postman — aba Tests):**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(true);
    pm.expect(json.message).to.eql("Rotina atualizada.");
});
```

---

### CT05 — Sem autenticação (Exclusão)

**Método:** `DELETE`
**URL:** `http://localhost:3000/api/rotinas/{id}`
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

### CT06 — Sem permissão para excluir

**Método:** `DELETE`
**URL:** `http://localhost:3000/api/rotinas/{id}`
**Use o token de um usuário com papel `viewer`**

**Testes (Postman — aba Tests):**
```javascript
pm.test("Status code deve ser 403", function () {
    pm.response.to.have.status(403);
});

pm.test("Mensagem de sem permissão", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(false);
    pm.expect(json.error).to.eql("Apenas administradores podem apagar a rotina.");
});
```

---

### CT07 — Exclusão válida

**Método:** `DELETE`
**URL:** `http://localhost:3000/api/rotinas/{id}`

**Testes (Postman — aba Tests):**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Exclusão realizada com sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(true);
});
```

---

## Passo a Passo — Configuração e Execução

1. Instale e abra o **Postman**
2. Crie uma nova **Collection** chamada `Saúde Unida - Testes`
3. Crie uma pasta `Teste API - Rotina`
4. Para cada CT, crie um Request com:
   - Método: `PUT` ou `DELETE`
   - URL: `http://localhost:3000/api/rotinas/{id}`
   - Aba **Headers** → adicione `Content-Type` e `Cookie`
   - Aba **Body** → raw → JSON → cole o body (quando necessário)
   - Aba **Tests** → cole o script
5. Inicie o servidor: `npm run dev`
6. Execute os requests e verifique os resultados em **Test Results**