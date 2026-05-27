# Relatório de Execução de Testes — Interface de Login

## Tela testada

`/login` — Tela de Login do SaudeUnida

---

## Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000/login |
| Data de execução | 26/05/2026 |

---

## Comando de execução utilizado

```bash
robot login.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|-----------------|--------|
| CT01 — Email formato inválido | Email inválido | Email inválido | Aprovado |
| CT02 — Email não cadastrado | Email ou senha incorretos | Email ou senha incorretos | Aprovado |
| CT03 — Credenciais válidas | Login realizado com sucesso | Login realizado com sucesso | Aprovado |

---

## Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](../tests/login/report.html) |
| log.html | Log detalhado da execução | [Abrir log.html](../tests/login/log.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](../tests/login/output.xml) |

---

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 3 | 3 | 0 |

---

## Conclusão

Os testes automatizados sobre a tela de login com a técnica de Particionamento de Equivalência no campo email apresentaram conformidade com o comportamento esperado. O sistema exibiu mensagens de erro corretas para emails inválidos e não cadastrados, e realizou o login com sucesso para credenciais válidas.
