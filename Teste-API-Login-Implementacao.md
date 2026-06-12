# Implementação no Postman — Teste de API 2: Login de Usuário

## Endpoint

```
POST http://localhost:3000/api/login
```

---

## Configuração da Requisição

### Headers

| Key | Value |
|-----|-------|
| `Content-Type` | `application/json` |

### Autenticação

Não aplicável (endpoint público de autenticação).

---

## Pré-condição

Antes de executar os testes CT01 e CT04, cadastre o usuário de teste:

```
POST http://localhost:3000/api/register
Body: { "name": "João Teste", "email": "joao@email.com", "password": "senha123" }
```

---

## Caso de Teste CT01 — Login com credenciais válidas

### Body (Request)

```json
{
  "email": "joao@email.com",
  "password": "senha123"
}
```

### Testes (Postman — aba Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Login realizado com sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(true);
});
```

---

## Caso de Teste CT02 — E-mail com formato inválido

### Body (Request)

```json
{
  "email": "joaoemail.com",
  "password": "senha123"
}
```

### Testes (Postman — aba Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de e-mail inválido", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(false);
    pm.expect(json.error).to.eql("E-mail inválido");
});
```

---

## Caso de Teste CT03 — E-mail não cadastrado

### Body (Request)

```json
{
  "email": "naoexiste@email.com",
  "password": "senha123"
}
```

### Testes (Postman — aba Tests)

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de credenciais incorretas", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(false);
    pm.expect(json.error).to.eql("E-mail ou senha incorretos.");
});
```

---

## Caso de Teste CT04 — E-mail correto, senha errada

### Body (Request)

```json
{
  "email": "joao@email.com",
  "password": "senhaErrada"
}
```

### Testes (Postman — aba Tests)

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de credenciais incorretas", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(false);
    pm.expect(json.error).to.eql("E-mail ou senha incorretos.");
});
```

---

## Passo a Passo — Configuração e Execução

1. Instale e abra o **Postman**
2. Abra (ou crie) a Collection `Saúde Unida - Testes`
3. Crie uma pasta `Teste API 2 - Login`
4. Para cada CT, crie um Request com:
   - Método: `POST`
   - URL: `http://localhost:3000/api/login`
   - Aba **Body** → `raw` → `JSON` → cole o body
   - Aba **Tests** → cole o script
5. Execute a pré-condição para criar o usuário `joao@email.com`
6. Inicie o servidor: `npm run dev`
7. Execute os requests e verifique **Test Results**
