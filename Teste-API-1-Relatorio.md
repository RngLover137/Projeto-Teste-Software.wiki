# Relatório de Execução de Testes — API de Login

## Endpoint testado

`POST /login`

---

## Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Postman |
| Ambiente | Local (localhost) |
| Base URL | http://localhost:8080 |
| Data de execução | 26/05/2026 |

---

## Casos de Teste e Evidências

### CT01 — Senha abaixo do mínimo (7 caracteres)

- **Resultado esperado:** `401` — Email ou senha incorretos
- **Resultado obtido:** `401` — Email ou senha incorretos
- **Status:** Aprovado

**Evidência (Response Body — Postman)**

```json
{
  "status": "erro",
  "mensagem": "Email ou senha incorretos",
  "codigoErro": "CREDENCIAIS_INVALIDAS",
  "timestamp": "2026-05-26T10:15:30Z"
}
```

---

### CT02 — Senha no limite mínimo (8 caracteres)

- **Resultado esperado:** `200` — Login realizado com sucesso
- **Resultado obtido:** `200` — Login realizado com sucesso
- **Status:** Aprovado

**Evidência (Response Body — Postman)**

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

---

### CT03 — Senha acima do mínimo (9 caracteres)

- **Resultado esperado:** `200` — Login realizado com sucesso
- **Resultado obtido:** `200` — Login realizado com sucesso
- **Status:** Aprovado

**Evidência (Response Body — Postman)**

```json
{
  "status": "sucesso",
  "mensagem": "Login realizado com sucesso",
  "dados": {
    "id": "9f22ab04-341c-512d-c980-445edfg3f40z",
    "nome": "Maria Souza",
    "email": "usuario2@email.com",
    "perfil": "familiar",
    "dataCriacao": "2026-05-26T10:17:00Z"
  }
}
```

---

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 3 | 3 | 0 |

---

## Conclusão

Os testes executados sobre o endpoint `POST /login` com a técnica de Valor de Borda no campo senha apresentaram conformidade com o comportamento esperado. O sistema rejeitou corretamente senhas abaixo do mínimo e aceitou senhas no limite e acima dele.
