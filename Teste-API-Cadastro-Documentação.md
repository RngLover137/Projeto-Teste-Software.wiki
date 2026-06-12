# Documentação do Endpoint — Cadastro de Usuário

## Endpoint

```
POST /cadastro
```

> No projeto **Saúde Unida** (Next.js), este endpoint é implementado como um **Server Action** (`registerAction`) chamado a partir da página `/cadastro`. Para fins de teste via Postman, é possível chamar a rota diretamente ou simular a action conforme descrito na seção de implementação.

---

## Descrição

Responsável pelo cadastro de novos usuários no sistema Saúde Unida. Valida nome, e-mail e senha, verifica duplicidade de e-mail e cria o usuário no banco de dados.

---

## Requisição

### Headers

| Key | Value |
|-----|-------|
| `Content-Type` | `application/json` |

### Body (JSON)

```json
{
  "name": "string",
  "email": "string",
  "password": "string"
}
```

### Regras de Validação

| Campo | Regra | Mensagem de Erro |
|-------|-------|-----------------|
| `name` | Mínimo 2 caracteres | `Nome deve ter ao menos 2 caracteres` |
| `email` | Formato de e-mail válido | `E-mail inválido` |
| `password` | Mínimo 6 caracteres | `Senha deve ter ao menos 6 caracteres` |
| `email` | Não pode já estar cadastrado | `Este e-mail já está cadastrado.` |

---

## Respostas

### 200 / Redirect — Cadastro realizado com sucesso

Quando todos os dados são válidos e o e-mail não está duplicado, o usuário é criado, uma sessão JWT é gerada e ocorre redirecionamento para `/rotinas`.

```json
{
  "success": true
}
```

### 400 — Nome inválido

```json
{
  "success": false,
  "error": "Nome deve ter ao menos 2 caracteres"
}
```

### 400 — E-mail inválido

```json
{
  "success": false,
  "error": "E-mail inválido"
}
```

### 400 — Senha inválida

```json
{
  "success": false,
  "error": "Senha deve ter ao menos 6 caracteres"
}
```

### 409 — E-mail já cadastrado

```json
{
  "success": false,
  "error": "Este e-mail já está cadastrado."
}
```

---

## Fonte da Implementação

Arquivo: `src/lib/actions/auth.ts`

```typescript
const RegisterSchema = z.object({
  name: z.string().min(2, "Nome deve ter ao menos 2 caracteres"),
  email: z.string().email("E-mail inválido"),
  password: z.string().min(6, "Senha deve ter ao menos 6 caracteres"),
});
```
