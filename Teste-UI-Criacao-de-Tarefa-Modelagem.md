# Modelagem de Teste de Interface — Valor de Borda

## Tela testada

`/tarefas/nova` — Tela de Criação de Tarefa do SaudeUnida

---

## Técnica: Valor de Borda — Campo Horário

A técnica de Valor de Borda é aplicada sobre o campo `horario` da tela de criação de tarefa. O horário deve estar no formato `HH:MM` dentro do intervalo válido `00:00` a `23:59`. Os valores de borda testados são os limites inferior e superior do intervalo, além de valores imediatamente fora desses limites.

---

## Valores de Borda — Campo Horário

| Índice | Valor | Descrição | Resultado Esperado |
|--------|-------|-----------|-------------------|
| VB1 | `00:00` | Limite inferior válido | Tarefa criada com sucesso |
| VB2 | `23:59` | Limite superior válido | Tarefa criada com sucesso |
| VB3 | `24:00` | Acima do limite superior | Horário inválido |
| VB4 | `08:60` | Minutos acima do limite | Horário inválido |

---

## Casos de Teste

### CT01 — VB1: Horário no limite inferior (00:00)

| Campo | Valor |
|-------|-------|
| Título | `Verificar sinais vitais` |
| Tipo | `outro` |
| Horário | `00:00` |

**Resultado esperado:** Mensagem "Tarefa criada com sucesso" exibida na tela.

---

### CT02 — VB2: Horário no limite superior (23:59)

| Campo | Valor |
|-------|-------|
| Título | `Administrar medicamento noturno` |
| Tipo | `medicacao` |
| Horário | `23:59` |

**Resultado esperado:** Mensagem "Tarefa criada com sucesso" exibida na tela.

---

### CT03 — VB3: Hora acima do limite (24:00)

| Campo | Valor |
|-------|-------|
| Título | `Verificar sinais vitais` |
| Tipo | `outro` |
| Horário | `24:00` |

**Resultado esperado:** Mensagem "Horário inválido" exibida na tela.

---

### CT04 — VB4: Minutos acima do limite (08:60)

| Campo | Valor |
|-------|-------|
| Título | `Verificar sinais vitais` |
| Tipo | `outro` |
| Horário | `08:60` |

**Resultado esperado:** Mensagem "Horário inválido" exibida na tela.
