# Monitoramento: Rastreabilidade
_Heitor Alves Rebouças_

## Identificação

### Requisitos
- R1: Cadastro de usuários  
- R2: Gestão de rotina  
- R3: Registro de ocorrências  
- R4: Alertas e notificações  
- R5: Suporte ao familiar  
- R6: Proteção de dados  

### Modos de Falha
- F1: Falha no cadastro de usuário  
- F2: Tarefa sem responsável  
- F3: Perda de dados  
- F4: Notificação não enviada  
- F5: Acesso não autorizado  

---

## Matriz de Rastreabilidade

| Teste | R1 | R2 | R3 | R4 | R5 | R6 | F1 | F2 | F3 | F4 | F5 |
|------|----|----|----|----|----|----|----|----|----|----|----|
| T1 | A | - | - | - | - | A | - | - | - | - | C |
| T2 | - | A | - | - | C | - | - | C | - | - | - |
| T3 | - | - | I | - | - | - | - | - | C | - | - |
| T4 | - | - | - | A | - | - | - | - | - | C | - |
| T5 | - | - | - | - | A | A | - | - | - | - | C |
| TF1 | - | - | - | - | - | - | I | - | - | - | - |
| TF2 | - | - | - | - | - | - | - | A | - | - | - |
| TF3 | - | - | - | - | - | - | - | - | C | - | - |
| TF4 | - | - | - | - | - | - | - | - | - | R | - |
| TF5 | - | - | - | - | - | - | - | - | - | - | P |

---

## Legenda

- P: Pendente  
- C: Em construção  
- I: Implementado  
- A: Aprovado  
- R: Reprovado  
- -: Não se aplica 

---

_Lucas Ferreira de Oliveira_

### Requisitos (continuação)
- R1: Cadastro de usuários
- R2: Gestão de rotina
- R3: Registro de ocorrências
- R4: Alertas e notificações
- R5: Suporte ao familiar
- R6: Proteção de dados

### Modos de Falha (continuação — Seu Nome)
- F6: Troca aceita sem confirmação do novo responsável
- F7: Tarefa duplicada na agenda
- F8: Leitura de dado de saúde com atraso
- F9: Relatório gerado com dados incompletos
- F10: Usuário visualiza dados sem vínculo ativo

### Testes de Aceite (Seu Nome)
- T6: Verificar troca de turno com confirmação bilateral
- T7: Verificar bloqueio de tarefa em conflito de horário
- T8: Verificar exibição de dado de saúde em tempo real
- T9: Verificar geração de relatório com intervalo válido
- T10: Verificar que apenas usuários vinculados acessam dados do assistido

---

| Teste | R1 | R2 | R3 | R4 | R5 | R6 | F6 | F7 | F8 | F9 | F10 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| T6  | - | A | - | - | - | - | A | - | - | - | - |
| T7  | - | A | - | - | - | - | - | A | - | - | - |
| T8  | - | - | - | - | - | - | - | - | P | - | - |
| T9  | - | - | - | - | A | - | - | - | - | A | - |
| T10 | - | - | - | - | - | A | - | - | - | - | A |
| TF6 | - | - | - | - | - | - | P | - | - | - | - |
| TF7 | - | - | - | - | - | - | - | C | - | - | - |
| TF8 | - | - | - | - | - | - | - | - | P | - | - |
| TF9 | - | - | - | - | - | - | - | - | - | P | - |
| TF10| - | - | - | - | - | - | - | - | - | - | P |

---

## Legenda

- P: Pendente  
- C: Em construção  
- I: Implementado  
- A: Aprovado  
- R: Reprovado  
- -: Não se aplica 