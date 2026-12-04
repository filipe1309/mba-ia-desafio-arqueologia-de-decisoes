# ADR-016 — Remoção do canal de e-mail

- Status: Accepted
- Data: 2023-12-05
- amends: [ADR-005](ADR-005-interface-de-canais-de-lembrete.md)

## Contexto

Depois da adoção de WhatsApp com fallback SMS, o histórico registra a exclusão de `EmailCanal`. Os rastros recuperados não explicam a razão específica dessa retirada.

## Opções consideradas

- Remover a implementação de e-mail dos lembretes: alteração comprovada.
- **Needs Input:** não há discussão registrada comparando retirada, manutenção ou desativação por configuração. A existência anterior da classe não prova que essas alternativas foram debatidas.

## Decisão

Remover `app/Lembretes/Canais/EmailCanal.php`, conforme o commit de 05/12/2023. A interface de canais permanece; muda o conjunto de implementações disponíveis.

A decisão não implica remoção de toda capacidade de envio de e-mail do framework. Tampouco o commit, sozinho, comprova como configurações antigas de ambientes foram tratadas.

## Consequências positivas

**Needs Input:** não há benefício esperado ou observado registrado para esta retirada. O fato verificável é a remoção da implementação, não uma economia ou melhoria de entregabilidade demonstrada.

## Consequências negativas

O canal de e-mail deixa de estar disponível por essa implementação. **Needs Input:** uso residual, impactos em clínicas, tratamento de configurações e incidentes decorrentes não estão documentados.

## Evidências

- Commit `5b4aca3`, de 05/12/2023, “chore: remove canal de e-mail dos lembretes”.
- Caminho histórico verificável em `5b4aca3^:app/Lembretes/Canais/EmailCanal.php`; o arquivo foi excluído, por isso não se fornece link local inexistente.
- [Interface preservada](../../app/Lembretes/CanalLembrete.php) e [fábrica de canais](../../app/Lembretes/FabricaDeCanais.php).
- [Slack de arquitetura](../../contexto/slack/arquitetura.md), 10/03/2020: contexto anterior de baixa leitura de e-mail, não justificativa comprovada da retirada em 2023.

## Needs Input

Recuperar motivação, alternativas e consequências da exclusão. Não reutilizar a reclamação de baixa leitura de 2020 como explicação causal sem fonte para a decisão de dezembro de 2023.
