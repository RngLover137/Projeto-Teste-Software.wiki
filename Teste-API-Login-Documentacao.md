# Documentação da API — Login de Usuário

## Endpoint

`POST /login`

## Descrição

Responsável por autenticar um usuário cadastrado no sistema, verificando email e senha.

---

## Requisição

### Headers

| Key | Value |
|-----|-------|
| Content-Type | application/json |

### Body

```json
{
  "email": "string",
  "senha": "string"
}
```

---

## Respostas

### 200 — Login realizado com sucesso

```json
{
  "status": "sucesso",
  "mensagem": "Login realizado com sucesso",
  "dados": {
    "id": "6d13cb01-912f-423f-b869-334bcedf2f39",
    "nome": "João Silva",
    "email": "usuario@email.com",
    "perfil": "cuidador",
    "dataCriacao": "2026-05-26T10:15:30Z"
  }
}
```

### 400 — Campos obrigatórios ausentes

```json
{
  "status": "erro",
  "mensagem": "Email e senha são obrigatórios",
  "codigoErro": "CAMPOS_OBRIGATORIOS",
  "timestamp": "2026-05-26T10:15:30Z"
}
```

### 401 — Credenciais inválidas

```json
{
  "status": "erro",
  "mensagem": "Email ou senha incorretos",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-05-26T10:15:30Z"
}
```
