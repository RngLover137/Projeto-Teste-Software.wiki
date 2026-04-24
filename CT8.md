# CT8 - Registro de ocorrência sem dados obrigatórios

## Identificação
- ID do Teste: TF6
- Tipo: Controle de Falha
- Técnica: Partição de Equivalência

## Descrição
Verificar que o sistema rejeita o registro de uma ocorrência quando campos obrigatórios estão ausentes.

## Requisito(s) Relacionado(s)
R3

## Modo(s) de Falha Relacionado(s)
F3

## Pré-condições
Sistema disponível. Usuário autenticado com vínculo ativo ao assistido.

## Entradas
Tipo de ocorrência não selecionado, descrição vazia.

## Passos
1. Acessar a funcionalidade de registro de ocorrência
2. Deixar campos obrigatórios em branco
3. Tentar confirmar o registro

## Resultado Esperado
Sistema exibe mensagem de erro indicando os campos obrigatórios não preenchidos. Ocorrência não é registrada.

## Resultado Obtido
(Preenchido após execução)

## Status
P