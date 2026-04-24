_Heitor Alves Rebouças_
# Tabela FMEA
Função | Modo de Falha | Efeito | Causa | Severidade (S) | Ocorrência (O) | Detecção (D) | RPN | Ação
-- | -- | -- | -- | -- | -- | -- | -- | --
Cadastro de usuários | Vínculo incorreto entre usuário e assistido | Acesso indevido a dados | Falha na lógica de associação | 10 | 4 | 6 | 240 | Validar regras de vínculo
Cadastro de usuários | Falha no cadastro | Usuário não consegue acessar | Validação incorreta | 7 | 5 | 4 | 140 | Testar validação de entrada
Gestão de rotina | Tarefa sem responsável | Atividade não executada | Regra incompleta | 9 | 4 | 5 | 180 | Validar obrigatoriedade
Gestão de rotina | Horário incorreto de tarefa | Execução errada de atividade | Erro de entrada/lógica | 10 | 3 | 6 | 180 | Validar consistência
Registro de ocorrências | Perda de histórico | Falta de rastreabilidade | Falha no armazenamento | 10 | 2 | 7 | 140 | Testar persistência
Registro de ocorrências | Alteração indevida | Dados inconsistentes | Falha de acesso | 9 | 3 | 6 | 162 | Validar controle de acesso
Alertas | Notificação não enviada | Tarefa não realizada | Falha no sistema de alerta | 10 | 5 | 5 | 250 | Testar envio de alertas
Alertas | Notificação atrasada | Execução tardia | Delay no sistema | 9 | 4 | 5 | 180 | Testar tempo de resposta
Segurança | Vazamento de dados | Violação de privacidade | Falha de segurança | 10 | 2 | 8 | 160 | Testar vulnerabilidades
Integração | Dados incorretos de dispositivo | Decisão errada | Falha de integração | 10 | 3 | 7 | 210 | Testar integração
Troca de turnos | Troca não registrada | Responsabilidade perdida | Erro lógico | 8 | 4 | 5 | 160 | Validar registro
Interface | Interface confusa | Uso incorreto | UX inadequado | 6 | 6 | 3 | 108 | Testar usabilidade

# Matriz FMEA e Classificação de Riscos
Severidade ↓ / Ocorrência → | 1–3 (Baixa) | 4–6 (Média) | 7–10 (Alta)
-- | -- | -- | --
8–10 (Alta) | Médio | Alto | Crítico
5–7 (Média) | Baixo | Médio | Alto
1–4 (Baixa) | Baixo | Baixo | Médio

---



## Lucas Ferreira de Oliveira
### Tabela FMEA

| Função | Modo de Falha | Efeito | Causa | S | O | D | RPN | Ação |
|---|---|---|---|---|---|---|---|---|
| Troca de turnos | Troca aceita sem confirmação do novo responsável | Turno fica descoberto sem que ninguém saiba | Falta de validação de aceite | 9 | 4 | 5 | 180 | Implementar fluxo de confirmação bilateral |
| Gestão de rotina | Tarefa duplicada na agenda | Atividade executada duas vezes ou ignorada | Falha na verificação de conflito de horário | 7 | 5 | 4 | 140 | Validar conflito antes de salvar tarefa |
| Integração com dispositivos | Leitura de dado de saúde com atraso | Decisão clínica baseada em dado desatualizado | Falha de sincronização em tempo real | 10 | 3 | 6 | 180 | Timeout e retry com alerta de dado desatualizado |
| Relatório de atividades | Relatório gerado com dados incompletos | Familiar/especialista toma decisão sem contexto completo | Filtro de data com erro de intervalo | 8 | 4 | 5 | 160 | Validar integridade do intervalo antes de gerar |
| Controle de acesso | Usuário consegue visualizar dados de paciente sem vínculo | Violação de privacidade | Regra de vínculo não aplicada em consulta de leitura | 10 | 3 | 7 | 210 | Verificar vínculo ativo em toda operação de leitura |

**Legenda:** S = Severidade, O = Ocorrência, D = Detecção, RPN = S × O × D
