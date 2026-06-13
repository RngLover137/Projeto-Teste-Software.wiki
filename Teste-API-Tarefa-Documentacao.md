# Documentação do Endpoint — Criação e Exclusão de Tarefa

## Endpoint

`POST /api/rotinas/[id]/tarefas`

`DELETE /api/tarefas/[id]`

---

## Descrição

Responsável pela criação e exclusão de tarefas dentro de uma rotina. Apenas usuários com papel de **administrador** ou **editor** podem realizar essas operações.

---

## Requisição

### Headers

| Key | Value |
|---|---|
| `Content-Type` | `application/json` |
| `Cookie` | `su_session=<seu_token>` |

### Body (JSON) — Criação

```json
{
  "title": "string",
  "description": "string (opcional)",
  "weekday": "monday | tuesday | wednesday | thursday | friday | saturday | sunday",
  "estimatedMinutes": "number (opcional)"
}
```

### Body (JSON) — Exclusão

Não requer body. Apenas o `id` da tarefa na URL.

### Regras de Validação

| Campo | Regra | Mensagem de Erro |
|---|---|---|
| `title` | Mínimo de 1 caractere | `Título é obrigatório` |
| `weekday` | Deve ser um dia válido | `Invalid enum value` |
| `session` | Usuário deve estar autenticado | `Não autenticado.` |
| `role` | Usuário deve ser admin ou editor | `Você não tem permissão para criar tarefas.` |
| `role` | Usuário deve ser admin ou editor | `Você não tem permissão para apagar tarefas.` |

---

## Respostas

### 200 — Tarefa criada com sucesso

```json
{
  "success": true,
  "message": "Tarefa criada."
}
```

### 200 — Tarefa excluída com sucesso

```json
{
  "success": true,
  "message": "Tarefa removida."
}
```

### 400 — Título inválido

```json
{
  "success": false,
  "error": "Título é obrigatório"
}
```

### 401 — Não autenticado

```json
{
  "success": false,
  "error": "Não autenticado."
}
```

### 403 — Sem permissão para criar

```json
{
  "success": false,
  "error": "Você não tem permissão para criar tarefas."
}
```

### 403 — Sem permissão para excluir

```json
{
  "success": false,
  "error": "Você não tem permissão para apagar tarefas."
}
```

---

## Mecanismo de Autenticação

- Autenticação via **JWT** armazenado em cookie HTTP-only (`su_session`)
- Apenas membros com papel `admin` ou `editor` podem criar e excluir tarefas
- Implementado em `src/lib/auth.ts`

---

## Fonte da Implementação

Arquivo: `src/lib/actions/tasks.ts`

```ts
const TaskSchema = z.object({
  title: z.string().min(1, "Título é obrigatório"),
  description: z.string().optional(),
  weekday: z.enum([
    "monday","tuesday","wednesday","thursday","friday","saturday","sunday",
  ]),
  estimatedMinutes: z.coerce.number().optional(),
});
```