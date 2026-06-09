<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem de Teste de API — Login de Usuário</h1><h2>Endpoint</h2><p><code inline="">POST /login</code></p><hr><h1>Técnica Utilizada</h1><h2>Particionamento de Equivalência</h2><p>A técnica de Particionamento de Equivalência foi utilizada para dividir as entradas possíveis em grupos válidos e inválidos, reduzindo a quantidade de testes necessários sem comprometer a cobertura funcional do endpoint.</p><hr><h1>Partições de Equivalência — Credenciais de Login</h1>
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Email inválido | Email sem formato válido | Email inválido
P2 | Senha incorreta | Senha diferente da cadastrada | Credenciais inválidas
P3 | Dados válidos | Email e senha corretos | Login realizado com sucesso

<hr><h1>Casos de Teste</h1><h2>CT01 — Partição P1: Email inválido</h2><h3>Requisição</h3><pre><code class="language-json">{
  "email": "usuarioemail.com",
  "senha": "12345678"
}
</code></pre><h3>Resultado Esperado</h3><pre><code class="language-json">{
  "status": "erro",
  "mensagem": "Email inválido",
  "codigoErro": "EMAIL_INVALIDO"
}
</code></pre><hr><h2>CT02 — Partição P2: Senha incorreta</h2><h3>Requisição</h3><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "senhaErrada"
}
</code></pre><h3>Resultado Esperado</h3><pre><code class="language-json">{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "LOGIN_INVALIDO"
}
</code></pre><hr><h2>CT03 — Partição P3: Dados válidos</h2><h3>Requisição</h3><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "12345678"
}
</code></pre><h3>Resultado Esperado</h3><pre><code class="language-json">{
  "status": "sucesso",
  "mensagem": "Login realizado com sucesso",
  "token": "eyJhbGciOiJIUzI1NiIsInR5..."
}
</code></pre><hr><h1>Critérios de Aprovação</h1><p>O teste será considerado aprovado quando:</p><ul><li><p>O status HTTP retornado corresponder ao esperado;</p></li><li><p>A mensagem da resposta estiver correta;</p></li><li><p>O comportamento da API corresponder à partição testada.</p></li></ul><hr><h1>Observações</h1><ul><li><p>Ambiente utilizado: Localhost</p></li><li><p>Ferramenta utilizada: Postman</p></li><li><p>Base URL: <code inline="">http://localhost:8080</code></p></li><li><p>Data de execução: <code inline="">09/06/2026</code></p></li></ul></body></html><!--EndFragment-->
</body>
</html><html>
<body>
<!--StartFragment--><html><head></head><body><h1>Modelagem de Teste de API — Login de Usuário</h1><h2>Endpoint</h2><p><code inline="">POST /login</code></p><hr><h1>Técnica Utilizada</h1><h2>Particionamento de Equivalência</h2><p>A técnica de Particionamento de Equivalência foi utilizada para dividir as entradas possíveis em grupos válidos e inválidos, reduzindo a quantidade de testes necessários sem comprometer a cobertura funcional do endpoint.</p><hr><h1>Partições de Equivalência — Credenciais de Login</h1>
Índice | Partição | Descrição | Resultado Esperado
-- | -- | -- | --
P1 | Email inválido | Email sem formato válido | Email inválido
P2 | Senha incorreta | Senha diferente da cadastrada | Credenciais inválidas
P3 | Dados válidos | Email e senha corretos | Login realizado com sucesso

<hr><h1>Casos de Teste</h1><h2>CT01 — Partição P1: Email inválido</h2><h3>Requisição</h3><pre><code class="language-json">{
  "email": "usuarioemail.com",
  "senha": "12345678"
}
</code></pre><h3>Resultado Esperado</h3><pre><code class="language-json">{
  "status": "erro",
  "mensagem": "Email inválido",
  "codigoErro": "EMAIL_INVALIDO"
}
</code></pre><hr><h2>CT02 — Partição P2: Senha incorreta</h2><h3>Requisição</h3><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "senhaErrada"
}
</code></pre><h3>Resultado Esperado</h3><pre><code class="language-json">{
  "status": "erro",
  "mensagem": "Credenciais inválidas",
  "codigoErro": "LOGIN_INVALIDO"
}
</code></pre><hr><h2>CT03 — Partição P3: Dados válidos</h2><h3>Requisição</h3><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "12345678"
}
</code></pre><h3>Resultado Esperado</h3><pre><code class="language-json">{
  "status": "sucesso",
  "mensagem": "Login realizado com sucesso",
  "token": "eyJhbGciOiJIUzI1NiIsInR5..."
}
</code></pre><hr><h1>Critérios de Aprovação</h1><p>O teste será considerado aprovado quando:</p><ul><li><p>O status HTTP retornado corresponder ao esperado;</p></li><li><p>A mensagem da resposta estiver correta;</p></li><li><p>O comportamento da API corresponder à partição testada.</p></li></ul><hr><h1>Observações</h1><ul><li><p>Ambiente utilizado: Localhost</p></li><li><p>Ferramenta utilizada: Postman</p></li><li><p>Base URL: <code inline="">http://localhost:8080</code></p></li><li><p>Data de execução: <code inline="">09/06/2026</code></p></li></ul></body></html><!--EndFragment-->
</body>
</html>