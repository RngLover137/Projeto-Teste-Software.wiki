# 1. Adaptação Funcional
Garante que o sistema contenha conjuntos de funções eficazes, completos e apropriados aos objetivos e aos usuários

> ## Critérios de Medição

> ### • Grau de Correção
> A razão entre o total de funções conformes e o total de funções
> #### Metodologia
> Mapear e classificar cada função como "conforme" (se realiza 100% do proposto), ou não conforme (se apresenta falhas ou comportamento inesperado)

> ### • Grau de Adequação 
> A razão entre o total de funções satisfatórias e o total de funções
> #### Metodologia
> Mapear e classificar cada função como "satisfatória" (se satisfaz ou apoia algum requisito), ou não satisfatória

> ### • Grau de Completude 
> A razão entre o total de requisitos satisfeitos e o total de requisitos
> #### Metodologia
> Mapear e classificar cada requisito como "satisfeito" (se foi implementado com êxito), ou "não satisfeito"

***

# 2. Compatibilidade
Permite que o sistema consiga intercambiar dados, recursos e informações de forma sustentável com dispositivos de saúde ou de monitoramento

> ## Critérios de Medição

> ### • Grau de Coexistência 
> A média harmônica entre as taxas de disponibilidade resultantes dos recursos sobre condições de estresse
>
> #### Metodologia 
> Aplicação de ferramentas de medição de consumo de recursos (ex.: gerenciador de tarefas) sobre o sistema operando ao máximo em funções, parâmetros e valores em determinado ambiente de hardware. Cada taxa de disponibilidade de recurso pode ser adquirida subtraindo a quantidade total do recurso pela quantidade em consumo pelo sistema e dividindo pela quantidade total do recurso

> ### • Grau de Interoperabilidade 
> A razão entre o total de entidades compartilhadas e o total de entidades
>
> #### Metodologia
> Mapear e classificar cada entidade do sistema como "compartilhada" (se compartilha dados com outros sistemas), ou "não compartilhada"

***

# 3. Interatividade
Torna o sistema fácil, reconhecível e convidativo para os diferentes perfis de usuários

> ## Critérios de Medição

> ### • Grau de Engajamento
> A média ponderada sobre a avaliação geral do sistema por parte dos usuários
> #### Metodologia
> Realização de pesquisas ou aplicação de questionários de avaliação

> ### • Grau de Inclusividade
> A média ponderada sobre as avaliações de inclusividade feitas por usuários em diferentes contextos sociais
> #### Metodologia
> Realização de pesquisas ou aplicação de questionários de avaliação

> ### • Grau de Assistência
> A média ponderada sobre as avaliações de assistência feitas por usuários com diferentes níveis de cognição
> #### Metodologia
> Realização de pesquisas ou aplicação de questionários de avaliação

> ### • Grau de Aprendizagem
> A média ponderada sobre as médias das notas de avaliação do nível de aprendizagem de cada operação do sistema
> #### Metodologia
> Realização de pesquisas ou aplicação de questionários de avaliação

> ### • Grau de Auto-Descrição
> A razão entre o total de operações auto-explicativas e o total de operações
> #### Metodologia
> Realização de inspeção técnica de interface (Avaliação Heurística) para classificar cada operação como "auto-explicativa" (se possui rótulos, ícones e mensagens de ajuda que dispensam manuais) ou "não auto-explicativa".
 
> ### • Grau de Apropriação 
> A média ponderada em relação as avaliações de apropriação feitas por usuários com diferentes perfis
> #### Metodologia
> Realização de pesquisas ou aplicação de questionários de avaliação

> ### • Grau de Operação
> A média do tempo médio que cada usuário leva para realizar uma operação
> #### Metodologia
> Aplicação de ferramentas ou funções que registrem os momentos em que uma operação foi iniciada e finalizada.

> ### • Grau de Proteção contra Erros 
> A razão entre o total de operações reversíveis e o total de operações
> #### Metodologia
> Mapear e classificar cada operação como "reversível" (se é possível retornar ao estado inicial) ou "não reversível".

***

# 4. Confiabilidade
Faz com que o sistema seja estruturalmente mais estável, minimizando a ocorrência e o impacto de falhas sobre as operações do sistema e sobre a recuperabilidade de dados e estados

> ## Critérios de Medição

> ### • Grau de Infalibilidade
> A razão entre o total de falhas resolvidas e o total de falhas encontradas
> #### Metodologia
> Mapear e classificar cada falha como "resolvida" ou "não-resolvida".

> ### • Grau de Disponibilidade
> A razão entre o total de tempo em atividade e o total de tempo em atividade planejado
> #### Metodologia
> Aplicar ferramentas ou funções que realizem o monitoramento do tempo de atividade do sistema.

> ### • Grau de Tolerância
> A razão entre o total de falhas não-críticas e o total de falhas encontradas
> #### Metodologia
> Mapear e classificar cada falha encontrada como "crítica" (se trava ou inviabiliza o sistema) ou "não-crítica" (se o sistema continua operando).

> ### • Grau de Recuperabilidade
> A razão entre o total de falhas com sucesso na recuperação e o total de falhas encontradas
> #### Metodologia
> Mapear e classificar cada falha encontrada como "recuperável" (se o sistema consegue retornar ao estado anterior) ou "irrecuperável" (se o sistema perde dados ou informações).

***

# 5. Flexibilidade
Adaptação da forma para lidar com outros dispositivos, como tablets, celulares, notebooks e desktops, aumentando a capacidade de aplicação sob diferentes contextos operacionais

> ## Critérios de Medição

> ### • Grau de Substituição
> O valor 1 subtraído pela razão entre o valor 1 e o total de sistemas semelhantes
> #### Metodologia
> Mapear sistemas que ofereçam um conjunto de operações semelhantes.

> ### • Grau de Adaptabilidade
> O total de produtos compatíveis
> #### Metodologia
> Mapear produtos capazes de integrar adequadamente o sistema e suas funções.

***

# 6. Segurança do Sistema
Protege o sistema contra a malícia e contra falhas do próprio sistema
 
> ## Critérios de Medição
 
> ### • Grau de Confidencialidade
> A razão entre o total de dados acessíveis somente por entidades autorizadas e o total de dados armazenados
> #### Metodologia
> Mapear e classificar cada dado armazenado como "confidencial" (se o acesso é restrito por autenticação ou controle de permissão) ou "não confidencial"
 
> ### • Grau de Integridade
> A razão entre o total de dados protegidos contra modificação não autorizada e o total de dados armazenados
> #### Metodologia
> Mapear e classificar cada dado armazenado como "íntegro" (se possui mecanismos que impedem alterações indevidas, como validações, hashes ou logs de auditoria) ou "não íntegro"
 
> ### • Grau de Não-Repúdio
> A razão entre o total de operações rastreáveis e o total de operações
> #### Metodologia
> Mapear e classificar cada operação como "rastreável" (se gera registros suficientes para identificar o autor e o momento da ação) ou "não rastreável"
 
> ### • Grau de Responsabilização
> A razão entre o total de ações de usuário vinculadas a uma identidade verificável e o total de ações registradas
> #### Metodologia
> Mapear e classificar cada ação registrada como "responsabilizável" (se é possível associá-la a um usuário autenticado) ou "não responsabilizável"
 
> ### • Grau de Autenticidade
> A razão entre o total de identidades verificadas com sucesso e o total de tentativas de autenticação
> #### Metodologia
> Aplicar ferramentas ou funções de monitoramento de autenticação para registrar tentativas bem-sucedidas e malsucedidas
 
> ### • Grau de Resistência
> A razão entre o total de ataques ou acessos indevidos bloqueados e o total de tentativas de ataque ou acesso indevido detectadas
> #### Metodologia
> Aplicar ferramentas de simulação de ataques (ex.: testes de penetração) e mapear cada tentativa como "bloqueada" ou "não bloqueada"
 
***
 
# 7. Segurança da Vida
Protege os seres vivos e os recursos que os afetam contra as ações do sistema
 
> ## Critérios de Medição
 
> ### • Grau de Inocuidade
> A razão entre o total de operações que não representam risco à vida e o total de operações
> #### Metodologia
> Mapear e classificar cada operação como "inócua" (se não pode provocar dano físico, psicológico ou clínico ao usuário ou a terceiros) ou "não inócua"
 
> ### • Grau de Rastreabilidade Clínica
> A razão entre o total de ações clínicas rastreáveis e o total de ações clínicas registradas
> #### Metodologia
> Mapear e classificar cada ação clínica (como administração de medicamentos ou geração de alertas de saúde) como "rastreável" (se é possível identificar autor, momento e contexto da ação) ou "não rastreável"
 
> ### • Grau de Alertabilidade
> A razão entre o total de situações de risco devidamente sinalizadas e o total de situações de risco identificadas
> #### Metodologia
> Mapear e classificar cada situação de risco identificada pelo sistema como "sinalizada" (se gerou notificação ou alerta ao responsável) ou "não sinalizada"
 
> ### • Grau de Contenção
> A razão entre o total de falhas do sistema sem impacto sobre dados ou ações clínicas e o total de falhas encontradas
> #### Metodologia
> Mapear e classificar cada falha como "contida" (se não comprometeu dados clínicos nem desencadeou ações indevidas sobre a vida dos usuários) ou "não contida"