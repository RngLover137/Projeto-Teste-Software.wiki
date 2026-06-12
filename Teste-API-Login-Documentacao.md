# Documentação do Endpoint — Login de Usuário

## Endpoint

```
POST /api/login
```

> No projeto **Saúde Unida** (Next.js), este endpoint é implementado como um **Server Action** (`loginAction`) chamado a partir da página `/login`.

---

## Descrição

Responsável pela autenticação de usuários já cadastrados. Valida formato do e-mail, verifica existência do usuário no banco de dados e confere a senha via comparação com hash bcrypt.

---

## Requisição

### Headers

| Key | Value |
|-----|-------|
| `Content-Type` | `application/json` |

### Body (JSON)

```json
{
  "email": "string",
  "password": "string"
}
```

### Regras de Validação

| Campo | Regra | Mensagem de Erro |
|-------|-------|-----------------|
| `email` | Formato de e-mail válido | `E-mail inválido` |
| `password` | Não pode ser vazio | `Informe a senha` |
| `email` + `password` | Usuário deve existir e senha deve bater | `E-mail ou senha incorretos.` |

---

## Respostas

### 200 / Redirect — Login realizado com sucesso

Sessão JWT criada via cookie e redirecionamento para `/rotinas`.

```json
{
  "success": true
}
```

### 400 — E-mail com formato inválido

```json
{
  "success": false,
  "error": "E-mail inválido"
}
```

### 400 — Senha não informada

```json
{
  "success": false,
  "error": "Informe a senha"
}
```

### 401 — Credenciais incorretas (e-mail não encontrado ou senha errada)

```json
{
  "success": false,
  "error": "E-mail ou senha incorretos."
}
```

> A mesma mensagem é retornada para e-mail inexistente e senha errada, protegendo contra enumeração de usuários.

---

## Mecanismo de Autenticação

- Senha armazenada como **hash bcrypt**
- Autenticação via **JWT** armazenado em cookie HTTP-only
- Implementado em `src/lib/auth.ts`

---

## Fonte da Implementação

Arquivo: `src/lib/actions/auth.ts`

```typescript
const LoginSchema = z.object({
  email: z.string().email("E-mail inválido"),
  password: z.string().min(1, "Informe a senha"),
});
```
