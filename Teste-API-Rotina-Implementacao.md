# Implementação do Teste no Postman — Edição e Exclusão de Rotina

## Endpoint

`PUT http://localhost:3000/api/rotinas/[id]`

`DELETE http://localhost:3000/api/rotinas/[id]`

---

## Configuração Padrão da Requisição

### Headers

| Key | Value |
|---|---|
| `Content-Type` | `application/json` |
| `Cookie` | `su_session=<seu_token>` |

---

## Pré-condição

Antes de executar os testes, você precisa obter o token de sessão e o ID da rotina:

**Passo 1 — Faça login no sistema**
1. Abra o navegador e acesse `http://localhost:3000/login`
2. Entre com um usuário administrador

**Passo 2 — Copie o token de sessão**
1. Abra o DevTools do navegador (`F12`)
2. Vá em **Application → Cookies → localhost:3000**
3. Copie o valor do cookie `su_session`

**Passo 3 — Copie o ID da rotina**
1. Acesse `http://localhost:3000/rotinas`
2. Clique em uma rotina
3. Copie o ID que aparece na URL: `/rotinas/{id}`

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

**Script (aba Tests):**
```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de nome", function () {
    var json = pm.response.json();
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

**Script (aba Tests):**
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de não autenticado", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Não autenticado.");
});
```

---

### CT03 — Sem permissão para editar

**Método:** `PUT`  
**URL:** `http://localhost:3000/api/rotinas/{id}`  
**Use o token de um usuário com papel `viewer` ou `editor`**

**Body:**
```json
{
  "name": "Rotina Atualizada",
  "description": "Teste"
}
```

**Script (aba Tests):**
```javascript
pm.test("Status code deve ser 403", function () {
    pm.response.to.have.status(403);
});

pm.test("Mensagem de sem permissão", function () {
    var json = pm.response.json();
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

**Script (aba Tests):**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.message).to.eql("Rotina atualizada.");
});
```

---

### CT05 — Sem autenticação (Exclusão)

**Método:** `DELETE`  
**URL:** `http://localhost:3000/api/rotinas/{id}`  
**Remova o cookie `su_session` dos headers**

**Script (aba Tests):**
```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de não autenticado", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Não autenticado.");
});
```

---

### CT06 — Sem permissão para excluir

**Método:** `DELETE`  
**URL:** `http://localhost:3000/api/rotinas/{id}`  
**Use o token de um usuário com papel `viewer` ou `editor`**

**Script (aba Tests):**
```javascript
pm.test("Status code deve ser 403", function () {
    pm.response.to.have.status(403);
});

pm.test("Mensagem de sem permissão", function () {
    var json = pm.response.json();
    pm.expect(json.error).to.eql("Apenas administradores podem apagar a rotina.");
});
```

---

### CT07 — Exclusão válida

**Método:** `DELETE`  
**URL:** `http://localhost:3000/api/rotinas/{id}`

**Script (aba Tests):**
```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});
```

---

## Execução no Postman — Passo a Passo

1. Abra o **Postman**
2. Clique em **New → HTTP Request**
3. Selecione o método (`PUT` ou `DELETE`)
4. Cole a URL com o ID da rotina no lugar de `{id}`
5. Vá na aba **Headers** e adicione:
   - `Content-Type: application/json`
   - `Cookie: su_session=<seu_token>`
6. Para requisições `PUT`, vá na aba **Body → raw → JSON** e cole o body
7. Vá na aba **Tests** e cole o script correspondente
8. Clique em **Send**
9. Verifique se os testes passaram na aba **Test Results**