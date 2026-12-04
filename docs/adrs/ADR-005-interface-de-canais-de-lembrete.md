# ADR-005 — Interface de canais de lembrete

- Status: Accepted
- Data: 2020-03-10
- amends: [ADR-004](ADR-004-fila-redis-para-lembretes.md)
- amended by: [ADR-015](ADR-015-whatsapp-com-fallback-para-sms.md)
- amended by: [ADR-016](ADR-016-remocao-do-canal-de-email.md)

## Contexto

Clínicas relataram que pacientes não liam e-mails e pediram SMS e WhatsApp. O time pretendia adicionar SMS imediatamente e permitir novos canais sem acoplar o job a um provedor.

## Opções consideradas

- Continuar somente com e-mail, ajustando texto e horário: rejeitado porque a dificuldade relatada era a falta de leitura.
- WhatsApp naquele momento: considerado mais burocrático.
- Introduzir uma interface de canal, com e-mail e SMS como implementações: adotado.

## Decisão

Fazer o job depender de `CanalLembrete`, e não diretamente do Twilio. A primeira extensão foi SMS/Twilio; e-mail passou a ser outra implementação. Inicialmente um canal global era selecionado pelo `.env`.

Esta ADR registra a abstração extensível. A política posterior de WhatsApp com fallback emenda essa abstração; não a substitui.

## Consequências positivas

- O job fica separado da integração concreta de envio.
- Em setembro de 2023, o time relatou integrar WhatsApp com pouca alteração no job, atribuindo esse resultado à interface de 2020.

## Consequências negativas

A configuração inicial era global, não uma escolha por clínica. O custo por mensagem de SMS foi reconhecido nas conversas, embora a planilha mencionada não esteja disponível.

## Evidências

- [Slack de arquitetura](../../contexto/slack/arquitetura.md): discussão e decisão de 10/03/2020.
- Commits `850b301`, `8aad430` e `ecca671`: interface, SMS/Twilio e seleção pelo ambiente.
- [Interface](../../app/Lembretes/CanalLembrete.php), [SMS/Twilio](../../app/Lembretes/Canais/SmsTwilio.php) e [configuração](../../config/lembretes.php).
- [Slack geral](../../contexto/slack/geral.md): avaliação da interface em 12/09/2023.

## Needs Input

Não há comparação registrada entre fornecedores de SMS. Não assumir que custo ou entregabilidade de outros provedores foram avaliados.
