# CT9 - Relatório com intervalo de 1 dia (borda mínima válida)

## Identificação
- ID do Teste: T9
- Tipo: Aceite
- Técnica: Valor de Borda

## Descrição
Verificar que o sistema consegue gerar relatório para o menor intervalo válido possível: um único dia.

## Requisito(s) Relacionado(s)
R5

## Modo(s) de Falha Relacionado(s)
F9

## Pré-condições
Sistema disponível. Pelo menos uma atividade registrada na data escolhida.

## Entradas
Data início = 2025-06-10, Data fim = 2025-06-10 (mesmo dia).

## Passos
1. Usuário acessa a funcionalidade de geração de relatório
2. Informa data início e data fim iguais
3. Solicita geração

## Resultado Esperado
Relatório gerado com as atividades do dia informado. Nenhum erro exibido.

## Resultado Obtido
(Preenchido após execução)

## Status
P