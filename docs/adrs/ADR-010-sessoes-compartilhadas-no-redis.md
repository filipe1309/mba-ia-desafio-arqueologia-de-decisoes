# ADR-010 — Sessões compartilhadas no Redis

- Status: Accepted
- Data: 2021-08-10
- relates to: [ADR-008](ADR-008-migracao-da-operacao-para-aws.md)
- relates to: [ADR-009](ADR-009-anexos-em-s3-privado.md)

## Contexto

A ativação da segunda instância também causou perda de login. As sessões eram arquivos locais; quando o balanceador encaminhava a próxima requisição para outra instância, o estado não estava disponível.

## Opções consideradas

- Sessões em arquivo: implementação anterior que apresentou o problema.
- Sessões no Redis já disponível no ElastiCache: decisão registrada.
- **Needs Input:** sticky sessions e outros backends não são discutidos nos rastros recuperados.

## Decisão

Compartilhar sessões usando `SESSION_DRIVER=redis` e a conexão Redis existente. A decisão ocorreu em 10/08/2021 e a alteração de configuração foi registrada em 17/08.

O mesmo commit troca o cache padrão de arquivo para Redis. Essa alteração é comprovada, mas não há motivo separado documentado para ela.

## Consequências positivas

- O estado de sessão deixa de ficar preso ao disco de uma instância.
- A conversa de 18/08 registra sessões no Redis e retorno das duas instâncias ao balanceador, junto da correção dos anexos.

## Consequências negativas

O armazenamento de sessões passa a depender do Redis, como demonstram as configurações. **Needs Input:** impactos negativos observados, política de disponibilidade e avaliação operacional dessa dependência.

## Evidências

- [Slack de arquitetura](../../contexto/slack/arquitetura.md): diagnóstico e decisão de 10/08/2021; conclusão de 18/08.
- Commit `4e96d46`, de 17/08/2021.
- [Configuração de sessões](../../config/session.php), [cache](../../config/cache.php) e [.env.example](../../.env.example).
- [Arquitetura de 2019](../ARQUITETURA.md), seção “Autenticação”: sessão original em arquivo.

## Needs Input

Não há comparação formal entre soluções, métricas de sessão ou justificativa autônoma da mudança do cache padrão. Não inferir que sticky sessions foram testadas ou rejeitadas.
