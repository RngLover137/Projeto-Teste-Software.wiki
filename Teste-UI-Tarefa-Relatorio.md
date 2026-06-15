# Relatório de Execução — Teste de Interface: Criação e Exclusão de Tarefa

## Ambiente de Testes

| Item | Valor |
|---|---|
| Ferramenta | Robot Framework |
| Biblioteca | SeleniumLibrary |
| Navegador | Google Chrome |
| Ambiente | Localhost |
| URL | http://localhost:3000/rotinas/[id] |
| Data de execução | 14/06/2026 |
| Projeto | Saúde Unida |

---

## Comando de Execução

```cmd
robot --outputdir robot/tarefa robot/tarefa/tarefa.robot
```

---

## Casos de Teste e Evidências

### CT01 — Criação válida

**Resultado esperado:** Tarefa aparece na lista do dia Segunda-feira
**Resultado obtido:** Tarefa aparece na lista do dia Segunda-feira
**Status:** ✅ Aprovado

---

### CT02 — Título vazio

**Resultado esperado:** Mensagem de erro `Título é obrigatório`
**Resultado obtido:** Mensagem de erro `Título é obrigatório`
**Status:** ✅ Aprovado

---

### CT03 — Exclusão válida

**Resultado esperado:** Tarefa removida da lista do dia correspondente
**Resultado obtido:** Tarefa removida da lista do dia correspondente
**Status:** ✅ Aprovado

---

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução:

| Arquivo | Descrição | Link |
|---|---|---|
| report.html | Resumo executivo da execução | [Abrir report.html](https://github.com/RngLover137/Projeto-Teste-Software/blob/main/robot/tarefa/report.html) |
| log.html | Log detalhado da execução | [Abrir log.html](https://github.com/RngLover137/Projeto-Teste-Software/blob/main/robot/tarefa/log.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](https://github.com/RngLover137/Projeto-Teste-Software/blob/main/robot/tarefa/output.xml) |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 3 | 3 | 0 |

---

## Conclusão

Os testes automatizados da tela de criação e exclusão de tarefa com Robot Framework e SeleniumLibrary apresentaram conformidade com os comportamentos esperados. O sistema criou corretamente as tarefas nos dias correspondentes, validou o campo obrigatório de título e realizou a exclusão adequadamente.