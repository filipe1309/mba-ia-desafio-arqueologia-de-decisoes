# Decisões arquiteturais da Horalis

Reconstrução de 16 decisões a partir de código, histórico e rastros. Começo da leitura: [`contexto/LEIA-ME.md`](../../contexto/LEIA-ME.md). Retrato atual: [HLD](../HLD.md); arquitetura de 2019 é fonte histórica, não descrição do HEAD.

Datas são de atas, aceites ou commits de implementação citados em cada ADR, não da exportação de 2026. **Needs Input** preserva perguntas sem resposta; não é sinônimo de decisão Proposed. Accepted significa decisão adotada sem substituição comprovada nas fontes; no caso da infraestrutura histórica, não certifica a operação atual.

## Linha do tempo

| Número | Data | Decisão | Status |
|---|---|---|---|
| 001 | 2019-04-02 | [Monólito Laravel com Blade](ADR-001-monolito-laravel-com-blade.md) | Accepted |
| 002 | 2019-04-02 | [Isolamento por schema](ADR-002-isolamento-por-schema.md) | Superseded |
| 003 | 2019-06-03 | [Lembretes síncronos](ADR-003-lembretes-sincronos.md) | Superseded |
| 004 | 2020-02-12 | [Fila Redis para lembretes](ADR-004-fila-redis-para-lembretes.md) | Accepted |
| 005 | 2020-03-10 | [Interface de canais de lembrete](ADR-005-interface-de-canais-de-lembrete.md) | Accepted |
| 006 | 2021-02-17 | [API REST versionada](ADR-006-api-rest-versionada.md) | Accepted |
| 007 | 2021-02-17 | [Tokens opacos com Sanctum](ADR-007-tokens-opacos-com-sanctum.md) | Accepted |
| 008 | 2021-05-11 | [Migração da operação para AWS](ADR-008-migracao-da-operacao-para-aws.md) | Accepted |
| 009 | 2021-08-10 | [Anexos em S3 privado](ADR-009-anexos-em-s3-privado.md) | Accepted |
| 010 | 2021-08-10 | [Sessões compartilhadas no Redis](ADR-010-sessoes-compartilhadas-no-redis.md) | Accepted |
| 011 | 2022-05-04 | [Criptografia de campos sensíveis](ADR-011-criptografia-de-campos-sensiveis.md) | Accepted |
| 012 | 2022-05-04 | [Busca de CPF com HMAC](ADR-012-busca-de-cpf-com-hmac.md) | Accepted |
| 013 | 2022-05-20 | [Tabelas compartilhadas com tenant_id](ADR-013-tabelas-compartilhadas-com-tenant-id.md) | Accepted |
| 014 | 2022-10-04 | [Eventos de mudança de status](ADR-014-eventos-de-mudanca-de-status.md) | Accepted |
| 015 | 2023-09-12 | [WhatsApp com fallback para SMS](ADR-015-whatsapp-com-fallback-para-sms.md) | Accepted |
| 016 | 2023-12-05 | [Remoção do canal de e-mail](ADR-016-remocao-do-canal-de-email.md) | Accepted |

O histórico até novembro de 2025 também foi considerado. Nem toda mudança persistente é decisão arquitetural: manutenção e correções posteriores aparecem no HLD e nas exclusões abaixo, sem criar ADR artificial para preencher anos.

## Relações e ciclo de vida

A direção da tabela é a dos metadados; a recíproca não representa uma segunda decisão. Substituição encerra a vigência da anterior; emenda altera parte dela sem invalidar o restante. Dependências registram pré-condições comprovadas, não apenas ordem temporal.

| Origem | Relação | Destino | Recíproca nos metadados |
|---|---|---|---|
| 004 | supersedes | 003 | 003 superseded by 004 |
| 013 | supersedes | 002 | 002 superseded by 013 |
| 005 | amends | 004 | 004 amended by 005 |
| 006 | amends | 001 | 001 amended by 006 |
| 012 | amends | 011 | 011 amended by 012 |
| 015 | amends | 005 | 005 amended by 015 |
| 016 | amends | 005 | 005 amended by 016 |
| 007 | depends on | 006 | — |
| 013 | depends on | 011 | — |
| 013 | depends on | 012 | — |
| 008 | relates to | 009 | 009 relates to 008 |
| 008 | relates to | 010 | 010 relates to 008 |
| 009 | relates to | 010 | 010 relates to 009 |

AWS, S3 e sessões têm associação histórica, não dependência necessária: S3 e Redis também poderiam ser usados com aplicação em VPS. A ADR-014 permanece sem aresta porque proximidade no tempo não prova relação arquitetural com as demais decisões.

### Grafos de relações

Uma seta por par dos metadados; a relação inversa de substituição/emenda não é duplicada. Os quatro recortes mantêm cada grafo abaixo de 15 nós. Não há relações entre recortes declaradas nos metadados.

**Isolamento e proteção de dados:** a unificação substitui schemas e depende da criptografia e da busca protegida.

```mermaid
graph LR
    Adr002["002 Isolamento por schema"]
    Adr011["011 Criptografia de campos"]
    Adr012["012 Busca CPF HMAC"]
    Adr013["013 Tabelas compartilhadas"]
    Adr013 -- "supersedes" --> Adr002
    Adr012 -- "amends" --> Adr011
    Adr013 -- "depends on" --> Adr011
    Adr013 -- "depends on" --> Adr012
```

**Aplicação e contratos:** a API emenda o monólito; Sanctum depende da API. Eventos aparecem isolados porque não há relação sustentada com essas ADRs.

```mermaid
graph LR
    Adr001["001 Monólito Laravel"]
    Adr006["006 API REST v1"]
    Adr007["007 Tokens Sanctum"]
    Adr014["014 Eventos de status"]
    Adr006 -- "amends" --> Adr001
    Adr007 -- "depends on" --> Adr006
```

**Execução e canais de lembrete:** a fila substitui execução síncrona; as emendas preservam o restante das decisões anteriores.

```mermaid
graph LR
    Adr003["003 Lembretes síncronos"]
    Adr004["004 Fila Redis"]
    Adr005["005 Interface de canais"]
    Adr015["015 WhatsApp e fallback"]
    Adr016["016 Remoção de e-mail"]
    Adr004 -- "supersedes" --> Adr003
    Adr005 -- "amends" --> Adr004
    Adr015 -- "amends" --> Adr005
    Adr016 -- "amends" --> Adr005
```

**Infraestrutura histórica:** associações de contexto operacional, sem afirmar dependência técnica entre AWS, S3 e sessões Redis.

```mermaid
graph LR
    Adr008["008 Migração AWS"]
    Adr009["009 Anexos S3"]
    Adr010["010 Sessões Redis"]
    Adr008 -- "relates to" --> Adr009
    Adr008 -- "relates to" --> Adr010
    Adr009 -- "relates to" --> Adr010
```

## Candidatos que não pedem ADR

Regra dos 3 Es: estrutural, evidente e estável. Uma mudança evidente e duradoura ainda pode não ser estrutural. Experimento explicitamente temporário não vira ADR Rejected/Superseded apenas porque deixou código no histórico.

| Candidato e evidência | Estrutural | Evidente | Estável | Por que ficou de fora |
|---|---|---|---|---|
| Scout/Meilisearch — `a08461f`, `0494bd3`, `8629f57`; reversões `c99efbb`, `307e564`, `a9de541`; [Slack geral](../../contexto/slack/geral.md), 09/05–06/06/2023 | Potencialmente | Sim, como teste | Não | POC autorizada por duas semanas, sem adoção produtiva estável demonstrada. |
| Correção do fuso de lembretes — `81c9949`; [Slack geral](../../contexto/slack/geral.md), 08/11/2022 | Não | Sim | Correção persistente | Corrige comparação de horários; não escolhe novo modelo arquitetural de execução. |
| PHP-CS-Fixer → Pint — `d179407`, `97ab0bf`; [Slack geral](../../contexto/slack/geral.md), 10/01/2023 | Não | Sim | Sim | Convenção/ferramenta de formatação, sem mudança estrutural da aplicação. |
| Timeout, tentativas e backoff — `83763e2`; [Slack arquitetura](../../contexto/slack/arquitetura.md), 12/03/2024 | Não | Sim | Sim | Ajuste operacional preserva Redis, worker e contrato dos jobs; não nova ADR de fila. |
| Upgrade Laravel 10/PHP 8.2 — `40d1dc9`; [Slack arquitetura](../../contexto/slack/arquitetura.md), 05/07/2023 | Não demonstrado | Sim | Sim | Fonte chama de atualização de dependência; nenhuma substituição arquitetural comprovada. A versão atual consta no HLD. |
| Extração de disponibilidade — `e3b2252`, `8cd4f7d`; [`Disponibilidade.php`](../../app/Agenda/Disponibilidade.php) | Não demonstrado além de reuso localizado | Sim | Sim | Refatoração para compartilhar cálculo entre painel/API; não há evidência de escolha arquitetural independente. |
| Navegação entre dias/WIP — `7be1f5e`, `873fa9f` | Não | Sim | WIP não; funcionalidade posterior sim | Mudança de interface, não alteração de estrutura arquitetural. |
| GraphQL e microsserviço da agenda — [arquitetura de 2019](../ARQUITETURA.md), “Próximos passos” | Intenção estrutural | Apenas como intenção | Adoção não comprovada | Não transformar roadmap em decisão executada ou em ADR Rejected sem avaliação formal. API REST implementada em `4381c6b`. |

Isolamento por schema e execução síncrona não foram descartados como experimentos: operaram durante anos e por isso estão registrados como Superseded. A divergência entre motivação de deploy e memória posterior de economia é tratada explicitamente na [ADR-013](ADR-013-tabelas-compartilhadas-com-tenant-id.md).
