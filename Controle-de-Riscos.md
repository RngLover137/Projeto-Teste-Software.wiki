# Ações de Controle Baseadas em Testes

***

_Heitor Alves_
## 1. Teste de Autenticação
- **Descrição:** Validar login com credenciais corretas, incorretas e vazias.  
- **Modo de falha relacionado:** Falha no login  

## 2. Teste de Integridade de Dados
- **Descrição:** Inserir, alterar e recuperar dados verificando consistência.  
- **Modo de falha relacionado:** Perda de dados  

## 3. Teste de Responsividade
- **Descrição:** Avaliar interface em diferentes resoluções e dispositivos.  
- **Modo de falha relacionado:** Interface não responsiva  

## 4. Testes Unitários (Lógica)
- **Descrição:** Validar funções críticas com entradas conhecidas.  
- **Modo de falha relacionado:** Cálculo incorreto  

## 5. Teste de Segurança
- **Descrição:** Simular acessos indevidos e validar permissões.  
- **Modo de falha relacionado:** Acesso não autorizado  

## 6. Teste de Integração com API
- **Descrição:** Simular falha da API e validar comportamento do sistema.  
- **Modo de falha relacionado:** Falha de integração  

## 7. Teste de Persistência
- **Descrição:** Validar salvamento em condições normais e de falha (queda, timeout).  
- **Modo de falha relacionado:** Dados não salvos 

***
 
---

_Lucas Ferreira de Oliveira_

### Modos de falha cobertos

- **F6:** Troca aceita sem confirmação → TF6
- **F7:** Tarefa duplicada na agenda → TF7
- **F8:** Leitura de dado de saúde com atraso → TF8
- **F9:** Relatório gerado com dados incompletos → TF9
- **F10:** Usuário visualiza dados sem vínculo → TF10

### Ações de Controle Baseadas em Testes

**TF6 — Teste de confirmação de troca de turno**
- Descrição: Simular uma troca de turno sem que o novo responsável confirme o aceite; verificar se o sistema bloqueia a troca e mantém o responsável original.
- Modo de falha controlado: F6 — Troca aceita sem confirmação do novo responsável.

**TF7 — Teste de conflito de tarefa na agenda**
- Descrição: Tentar cadastrar duas tarefas no mesmo horário para o mesmo assistido; verificar se o sistema detecta o conflito e impede o cadastro duplicado.
- Modo de falha controlado: F7 — Tarefa duplicada na agenda.

**TF8 — Teste de dado de saúde com sincronização atrasada**
- Descrição: Simular falha de comunicação com dispositivo de saúde e verificar se o sistema exibe alerta de dado desatualizado ao invés de apresentar o valor antigo como atual.
- Modo de falha controlado: F8 — Leitura de dado de saúde com atraso.

**TF9 — Teste de integridade do intervalo de relatório**
- Descrição: Solicitar geração de relatório com intervalo de datas inválido (data fim anterior à data início); verificar se o sistema bloqueia a geração e exibe mensagem de erro.
- Modo de falha controlado: F9 — Relatório gerado com dados incompletos.

**TF10 — Teste de acesso sem vínculo ativo**
- Descrição: Tentar acessar o perfil de um assistido com um usuário sem vínculo cadastrado; verificar se o sistema nega o acesso mesmo para operações de leitura.
- Modo de falha controlado: F10 — Usuário visualiza dados de paciente sem vínculo.