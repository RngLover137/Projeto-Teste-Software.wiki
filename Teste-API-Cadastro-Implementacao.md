# Implementação no Postman — Teste de API 1: Cadastro de Usuário

## Endpoint

```
POST http://localhost:3000/api/cadastro
```

> **Observação:** O projeto usa Next.js Server Actions. Para testar via Postman, crie uma rota API wrapper em `src/app/api/register/route.ts` que chama a mesma lógica de validação, ou utilize os testes diretamente na interface do navegador. Os scripts abaixo assumem que tal rota existe.

---

## Configuração da Requisição

### Headers

| Key | Value |
|-----|-------|
| `Content-Type` | `application/json` |

### Autenticação

Não aplicável (endpoint público).

---

## Caso de Teste CT01 — Senha curta (inválida)

### Body (Request)

```json
{
  "name": "Maria Silva",
  "email": "maria@email.com",
  "password": "12345"
}
```

### Testes (Postman — aba Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de senha inválida", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(false);
    pm.expect(json.error).to.eql("Senha deve ter ao menos 6 caracteres");
});
```

---

## Caso de Teste CT02 — Senha com 1 caractere (extremo inválido)

### Body (Request)

```json
{
  "name": "Maria Silva",
  "email": "maria2@email.com",
  "password": "a"
}
```

### Testes (Postman — aba Tests)

```javascript
pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de senha inválida", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(false);
    pm.expect(json.error).to.eql("Senha deve ter ao menos 6 caracteres");
});
```

---

## Caso de Teste CT03 — Senha com exatamente 6 caracteres (válida no limite)

### Body (Request)

```json
{
  "name": "Maria Silva",
  "email": "maria3@email.com",
  "password": "abc123"
}
```

### Testes (Postman — aba Tests)

```javascript
pm.test("Status code deve ser 200 ou 201", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 201]);
});

pm.test("Cadastro realizado com sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(true);
});
```

---

## Caso de Teste CT04 — Cadastro completo válido

### Body (Request)

```json
{
  "name": "Maria Silva",
  "email": "maria4@email.com",
  "password": "minhaSenhaSegura99"
}
```

### Testes (Postman — aba Tests)

```javascript
pm.test("Status code deve ser 200 ou 201", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 201]);
});

pm.test("Cadastro realizado com sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.success).to.eql(true);
});
```

---

## Passo a Passo — Configuração e Execução

1. Instale e abra o **Postman**
2. Crie uma nova **Collection** chamada `Saúde Unida - Testes`
3. Dentro da collection, crie uma pasta `Teste API 1 - Cadastro`
4. Para cada caso de teste, crie um novo **Request**:
   - Método: `POST`
   - URL: `http://localhost:3000/api/register`
   - Aba **Body** → selecione `raw` → formato `JSON` → cole o body do caso
   - Aba **Tests** → cole o script correspondente
5. Inicie o servidor local: `npm run dev`
6. Execute cada request clicando em **Send**
7. Verifique os resultados na aba **Test Results**

---

## Arquivo de Collection

O arquivo `saude-unida-api-tests.postman_collection.json` disponível no repositório contém todos os casos de teste prontos para importar no Postman.

**Importação:**
1. Abra o Postman → clique em **Import**
2. Selecione o arquivo `saude-unida-api-tests.postman_collection.json`
3. Clique em **Run Collection** para executar todos os testes
