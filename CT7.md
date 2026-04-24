# CT7 - Troca de turno com confirmação

## Identificação
- ID do Teste: T6
- Tipo: Aceite
- Técnica: Partição de Equivalência

## Descrição
Verificar que o sistema só efetiva a troca de turno quando o novo responsável confirma o aceite.

## Requisito(s) Relacionado(s)
R2

## Modo(s) de Falha Relacionado(s)
F6

## Pré-condições
Sistema disponível. Dois usuários com vínculo ativo ao assistido. Turno cadastrado com responsável A.

## Entradas
Solicitação de troca enviada pelo responsável A para o responsável B. Responsável B confirma o aceite.

## Passos
1. Responsável A solicita troca de turno para responsável B
2. Sistema envia notificação de solicitação para B
3. Responsável B acessa a solicitação e confirma o aceite
4. Sistema registra a troca e atualiza o responsável do turno

## Resultado Esperado
Turno atualizado com responsável B. Histórico de troca registrado. Responsável A recebe confirmação.

## Resultado Obtido
(Preenchido após execução)

## Status
P