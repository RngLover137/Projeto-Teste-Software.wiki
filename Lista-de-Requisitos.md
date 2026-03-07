

### RF1: Sistema de Alerta de Medicação
* **Requisito:** O sistema deve gerar e enviar notificações automáticas em tempo real para os familiares responsáveis sempre que uma medicação agendada for administrada ou estiver atrasada.
* **Identificador:** RF1
* **Classificação:** Funcional
* **Prioridade:** Alta
* **Referência:** HdU Cuidador Familiar; RdN (Alertas e lembretes de atividades programadas).
* **Critério de Aceitação:** > **Dado que** um medicamento foi registrado como "administrado" ou o horário limite foi ultrapassado,
    > **Quando** o sistema processar a atualização da rotina,
    > **Então** deve disparar um alerta imediato para o dispositivo móvel do familiar vinculado.

---

### RF2: Sistema de Registro Assistencial
* **Requisito:** O sistema deve disponibilizar formulários para o registro diário de atividades (alimentação, medicamentos e consultas) e ocorrências, permitindo o anexo de mídias (fotos).
* **Identificador:** RF2
* **Classificação:** Funcional
* **Prioridade:** Alta
* **Referência:** HdU Cuidador Profissional; RdN (Registro de ocorrências relevantes e fotos).
* **Critério de Aceitação:** > **Dado que** o cuidador está preenchendo o relatório de uma atividade,
    > **Quando** ele anexar uma foto e confirmar o envio,
    > **Então** o sistema deve salvar o arquivo no registro e disponibilizá-lo para visualização da rede autorizada.

---

### RF3: Sistema de Controle de Acesso e Vínculo
* **Requisito:** O sistema deve permitir que o administrador gerencie permissões, adicionando ou removendo cuidadores e estabelecendo vínculos obrigatórios entre cuidadores, familiares e assistidos.
* **Identificador:** RF3
* **Classificação:** Funcional
* **Prioridade:** Alta
* **Referência:** HdU Administrador; RdN (Cadastro de perfis e vínculo entre assistidos e cuidadores).
* **Critério de Aceitação:** > **Dado que** um Administrador precisa gerenciar a equipe de apoio,
    > **Quando** ele associar um cuidador a um assistido no painel de controle,
    > **Então** o sistema deve garantir que este cuidador tenha acesso aos dados daquele assistido específico.

---

### RF4: Sistema de Gerenciamento de Rotina
* **Requisito:** O sistema deve estabelecer a organização da rotina médica, incluindo horários, responsáveis e o status de cada necessidade diária do assistido.
* **Identificador:** RF4
* **Classificação:** Funcional
* **Prioridade:** Alta
* **Referência:** RdN (Gerenciamento da rotina do assistido da rede).
* **Critério de Aceitação:** > **Dado que** existem atividades programadas para o dia,
    > **Quando** um usuário acessar o cronograma,
    > **Então** o sistema deve exibir o horário, o responsável designado e o estado da tarefa.

---

### RF5: Geração de Relatórios
* **Requisito:** O sistema deve disponibilizar funcionalidades para gerar relatórios de acompanhamento que auxiliem familiares e cuidadores no monitoramento das necessidades do assistido.
* **Identificador:** RF5
* **Classificação:** Funcional
* **Prioridade:** Média
* **Referência:** RdN (Funcionalidades de acompanhamento por meio de relatórios).
* **Critério de Aceitação:** > **Dado que** há registros acumulados no histórico,
    > **Quando** o usuário solicitar a geração de um relatório de período específico,
    > **Então** o sistema deve gerar um documento consolidado com todas as atividades e ocorrências exigidas.

---

### RNF6: Proteção de Dados
* **Requisito:** O sistema deve garantir a proteção técnica das informações pessoais e de saúde registradas na plataforma.
* **Identificador:** RNF6
* **Classificação:** Não Funcional
* **Prioridade:** Alta
* **Referência:** RdN (Controle de acesso e proteção das informações pessoais e de saúde).
* **Critério de Aceitação:** > **Dado que** o sistema armazena dados sensíveis de saúde,
    > **Quando** houver uma tentativa de acesso não autenticada,
    > **Então** o sistema deve barrar a visualização e garantir que as informações estejam protegidas.

---

### RNF7: Sistema de Login Diferenciado
* **Requisito:** O sistema deve implementar interfaces e fluxos de autenticação distintos baseados no perfil do usuário (Cuidador vs. Assistido).
* **Identificador:** RNF7
* **Classificação:** Não Funcional
* **Prioridade:** Média
* **Referência:** RdN (Cadastro de usuários com diferentes perfis).
* **Critério de Aceitação:** > **Dado que** o usuário insere suas credenciais na tela inicial,
    > **Quando** o perfil for identificado como "Assistido",
    > **Então** o sistema deve carregar uma interface simplificada e distinta da interface do cuidador.

---

### RNF8: Interface Adaptativa e Acessibilidade
* **Requisito:** O sistema deve possuir interface adaptável com recursos de acessibilidade para garantir que pessoas com necessidades especiais utilizem a plataforma.
* **Identificador:** RNF8
* **Classificação:** Não Funcional
* **Prioridade:** Baixa
* **Referência:** RdN (Acesso de assistidos com necessidades diárias e acessibilidade).
* **Critério de Aceitação:** > **Dado que** o usuário possui limitações motoras ou visuais,
    > **Quando** ele interagir com a plataforma,
    > **Então** o sistema deve oferecer suporte a leitores de tela.