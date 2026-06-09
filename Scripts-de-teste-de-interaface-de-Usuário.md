<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Implementação — Robot Framework com SeleniumLibrary</h1><h2>Suite de Teste — login.robot</h2><pre><code class="language-robot">*** Settings ***
Library    SeleniumLibrary

Suite Setup       Dado que o usuário acessa a tela de login
Suite Teardown    E fecha o navegador

*** Variables ***
${URL}                 http://localhost:3000/login
${BROWSER}             chrome

${INPUT_EMAIL}         id=email
${INPUT_SENHA}         id=senha
${BOTAO_ENTRAR}        id=btnEntrar
${MENSAGEM}            id=mensagem

*** Test Cases ***
CT01 - Deve realizar login com dados válidos
    Dado que o usuário informa o email    usuario@email.com
    E informa a senha    12345678
    Quando solicitar o login
    Então o sistema deve apresentar a mensagem    Login realizado com sucesso

CT02 - Deve validar email obrigatório
    Dado que o usuário informa o email
    E informa a senha    12345678
    Quando solicitar o login
    Então o sistema deve apresentar a mensagem    Email obrigatório

CT03 - Deve validar email inválido
    Dado que o usuário informa o email    usuarioemail.com
    E informa a senha    12345678
    Quando solicitar o login
    Então o sistema deve apresentar a mensagem    Email inválido

CT04 - Deve validar senha obrigatória
    Dado que o usuário informa o email    usuario@email.com
    E informa a senha
    Quando solicitar o login
    Então o sistema deve apresentar a mensagem    Senha obrigatória

CT05 - Deve validar credenciais inválidas
    Dado que o usuário informa o email    usuario@email.com
    E informa a senha    senhaerrada
    Quando solicitar o login
    Então o sistema deve apresentar a mensagem    Credenciais inválidas

*** Keywords ***
Dado que o usuário acessa a tela de login
    Open Browser    ${URL}    ${BROWSER}
    Maximize Browser Window

Dado que o usuário informa o email
    [Arguments]    ${email}=${EMPTY}
    Input Text    ${INPUT_EMAIL}    ${email}

E informa a senha
    [Arguments]    ${senha}=${EMPTY}
    Input Password    ${INPUT_SENHA}    ${senha}

Quando solicitar o login
    Click Button    ${BOTAO_ENTRAR}

Então o sistema deve apresentar a mensagem
    [Arguments]    ${mensagem}
    Element Text Should Be    ${MENSAGEM}    ${mensagem}

E fecha o navegador
    Close Browser
</code></pre><hr><h1>Execução dos Testes</h1><h2>Comando utilizado</h2><pre><code class="language-bash">robot login.robot
</code></pre><hr><h1>Resultados da Execução</h1><h2>Ambiente de Testes</h2>
Item | Valor
-- | --
Ferramenta | Robot Framework
Biblioteca | SeleniumLibrary
Navegador | Google Chrome
Ambiente | Localhost
URL | http://localhost:3000/login
Data de execução | 09/06/2026

<hr><h1>Conclusão</h1><p>Os testes automatizados executados utilizando Robot Framework e SeleniumLibrary apresentaram conformidade com o comportamento esperado da tela de login, sem divergências entre os resultados esperados e os resultados obtidos.</p></body></html><!--EndFragment-->
</body>
</html>