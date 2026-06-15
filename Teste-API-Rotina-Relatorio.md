# Relatório de Execução — Teste de Interface: Edição e Exclusão de Rotina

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
robot --outputdir robot/rotina robot/rotina/rotina.robot
```

---

## Casos de Teste e Evidências

### CT01 — Edição válida

**Resultado esperado:** Rotina atualizada com sucesso, nome alterado na tela
**Resultado obtido:** Rotina atualizada com sucesso, nome alterado na tela
**Status:** ✅ Aprovado

---

### CT02 — Cancelar edição

**Resultado esperado:** Modal fechado sem alterações
**Resultado obtido:** Modal fechado sem alterações
**Status:** ✅ Aprovado

---

### CT03 — Exclusão válida

**Resultado esperado:** Redirecionamento para `/rotinas`
**Resultado obtido:** Redirecionamento para `/rotinas`
**Status:** ✅ Aprovado

---

## Arquivos de Evidência da Execução

Os arquivos abaixo foram gerados automaticamente pelo Robot Framework após a execução:

| Arquivo | Descrição | Link |
|---|---|---|
| report.html | Resumo executivo da execução | [Abrir report.html](https://github.com/RngLover137/Projeto-Teste-Software/blob/main/robot/rotina/report.html) |
| log.html | Log detalhado da execução | [Abrir log.html](https://github.com/RngLover137/Projeto-Teste-Software/blob/main/robot/rotina/log.html) |
| output.xml | Resultado bruto da execução | [Abrir output.xml](https://github.com/RngLover137/Projeto-Teste-Software/blob/main/robot/rotina/output.xml) |

---

## Resumo dos Resultados

| Total de testes | Aprovados | Reprovados |
|---|---|---|
| 3 | 3 | 0 |

---

## Conclusão

Os testes automatizados da tela de edição e exclusão de rotina com Robot Framework e SeleniumLibrary apresentaram conformidade com os comportamentos esperados. O sistema atualizou corretamente os dados da rotina e realizou a exclusão com redirecionamento adequado para a lista de rotinas.