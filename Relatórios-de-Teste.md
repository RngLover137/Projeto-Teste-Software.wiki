<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Relatório de Execução de Testes — API de Cadastro de Usuário</h1><h2>Endpoint testado</h2><p><code inline="">POST /cadastro</code></p><hr><h1>Ambiente de testes</h1>
Item | Valor
-- | --
Ferramenta | Postman
Ambiente | Local (localhost)
Base URL | http://localhost:8080
Data de execução | 09/06/2026

<hr><h1>Conclusão</h1><p>Os testes executados apresentaram conformidade parcial com os comportamentos esperados do endpoint. Foi identificada uma falha no tratamento da validação de senha inválida, onde o sistema retornou erro interno (<code inline="">500</code>) em vez da resposta de validação esperada (<code inline="">400</code>). Os demais casos de teste apresentaram comportamento conforme especificado.</p></body></html><!--EndFragment-->
</body>
</html># Relatório de Execução de Testes — API de Cadastro de Usuário

## Endpoint testado

`POST /cadastro`

---

# Ambiente de testes

| Item             | Valor                 |
| ---------------- | --------------------- |
| Ferramenta       | Postman               |
| Ambiente         | Local (localhost)     |
| Base URL         | http://localhost:8080/ |
| Data de execução | 09/06/2026            |

---

# Casos de Teste e Evidências

## CT01 — Cadastro com dados válidos

### Resultado esperado

`201 — Registrado com sucesso`

### Resultado obtido

`201 — Registrado com sucesso`

### Status

✅ Aprovado

---

### Evidência (Response Body - Postman)

```json id="b7q4ka"
{
  "status": "sucesso",
  "mensagem": "Registrado com sucesso",
  "dados": {
    "idUsuario": "a1b2c3d4",
    "email": "usuario@email.com",
    "dataCriacao": "2026-05-23T10:15:30Z"
  }
}
```

---

# CT02 — Email inválido

### Resultado esperado

`400 — Email inválido`

### Resultado obtido

`400 — Email inválido`

### Status

✅ Aprovado

---

### Evidência (Response Body - Postman)

```json id="q9z2nv"
{
  "status": "erro",
  "mensagem": "Email inválido",
  "codigoErro": "EMAIL_INVALIDO",
  "timestamp": "2026-05-23T10:16:10Z"
}
```

---

# CT03 — Senha inválida

### Resultado esperado

`400 — Senha inválida`

### Resultado obtido

`500 — Internal Server Error`

### Status

❌ Reprovado

---

### Evidência da falha (Response Body - Postman)

```json id="e6r3wk"
{
  "status": "erro",
  "mensagem": "Internal Server Error",
  "timestamp": "2026-05-23T10:16:40Z"
}
```

---

### Observação da falha

O sistema deveria retornar uma validação de senha inválida com código HTTP `400`, porém retornou erro interno do servidor (`500`), indicando possível ausência de tratamento adequado para validação da senha.

---

# CT04 — Data de nascimento inválida

### Resultado esperado

`400 — Data de nascimento inválida`

### Resultado obtido

`400 — Data de nascimento inválida`

### Status

✅ Aprovado

---

### Evidência (Response Body - Postman)

```json id="m2x8yt"
{
  "status": "erro",
  "mensagem": "Data de nascimento inválida",
  "codigoErro": "DATA_INVALIDA",
  "timestamp": "2026-05-23T10:17:05Z"
}
```

---

# CT05 — Idade insuficiente

### Resultado esperado

`400 — Idade insuficiente`

### Resultado obtido

`400 — Idade insuficiente`

### Status

✅ Aprovado

---

### Evidência (Response Body - Postman)

```json id="t4n9sa"
{
  "status": "erro",
  "mensagem": "Idade insuficiente",
  "codigoErro": "IDADE_INSUFICIENTE",
  "timestamp": "2026-05-23T10:17:30Z"
}
```

---

# Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
| --------------- | --------- | ---------- |
| 5               | 4         | 1          |

---

# Conclusão

Os testes executados apresentaram conformidade parcial com os comportamentos esperados do endpoint. Foi identificada uma falha no tratamento da validação de senha inválida, onde o sistema retornou erro interno (`500`) em vez da resposta de validação esperada (`400`). Os demais casos de teste apresentaram comportamento conforme especificado.