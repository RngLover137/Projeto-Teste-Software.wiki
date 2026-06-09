<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Implementação no Postman — API de Cadastro de Usuário</h1><h2>Endpoint</h2><pre><code class="language-http">POST http://localhost:8080/cadastro
</code></pre><hr><h1>Configuração padrão da requisição</h1><h2>Headers</h2>
Key | Value
-- | --
Content-Type | application/json

<hr><h1>Autenticação</h1><p>Não aplicável (ou definir Bearer Token se exigido pela API).</p><hr><h1>Caso de Teste 01 — Sucesso</h1><h2>Body (Request)</h2><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2000-05-10"
}
</code></pre><hr><h2>Tests (Postman - Tests)</h2><pre><code class="language-javascript">pm.test("Status code deve ser 201", function () {
    pm.response.to.have.status(201);
});

pm.test("Mensagem de sucesso", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Registrado com sucesso");
});
</code></pre><hr><h1>Caso de Teste 02 — Email inválido</h1><h2>Body (Request)</h2><pre><code class="language-json">{
  "email": "usuarioemail.com",
  "senha": "12345678",
  "dataNascimento": "2000-05-10"
}
</code></pre><hr><h2>Tests (Postman - Tests)</h2><pre><code class="language-javascript">pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de email", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Email inválido");
});
</code></pre><hr><h1>Caso de Teste 03 — Senha inválida</h1><h2>Body (Request)</h2><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "11111111",
  "dataNascimento": "2000-05-10"
}
</code></pre><hr><h2>Tests (Postman - Tests)</h2><pre><code class="language-javascript">pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de senha", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Senha inválida");
});
</code></pre><hr><h1>Caso de Teste 04 — Data de nascimento inválida</h1><h2>Body (Request)</h2><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2026-15-40"
}
</code></pre><hr><h2>Tests (Postman - Tests)</h2><pre><code class="language-javascript">pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de data", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Data de nascimento inválida");
});
</code></pre><hr><h1>Caso de Teste 05 — Idade insuficiente</h1><h2>Body (Request)</h2><pre><code class="language-json">{
  "email": "usuario@email.com",
  "senha": "12345678",
  "dataNascimento": "2012-05-10"
}
</code></pre><hr><h2>Tests (Postman - Tests)</h2><pre><code class="language-javascript">pm.test("Status code deve ser 400", function () {
    pm.response.to.have.status(400);
});

pm.test("Mensagem de erro de idade", function () {
    var json = pm.response.json();
    pm.expect(json.mensagem).to.eql("Idade insuficiente");
});
</code></pre><hr><h1>Estrutura sugerida no repositório GitHub</h1><pre><code class="language-text">docs/
 ├── modelagem-teste-api.md
 ├── documentacao-endpoint.md
 ├── implementacao-postman.md
 └── evidencias-testes.md

postman/
 └── collection-cadastro.json
</code></pre><hr><h1>Referência do arquivo da Collection</h1><p>A collection exportada do Postman pode ser adicionada ao repositório no diretório:</p><pre><code class="language-text">postman/collection-cadastro.json
</code></pre><hr><h1>Exportação da Collection no Postman</h1><ol><li><p>Abrir a Collection no Postman;</p></li><li><p>Clicar nos três pontos da Collection;</p></li><li><p>Selecionar "Export";</p></li><li><p>Escolher formato Collection v2.1;</p></li><li><p>Salvar o arquivo <code inline="">.json</code>;</p></li><li><p>Enviar para o repositório GitHub.</p></li></ol><hr><h1>Ferramentas utilizadas</h1><ul><li><p>Postman</p></li><li><p>API REST</p></li><li><p>JSON</p></li><li><p>GitHub</p></li></ul><hr><h1>Data da implementação</h1><p>09/06/2026</p></body></html><!--EndFragment-->
</body>
</html>