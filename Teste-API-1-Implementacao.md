# Implementação no Postman — Login de Usuário

## Endpoint

`POST http://localhost:8080/login`

---

## Configuração padrão da requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Autenticação

Não aplicável.

### Pré-condição

O usuário `usuario@email.com` deve estar previamente cadastrado com senha `12345678` (8 chars) e `123456789` (9 chars). Execute `POST /cadastro` antes de rodar os testes de login.

---

## Caso de Teste 01 — Senha abaixo do mínimo (7 caracteres)

### Body (Request)

```json
{
  "email": "usuario@email.com",
  "senha": "1234567"
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 401", function () {
    pm.response.to.have.status(401);
});

pm.test("Mensagem de credenciais inválidas", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Email ou senha incorretos");
});

pm.test("Código de erro correto", function () {
    var json = pm.response.json();
    pm.expect(json.codigoErro).to.eql("CREDENCIAIS_INVALIDAS");
});
```

---

## Caso de Teste 02 — Senha no limite mínimo (8 caracteres)

### Body (Request)

```json
{
  "email": "usuario@email.com",
  "senha": "12345678"
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Login realizado com sucesso");
});

pm.test("Retorna dados do usuário", function () {
    var json = pm.response.json();
    pm.expect(json.dados).to.have.property("email");
    pm.expect(json.dados.email).to.eql("usuario@email.com");
});
```

---

## Caso de Teste 03 — Senha acima do mínimo (9 caracteres)

### Body (Request)

```json
{
  "email": "usuario2@email.com",
  "senha": "123456789"
}
```

### Testes (Postman — Tests)

```javascript
pm.test("Status code deve ser 200", function () {
    pm.response.to.have.status(200);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Login realizado com sucesso");
});
```
