# Modelagem de Casos de Teste

---

## Modelo de Caso de Teste

### Identificação
- ID do Teste:
- Tipo: (Aceite / Controle de Falha)
- Técnica: (Partição de Equivalência / Valor de Borda / Tabela de Decisão)

### Descrição
Breve descrição do objetivo do teste.

### Requisito(s) Relacionado(s)
Ex: R1, R2...

### Modo(s) de Falha Relacionado(s)
Ex: F1, F2...

### Pré-condições
Condições necessárias antes da execução.

### Entradas
Dados utilizados no teste.

### Passos
1. 
2. 
3. 

### Resultado Esperado
Comportamento esperado do sistema.

### Resultado Obtido
(Preenchido após execução)

### Status
(P, C, I, A, R)

---

# Casos de Teste

---

## 🔹 Partição de Equivalência

### CT1 - Cadastro válido
- **ID:** T1  
- **Tipo:** Aceite  
- **Técnica:** Partição de Equivalência  

**Descrição:** Validar cadastro com dados válidos  
**Requisito:** R1  

**Entradas:** Dados completos e válidos  

**Passos:**
1. Inserir dados válidos  
2. Submeter cadastro  

**Resultado Esperado:** Cadastro realizado com sucesso  

---

### CT2 - Cadastro inválido
- **ID:** TF1  
- **Tipo:** Controle de Falha  
- **Técnica:** Partição de Equivalência  

**Descrição:** Validar rejeição de dados inválidos  
**Requisito:** R1  
**Modo de Falha:** F1  

**Entradas:** Campos vazios ou inválidos  

**Passos:**
1. Inserir dados inválidos  
2. Submeter cadastro  

**Resultado Esperado:** Sistema rejeita cadastro  

---

## 🔹 Valor de Borda

### CT3 - Horário limite válido
- **ID:** T2  
- **Tipo:** Aceite  
- **Técnica:** Valor de Borda  

**Descrição:** Validar criação de tarefa no limite permitido  
**Requisito:** R2  

**Entradas:** Horário mínimo e máximo permitido  

**Passos:**
1. Criar tarefa no horário limite  

**Resultado Esperado:** Tarefa aceita  

---

### CT4 - Horário inválido
- **ID:** TF2  
- **Tipo:** Controle de Falha  
- **Técnica:** Valor de Borda  

**Descrição:** Validar rejeição de horário fora do limite  
**Requisito:** R2  
**Modo de Falha:** F2  

**Entradas:** Horário fora do intervalo válido  

**Passos:**
1. Inserir horário inválido  

**Resultado Esperado:** Sistema rejeita tarefa  

---

## 🔹 Tabela de Decisão

### CT5 - Envio de notificação
- **ID:** T3  
- **Tipo:** Aceite  
- **Técnica:** Tabela de Decisão  

**Descrição:** Validar envio de notificação em condições válidas  
**Requisito:** R4  

**Condições:**
- Tarefa ativa  
- Horário correto  

**Resultado Esperado:** Notificação enviada  

---

### CT6 - Acesso não autorizado
- **ID:** TF3  
- **Tipo:** Controle de Falha  
- **Técnica:** Tabela de Decisão  

**Descrição:** Validar bloqueio de acesso indevido  
**Requisito:** R6  
**Modo de Falha:** F5  

**Condições:**
- Usuário sem permissão  

**Resultado Esperado:** Acesso negado  

---