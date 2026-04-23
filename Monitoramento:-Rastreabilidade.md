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
| T1   | A  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  |
| T2   | -  | C  | -  | -  | -  | -  | -  | -  | -  | -  | -  |
| T3   | -  | -  | I  | -  | -  | -  | -  | -  | -  | -  | -  |
| T4   | -  | -  | -  | A  | -  | -  | -  | -  | -  | -  | -  |
| T5   | -  | -  | -  | -  | C  | A  | -  | -  | -  | -  | -  |
| TF1  | -  | -  | -  | -  | -  | -  | I  | -  | -  | -  | -  |
| TF2  | -  | -  | -  | -  | -  | -  | -  | A  | -  | -  | -  |
| TF3  | -  | -  | -  | -  | -  | -  | -  | -  | C  | -  | -  |
| TF4  | -  | -  | -  | -  | -  | -  | -  | -  | -  | R  | -  |
| TF5  | -  | -  | -  | -  | -  | -  | -  | -  | -  | -  | P  |

---

## Legenda

- P: Pendente  
- C: Em construção  
- I: Implementado  
- A: Aprovado  
- R: Reprovado  
- -: Não se aplica  