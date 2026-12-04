# ADR-015 — WhatsApp com fallback para SMS

- Status: Accepted
- Data: 2023-09-12
- amends: [ADR-005](ADR-005-interface-de-canais-de-lembrete.md)

## Contexto

O piloto com quarenta clínicas em julho e agosto de 2023 foi relatado como redução de faltas de 18% para 11%. SMS continuava funcionando, mas Rafael apontou custo por mensagem e leitura inferior à do WhatsApp.

## Opções consideradas

- Continuar somente com SMS.
- WhatsApp por BSP: dois intermediários foram avaliados e rejeitados por cobrança adicional e por acrescentarem outro agente armazenando dados de pacientes.
- WhatsApp diretamente pela Cloud API da Meta, com SMS de fallback: escolhido.

## Decisão

Priorizar WhatsApp para pacientes com `aceita_whatsapp` marcado. Sem aceite, ou quando o envio falhar, utilizar SMS. Integrar diretamente com a Cloud API, usando template aprovado e chamada HTTP por lembrete.

A implementação utiliza a interface de canais existente e uma cadeia de fallback. SMS permanece como canal, não é substituído integralmente.

## Consequências positivas

- O piloto apresentou a redução de faltas relatada, sem generalização automática para todas as clínicas.
- A abstração de 2020 permitiu integração com pouca alteração no job, segundo o time.
- SMS preserva alternativa para pacientes sem consentimento ou em falha.

## Consequências negativas

A política exige manter consentimento, template e duas integrações de envio. O opt-in estava disponível no painel; a mensagem contemporânea informa que sua inclusão no app ficaria para uma próxima versão, sem comprovar que ocorreu.

## Evidências

- [Slack geral](../../contexto/slack/geral.md): anúncio, justificativas e alternativas em 12/09/2023.
- Commits `174d1ba`, `e1dc55f`, `16d93d2` e `0e38e8f`: integração, opt-in, seleção/fallback e testes.
- [WhatsApp Cloud](../../app/Lembretes/Canais/WhatsAppCloud.php), [cadeia de fallback](../../app/Lembretes/CanalComFallback.php) e [fábrica de canais](../../app/Lembretes/FabricaDeCanais.php).

## Needs Input

Os nomes dos BSPs e o estudo detalhado do piloto não foram exportados. Não há confirmação, nesses rastros, da implantação posterior de consentimento no app.
