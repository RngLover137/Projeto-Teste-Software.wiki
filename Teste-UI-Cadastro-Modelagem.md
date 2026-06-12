# Teste de Interface 2 — Tela de Cadastro: Modelagem

## Tela Testada

`/cadastro` — Tela de cadastro do sistema **Saúde Unida**

---

## Campos da Interface

| Campo | ID HTML | Tipo |
|-------|---------|------|
| Nome completo | `name` | `input[type=text]` |
| E-mail | `email` | `input[type=email]` |
| Senha | `password` | `input[type=password]` |
| Botão Criar conta | `button[type=submit]` | `button` |
| Mensagem de erro | `div.bg-red-50` | `div` (visível apenas em erro) |

---

## Técnica: Particionamento de Equivalência

### Campo analisado: Nome (`name`)

Regra: `z.string().min(2, "Nome deve ter ao menos 2 caracteres")`

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P1 | Nome inválido (muito curto) | Nome com menos de 2 caracteres | `Nome deve ter ao menos 2 caracteres` |
| P2 | Nome válido | Nome com 2 ou mais caracteres | Cadastro prossegue (verificando demais campos) |

### Campo analisado: E-mail (`email`)

Regra: `z.string().email("E-mail inválido")`

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P3 | E-mail inválido | E-mail sem `@` ou formato incorreto | `E-mail inválido` |
| P4 | E-mail válido | E-mail com formato correto | Cadastro prossegue |

### Campo analisado: Senha (`password`)

Regra: `z.string().min(6, "Senha deve ter ao menos 6 caracteres")`

| Índice | Partição | Descrição | Resultado Esperado |
|--------|----------|-----------|-------------------|
| P5 | Senha inválida | Senha com menos de 6 caracteres | `Senha deve ter ao menos 6 caracteres` |
| P6 | Senha válida | Senha com 6 ou mais caracteres | Cadastro realizado |

---

## Casos de Teste Derivados

### CT01 — Cadastro com todos os dados válidos (P2 + P4 + P6)

| Campo | Valor |
|-------|-------|
| Nome | `Ana Costa` |
| E-mail | `ana@email.com` |
| Senha | `minhasenha` |

**Resultado esperado:** Usuário redirecionado para `/rotinas`

---

### CT02 — Nome muito curto (P1)

| Campo | Valor |
|-------|-------|
| Nome | `A` |
| E-mail | `ana@email.com` |
| Senha | `minhasenha` |

**Resultado esperado:** Mensagem `Nome deve ter ao menos 2 caracteres`

---

### CT03 — E-mail com formato inválido (P3)

| Campo | Valor |
|-------|-------|
| Nome | `Ana Costa` |
| E-mail | `anaemail.com` |
| Senha | `minhasenha` |

**Resultado esperado:** Mensagem `E-mail inválido`

---

### CT04 — Senha curta demais (P5)

| Campo | Valor |
|-------|-------|
| Nome | `Ana Costa` |
| E-mail | `ana2@email.com` |
| Senha | `123` |

**Resultado esperado:** Mensagem `Senha deve ter ao menos 6 caracteres`

---

### CT05 — E-mail já cadastrado

| Campo | Valor |
|-------|-------|
| Nome | `Ana Costa` |
| E-mail | `ana@email.com` (já cadastrado) |
| Senha | `minhasenha` |

**Resultado esperado:** Mensagem `Este e-mail já está cadastrado.`

---

## Resumo dos Casos de Teste

| ID | Partições | Entrada Principal | Resultado Esperado |
|----|-----------|-------------------|-------------------|
| CT01 | P2+P4+P6 | Todos válidos | Cadastro com sucesso |
| CT02 | P1 | Nome com 1 char | Erro: nome curto |
| CT03 | P3 | E-mail sem @ | Erro: e-mail inválido |
| CT04 | P5 | Senha com 3 chars | Erro: senha curta |
| CT05 | P4+P6 (duplicado) | E-mail já existe | Erro: e-mail duplicado |
