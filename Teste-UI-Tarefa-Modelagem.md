# Modelagem de Teste de Interface — Tabela de Decisão

## Interface

`http://localhost:3000/rotinas/[id]`

---

## Tabela de Decisão — Criação de Tarefa

| Condição / Regra | CT01 | CT02 | CT03 | CT04 |
|---|---|---|---|---|
| Usuário autenticado | S | N | S | S |
| Usuário com permissão (admin/editor) | S | - | N | S |
| Título preenchido | S | - | - | N |
| **Resultado esperado** | **Tarefa criada com sucesso** | **Redirecionamento para login** | **Botão + Tarefa não disponível** | **Título é obrigatório** |

## Tabela de Decisão — Exclusão de Tarefa

| Condição / Regra | CT05 | CT06 | CT07 |
|---|---|---|---|
| Usuário autenticado | S | N | S |
| Usuário com permissão (admin/editor) | S | - | N |
| **Resultado esperado** | **Tarefa removida com sucesso** | **Redirecionamento para login** | **Opção de excluir não disponível** |

---

## Casos de Teste Derivados

### CT01 — Criação válida

| Campo | Valor |
|---|---|
| Título | Tomar remédio da pressão |
| Descrição | Remédio em jejum |
| Dia da semana | Segunda-feira |
| Tempo estimado | 5 minutos |

**Resultado esperado:** Tarefa aparece na lista do dia Segunda-feira.

---

### CT02 — Criação sem autenticação

| Campo | Valor |
|---|---|
| Ação | Acessar `/rotinas/[id]` sem estar logada |

**Resultado esperado:** Redirecionamento para página de login.

---

### CT03 — Criação sem permissão

| Campo | Valor |
|---|---|
| Papel do usuário | viewer |

**Resultado esperado:** Botão **+ Tarefa** não visível na tela.

---

### CT04 — Título vazio

| Campo | Valor |
|---|---|
| Título | (vazio) |
| Dia da semana | Segunda-feira |

**Resultado esperado:** Mensagem de erro `Título é obrigatório`.

---

### CT05 — Exclusão válida

| Campo | Valor |
|---|---|
| Papel do usuário | admin ou editor |
| Ação | Clicar no botão de excluir a tarefa |

**Resultado esperado:** Tarefa removida da lista do dia correspondente.

---

### CT06 — Exclusão sem autenticação

| Campo | Valor |
|---|---|
| Ação | Acessar `/rotinas/[id]` sem estar logada |

**Resultado esperado:** Redirecionamento para página de login.

---

### CT07 — Exclusão sem permissão

| Campo | Valor |
|---|---|
| Papel do usuário | viewer |

**Resultado esperado:** Opção de excluir tarefa não visível na tela.