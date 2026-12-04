# ADR-008 — Migração da operação para AWS

- Status: Accepted
- Data: 2021-05-11
- relates to: [ADR-009](ADR-009-anexos-em-s3-privado.md)
- relates to: [ADR-010](ADR-010-sessoes-compartilhadas-no-redis.md)

## Contexto

A arquitetura de 2019 colocava aplicação, banco e cron em uma VPS. O commit de 11/05/2021 adapta a aplicação ao balanceador; uma mensagem de 07/06 informa que a migração para AWS já havia terminado.

A data desta ADR é a do primeiro commit de adaptação identificado, não uma data comprovada de aprovação humana.

## Opções consideradas

- Operação anterior em VPS, demonstrada pela documentação e pelo script de deploy histórico.
- Operação na AWS com serviços gerenciados, demonstrada pelo relato de implantação.
- **Needs Input:** alternativas efetivamente comparadas e critérios de escolha não foram recuperados.

## Decisão

Registrar a migração histórica da aplicação e do worker para AWS, com PostgreSQL no RDS, Redis no ElastiCache e aplicação atrás de balanceador. Em abril de 2022, o postmortem documenta duas instâncias da aplicação e pipeline de deploy.

O status Accepted expressa a adoção histórica comprovada. Não comprova que a infraestrutura de produção continua idêntica no presente.

## Consequências positivas

A operação passou a utilizar os serviços gerenciados citados. **Needs Input:** benefícios esperados e resultados medidos que motivaram a migração.

## Consequências negativas

Após adicionar a segunda instância em agosto de 2021, arquivos e sessões locais causaram falhas. As ADRs 009 e 010 documentam as correções. Não atribuir esse incidente a um serviço de computação específico não identificado.

## Evidências

- Commit `69b2887`, de 11/05/2021: [TrustProxies](../../app/Http/Middleware/TrustProxies.php) e [.env.example](../../.env.example).
- Commit `cad4e26`, de 08/06/2021: remoção do caminho histórico `scripts/deploy.sh`.
- [Slack de arquitetura](../../contexto/slack/arquitetura.md): relato de 07/06/2021 e incidente de 10/08/2021.
- [Postmortem de 2022](../postmortems/2022-04-12-deploy-travado.md), seção “Contexto da infraestrutura”.

## Needs Input

Data da aprovação humana, motivação, alternativas, custos, serviço de computação, implementação da pipeline e estado atual da produção não constam das evidências recuperadas. Não inferir EC2, ECS, EKS ou infraestrutura como código.
