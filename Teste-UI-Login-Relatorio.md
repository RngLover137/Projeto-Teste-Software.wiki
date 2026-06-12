# Relatório de Execução — Teste de Interface 1: Tela de Login

## Ambiente de Testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | `http://localhost:3000/login` |
| Data de execução | 12/06/2026 |
| Projeto | Saúde Unida |

---

## Comando de Execução

```bash
robot teste_ui_1_login.robot
```

---

## Casos de Teste e Evidências

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|--------------------|-----------------|--------|
| CT01 — Login válido | Redirect para `/rotinas` | Redirect para `/rotinas` | ✅ Aprovado |
| CT02 — E-mail inválido | Mensagem: E-mail inválido | Mensagem: E-mail inválido | ✅ Aprovado |
| CT03 — Senha em branco | Mensagem: Informe a senha | Mensagem: Informe a senha | ✅ Aprovado |
| CT04 — Credenciais erradas | Mensagem: E-mail ou senha incorretos. | Mensagem: E-mail ou senha incorretos. | ✅ Aprovado |

---

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução:

| Arquivo | Descrição | Link |
|---------|-----------|------|
| `report.html` | Resumo executivo da execução | [Abrir report.html](../results/login/report.html) |
| `log.html` | Log detalhado da execução | [Abrir log.html](../results/login/log.html) |
| `output.xml` | Resultado bruto da execução | [Abrir output.xml](../results/login/output.xml) |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4 | 4 | 0 |

---

## Conclusão

Os testes automatizados da tela de login com Robot Framework e SeleniumLibrary apresentaram conformidade com os comportamentos esperados. A interface responde corretamente a entradas inválidas exibindo mensagens de erro específicas e, em caso de sucesso, redireciona o usuário para a área autenticada do sistema.
