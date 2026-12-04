# ADR-014 — Eventos de mudança de status

- Status: Accepted
- Data: 2022-10-04

## Contexto

O histórico mostra a introdução de um evento interno para mudanças de status do agendamento. Não há conversa ou ata recuperada explicando o problema original que levou à escolha.

## Opções consideradas

- Publicar `AgendamentoStatusAlterado` a partir do método de alteração do modelo: implementação escolhida.
- **Needs Input:** alternativas efetivamente avaliadas não aparecem nas fontes. A atribuição direta de status era a implementação anterior, mas isso não prova uma comparação formal de opções.

## Decisão

Centralizar a mudança em `Agendamento::alterarStatus()`: evitar trabalho quando o status não muda, persistir a alteração e publicar `AgendamentoStatusAlterado`. Painel e API passam a utilizar o método.

Em 06/10/2022, um listener passa a registrar a mudança no log. Em novembro de 2023, outro listener é adicionado para a lista de espera. A funcionalidade posterior não demonstra a motivação original da adoção de eventos.

## Consequências positivas

- A alteração de status pode acionar listeners registrados separadamente.
- O histórico comprova o registro de mudanças em log e a extensão posterior para lista de espera.

## Consequências negativas

**Needs Input:** os rastros não registram custos, incidentes ou desvantagens discutidas na adoção. Não atribuir ganhos ou problemas de entrega distribuída: o evento e seus listeners internos não comprovam mensageria distribuída nem execução assíncrona.

## Evidências

- Commit `8aad4ed`, de 04/10/2022: introdução do evento e mudança nos fluxos do painel/API.
- Commit `9c5c3ab`, de 06/10/2022: listener de log.
- Commit `3f24942`, de 14/11/2023: listener de lista de espera.
- [Modelo](../../app/Models/Agendamento.php), [evento](../../app/Events/AgendamentoStatusAlterado.php), [registro de listeners](../../app/Providers/EventServiceProvider.php) e [listener de log](../../app/Listeners/RegistrarMudancaDeStatus.php).

## Needs Input

Recuperar a motivação da decisão, alternativas consideradas e consequências negativas. Não reconstruir o porquê de 2022 a partir da funcionalidade de espera criada em 2023.
