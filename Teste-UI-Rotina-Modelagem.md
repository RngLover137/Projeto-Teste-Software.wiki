# Modelagem de Teste de Interface — Tabela de Decisão

## Interface

`http://localhost:3000/rotinas/[id]`

---

## Tabela de Decisão — Edição de Rotina

| Condição / Regra | CT01 | CT02 | CT03 |
|---|---|---|---|
| Usuário autenticado | S | N | S |
| Usuário é administrador | S | - | N |
| Nome preenchido | S | - | - |
| **Resultado esperado** | **Rotina atualizada com sucesso** | **Redirecionamento para login** | **Botão editar não disponível** |

## Tabela de Decisão — Exclusão de Rotina

| Condição / Regra | CT04 | CT05 | CT06 |
|---|---|---|---|
| Usuário autenticado | S | N | S |
| Usuário é administrador | S | - | N |
| **Resultado esperado** | **Redirecionamento para /rotinas** | **Redirecionamento para login** | **Botão apagar não disponível** |

---

## Casos de Teste Derivados

### CT01 — Edição válida

| Campo | Valor |
|---|---|
| Nome | Rotina Editada |
| Descrição | Nova descrição |

**Resultado esperado:** Rotina atualizada com sucesso, nome alterado na tela.

---

### CT02 — Edição sem autenticação

| Campo | Valor |
|---|---|
| Ação | Acessar `/rotinas/[id]` sem estar logada |

**Resultado esperado:** Redirecionamento para página de login.

---

### CT03 — Edição sem permissão

| Campo | Valor |
|---|---|
| Papel do usuário | viewer ou editor |

**Resultado esperado:** Botão **Editar** não visível na tela.

---

### CT04 — Exclusão válida

| Campo | Valor |
|---|---|
| Papel do usuário | admin |
| Ação | Clicar em **Apagar** e confirmar |

**Resultado esperado:** Redirecionamento para `/rotinas`, rotina removida da lista.

---

### CT05 — Exclusão sem autenticação

| Campo | Valor |
|---|---|
| Ação | Acessar `/rotinas/[id]` sem estar logada |

**Resultado esperado:** Redirecionamento para página de login.

---

### CT06 — Exclusão sem permissão

| Campo | Valor |
|---|---|
| Papel do usuário | viewer ou editor |

**Resultado esperado:** Botão **Apagar** não visível na tela.