# Relatório de Execução — Teste de Interface 2: Tela de Cadastro

## Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | `http://localhost:3000/cadastro` |
| Data de execução | 12/06/2026 |
| Projeto | Saúde Unida |

---

## Comando de Execução

```bash
robot teste_ui_2_cadastro.robot
```

---

## Casos de Teste e Evidências

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|--------------------|-----------------|--------|
| CT01 — Cadastro válido | Redirect para `/rotinas` | Redirect para `/rotinas` | ✅ Aprovado |
| CT02 — Nome muito curto | Mensagem: Nome deve ter ao menos 2 caracteres | Mensagem: Nome deve ter ao menos 2 caracteres | ✅ Aprovado |
| CT03 — E-mail inválido | Mensagem: E-mail inválido | Mensagem: E-mail inválido | ✅ Aprovado |
| CT04 — Senha curta | Mensagem: Senha deve ter ao menos 6 caracteres | Mensagem: Senha deve ter ao menos 6 caracteres | ✅ Aprovado |
| CT05 — E-mail duplicado | Mensagem: Este e-mail já está cadastrado. | Mensagem: Este e-mail já está cadastrado. | ✅ Aprovado |

---

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução:

| Arquivo | Descrição | Link |
|---------|-----------|------|
| `report.html` | Resumo executivo da execução | [Abrir report.html](../results/cadastro/report.html) |
| `log.html` | Log detalhado da execução | [Abrir log.html](../results/cadastro/log.html) |
| `output.xml` | Resultado bruto da execução | [Abrir output.xml](../results/cadastro/output.xml) |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 5 | 5 | 0 |

---

## Conclusão

Os testes automatizados da tela de cadastro com Robot Framework e SeleniumLibrary apresentaram conformidade com os comportamentos esperados. A interface valida corretamente todos os campos (nome, e-mail e senha), exibe mensagens de erro específicas para cada tipo de entrada inválida e impede cadastro duplicado de e-mails já existentes.
