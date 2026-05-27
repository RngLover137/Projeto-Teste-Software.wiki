# Relatório de Execução de Testes — Interface de Criação de Tarefa

## Tela testada

`/tarefas/nova` — Tela de Criação de Tarefa do SaudeUnida

---

## Ambiente de testes

| Item | Valor |
|------|-------|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000/tarefas/nova |
| Data de execução | 26/05/2026 |

---

## Comando de execução utilizado

```bash
robot tarefa.robot
```

---

## Evidências dos Casos de Teste

| Caso de Teste | Resultado Esperado | Resultado Obtido | Status |
|---------------|-------------------|-----------------|--------|
| CT01 — Horário 00:00 (limite inferior) | Tarefa criada com sucesso | Tarefa criada com sucesso | Aprovado |
| CT02 — Horário 23:59 (limite superior) | Tarefa criada com sucesso | Tarefa criada com sucesso | Aprovado |
| CT03 — Horário 24:00 (acima do limite) | Horário inválido | Horário inválido | Aprovado |
| CT04 — Horário 08:60 (minutos inválidos) | Horário inválido | Horário inválido | Aprovado |

---

## Arquivos de Evidência da Execução

| Arquivo | Descrição | Link |
|---------|-----------|------|
| report.html | Resumo executivo da execução | [Abrir report.html](../tests/tarefa/report.html) |
| log.html | Log detalhado da execução | [Abrir log.html](../tests/tarefa/log.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](../tests/tarefa/output.xml) |

---

## Resumo dos resultados

| Total de testes | Aprovados | Reprovados |
|-----------------|-----------|------------|
| 4 | 4 | 0 |

---

## Conclusão

Os testes automatizados sobre a tela de criação de tarefa com a técnica de Valor de Borda no campo horário apresentaram conformidade com o comportamento esperado. O sistema aceitou corretamente os horários nos limites válidos (`00:00` e `23:59`) e rejeitou os valores fora do intervalo (`24:00` e `08:60`).
