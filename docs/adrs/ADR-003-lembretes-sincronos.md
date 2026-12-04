# ADR-003 — Lembretes síncronos no comando agendado

- Status: Superseded
- Data: 2019-06-03
- superseded by: [ADR-004](ADR-004-fila-redis-para-lembretes.md)

## Contexto

O MVP atendia três clínicas e precisava enviar lembretes de consultas por e-mail. Em 03/06/2019, Rafael confirmou: “por enquanto síncrono mesmo, são 3 clínicas”.

## Opções consideradas

- Enviar os lembretes dentro do próprio comando agendado: opção adotada.
- **Needs Input:** alternativas discutidas na implantação inicial não aparecem nos rastros. As opções de fila só são documentadas em 2020.

## Decisão

Executar `lembretes:enviar` a cada dez minutos. O comando consultava agendamentos das próximas 24 horas, enviava e-mail por SMTP e registrava `lembrete_enviado_em`.

O objeto desta ADR é a execução síncrona. A adoção posterior de canais e a retirada do e-mail são decisões diferentes.

## Consequências positivas

O envio inicialmente levava cerca de vinte segundos para três clínicas, segundo a lembrança de Juliana na discussão de fevereiro de 2020. A solução atendia à escala inicial relatada.

## Consequências negativas

Em fevereiro de 2020, o comando chegou a levar quatorze minutos. Como o intervalo era de dez minutos, execuções se sobrepunham e selecionavam os mesmos agendamentos. Pacientes recebiam lembretes duplicados ou triplicados; conexões SMTP síncronas e lentidão do provedor contribuíam.

## Evidências

- [Slack de arquitetura](../../contexto/slack/arquitetura.md): mensagens de 03/06/2019 e 11/02/2020.
- Commit `2187466`, de 04/06/2019: arquivo histórico `app/Console/Commands/EnviarLembretes.php` e [Kernel do console](../../app/Console/Kernel.php).
- [Arquitetura de 2019](../ARQUITETURA.md), seção “Lembretes”: descrição do mecanismo original.
- Commit `d79772d`, de 17/02/2020: substituição do comando pelo enfileiramento.

## Needs Input

Não há registro da avaliação inicial de alternativas nem de limites de escala previstos. Não assumir que a fila foi formalmente rejeitada em 2019.
