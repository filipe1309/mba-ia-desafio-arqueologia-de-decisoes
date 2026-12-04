# ADR-013 — Tabelas compartilhadas com tenant_id

- Status: Accepted
- Data: 2022-05-20
- supersedes: [ADR-002](ADR-002-isolamento-por-schema.md)
- depends on: [ADR-011](ADR-011-criptografia-de-campos-sensiveis.md)
- depends on: [ADR-012](ADR-012-busca-de-cpf-com-hmac.md)

## Contexto

O deploy de 12/04/2022 percorreu 380 schemas por aproximadamente 5h30. Código novo e schemas ainda antigos coexistiram, causando erros no painel, app e jobs. A reunião de 20/05 buscava eliminar o crescimento do tempo de migration por clínica e esse estado misto.

## Opções consideradas

- Migrations paralelas por schema: reduziriam o tempo, mas preservariam crescimento, estado misto e pressão sobre o banco.
- Banco por clínica: pioraria migrações e gestão de conexões.
- Schema único com RLS: rejeitado pelos cuidados com variáveis de sessão em conexões reutilizadas e pela falta de domínio operacional do time.
- Tabelas compartilhadas com `tenant_id` e escopo global: escolhidas.

## Decisão

Unificar as tabelas operacionais no schema compartilhado, com `tenant_id`, trait `BelongsToTenant`, escopo global e contexto de tenant por requisição. As migrations passariam a executar uma vez. A mudança dependia de criptografia, hash e conversão prévia dos dados.

A ata também determinava tenant no payload dos jobs. Isso é uma exigência histórica, não uma descrição comprovada do job atual: `EnviarLembreteAgendamento` recebe apenas o ID global do agendamento e o busca pelo ID, carregando a relação `tenant`. O motivo dessa diferença não está registrado.

### Divergência entre fontes

A ata contemporânea diz expressamente que reduzir custo de RDS era efeito colateral, **não motivo da escolha**. No Slack de 17/10/2023, Helena lembra a mudança como economia, e Thiago confirma redução da conta. Adota-se a ata para a motivação por ser contemporânea, detalhada e ligada ao postmortem; preserva-se a memória posterior como relato do efeito financeiro.

## Consequências positivas

- Migration única, independente da quantidade de clínicas.
- Eliminação do estado misto causado por migrar schemas de clínicas em momentos diferentes; isso não garante deploy sem indisponibilidade.
- Redução posterior de custo relatada, sem tratá-la como motivação principal.

## Consequências negativas

SQL cru, `DB::table` e `withoutGlobalScopes` podem escapar do isolamento. A ata exige testes entre clínicas e revisão desses usos. A separação física deixa de existir; criptografia não substitui filtros de acesso.

## Evidências

- [Postmortem](../postmortems/2022-04-12-deploy-travado.md), commit `a3612e0`.
- [Ata de 20/05/2022](../../contexto/atas/2022-05-20-reuniao-tenancy.md).
- Commits `396964c`, `e75b0d0`, `08fab1a`, `f60eb60`, `f61f605` e `827b1b7`: escopo, contexto, tabelas, cópia, testes e remoção dos schemas.
- [BelongsToTenant](../../app/Tenancy/BelongsToTenant.php), [TenantScope](../../app/Tenancy/TenantScope.php), [TenantContext](../../app/Tenancy/TenantContext.php).
- [Job atual, construtor e handle](../../app/Jobs/EnviarLembreteAgendamento.php): diferença em relação ao payload previsto.
- Commit `9356b12`: identificação do tenant pelo usuário autenticado nas rotas protegidas.
- [Slack geral](../../contexto/slack/geral.md), 17/10/2023: memória posterior sobre economia.

## Needs Input

Explicar a diferença entre o payload previsto na ata e o job atual, e confirmar como o isolamento dos workers é garantido. Não há prova, nas fontes, da execução de todas as revisões e controles operacionais previstos.
