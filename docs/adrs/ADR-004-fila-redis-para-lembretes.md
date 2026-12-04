# ADR-004 — Fila Redis para lembretes

- Status: Accepted
- Data: 2020-02-12
- supersedes: [ADR-003](ADR-003-lembretes-sincronos.md)
- amended by: [ADR-005](ADR-005-interface-de-canais-de-lembrete.md)

## Contexto

O envio síncrono ultrapassava o intervalo do scheduler e gerava duplicações. Impedir sobreposição isoladamente eliminaria execuções concorrentes, mas manteria o processamento lento e atrasaria lembretes.

## Opções consideradas

- Somente `withoutOverlapping`: paliativo insuficiente para o tempo de envio.
- Fila com driver database: rejeitada pelo polling e locks no PostgreSQL já pressionado e pela dúvida sobre o schema da tabela de jobs.
- SQS: rejeitado porque a operação ainda não utilizava AWS e o time não abriria conta apenas para fila.
- Redis com worker dedicado: escolhido.

## Decisão

O comando `lembretes:enfileirar` seleciona os agendamentos e despacha um job por lembrete para `notificacoes`, separada da fila padrão. Um worker dedicado realiza o envio. A implementação acrescentou `withoutOverlapping` e uma trava por agendamento para reduzir duplicações no despacho.

## Consequências positivas

- Em 17/02/2020, o comando foi relatado como executando em três segundos.
- O envio deixa de bloquear a seleção dos próximos lembretes.
- O postmortem de 2022 registra que jobs mantidos no Redis puderam ser reprocessados.

## Consequências negativas

A solução acrescenta Redis e worker à operação. O incidente de março de 2024 mostrou que timeouts incompatíveis entre job e worker podiam provocar repetição após envio ao provedor; o uso de fila não demonstra entrega exatamente uma vez.

## Evidências

- [Slack de arquitetura](../../contexto/slack/arquitetura.md): fechamento em 12/02/2020, implantação em 17/02 e ajustes em 12/03/2024.
- Commits `e4cf1d5`, `2fb26b9`, `d79772d` e `8142e75`: infraestrutura, job, comando e proteção contra duplicação.
- [Compose](../../docker-compose.yml), [job](../../app/Jobs/EnviarLembreteAgendamento.php) e [comando](../../app/Console/Commands/EnfileirarLembretes.php).
- [Postmortem](../postmortems/2022-04-12-deploy-travado.md).

## Needs Input

Não há garantia documentada de idempotência perante os provedores. A migração posterior para AWS não comprova reavaliação da alternativa SQS.
