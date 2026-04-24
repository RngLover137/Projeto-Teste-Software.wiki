# CT8 - Troca de turno sem confirmação

## Identificação
- ID do Teste: TF6
- Tipo: Controle de Falha
- Técnica: Partição de Equivalência

## Descrição
Verificar que o sistema não efetiva a troca de turno quando o novo responsável não confirma o aceite.

## Requisito(s) Relacionado(s)
R2

## Modo(s) de Falha Relacionado(s)
F6

## Pré-condições
Sistema disponível. Turno cadastrado com responsável A. Solicitação de troca enviada para responsável B.

## Entradas
Responsável B ignora a solicitação (não confirma nem rejeita).

## Passos
1. Responsável A solicita troca de turno
2. Sistema envia notificação para B
3. B não responde dentro do prazo definido
4. Sistema verifica expiração da solicitação

## Resultado Esperado
Troca não efetivada. Turno permanece com responsável A. A recebe alerta de que a troca expirou sem confirmação.

## Resultado Obtido
(Preenchido após execução)

## Status
P