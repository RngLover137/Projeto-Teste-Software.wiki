# Documentação do Endpoint — Edição e Exclusão de Rotina

## Endpoint
`
PUT /api/rotinas/[id]
`

`
DELETE /api/rotinas/[id]
`

> No projeto **Saúde Unida** (Next.js), estes endpoints são implementados como **Server Actions** (`updateRoutineAction` e `deleteRoutineAction`) chamados a partir da página `/rotinas/[id]`.

---

## Descrição

Responsável pela atualização e exclusão de rotinas existentes. Apenas usuários com papel de **administrador** na rotina podem realizar essas operações.

---

## Requisição

### Headers

| Key | Value |
|---|---|
| `Content-Type` | `application/json` |
| `Cookie` | `su_session=<token>` |

### Body (JSON) — Atualização

```json
{
  "name": "string",
  "description": "string (opcional)"
}
```

### Body (JSON) — Exclusão

Não requer body. Apenas o `id` da rotina na URL.

### Regras de Validação

| Campo | Regra | Mensagem de Erro |
|---|---|---|
| `name` | Mínimo de 2 caracteres | `Nome deve ter ao menos 2 caracteres` |
| `session` | Usuário deve estar autenticado | `Não autenticado.` |
| `role` | Usuário deve ser administrador | `Apenas administradores podem editar a rotina.` |
| `role` | Usuário deve ser administrador | `Apenas administradores podem apagar a rotina.` |

---

## Respostas

### 200 — Rotina atualizada com sucesso

```json
{
  "success": true,
  "message": "Rotina atualizada."
}
```

### 200 / Redirect — Rotina excluída com sucesso

Redirecionamento para `/rotinas` após exclusão.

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

### 401 — Não autenticado

```json
{
  "success": false,
  "error": "Não autenticado."
}
```

### 403 — Sem permissão para editar

```json
{
  "success": false,
  "error": "Apenas administradores podem editar a rotina."
}
```

### 403 — Sem permissão para excluir

```json
{
  "success": false,
  "error": "Apenas administradores podem apagar a rotina."
}
```

---

## Mecanismo de Autenticação

- Autenticação via **JWT** armazenado em cookie HTTP-only (`su_session`)
- Apenas membros com papel `admin` podem editar ou excluir a rotina
- Implementado em `src/lib/auth.ts`

---

## Fonte da Implementação

Arquivo: `src/lib/actions/routines.ts`

```ts
const RoutineSchema = z.object({
  name: z.string().min(2, "Nome deve ter ao menos 2 caracteres"),
  description: z.string().optional(),
});
```