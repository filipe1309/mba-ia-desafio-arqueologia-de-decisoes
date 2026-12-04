# ADR-006 — API REST versionada na URL

- Status: Accepted
- Data: 2021-02-17
- amends: [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto

O app do paciente precisava consultar horários, marcar, listar e cancelar agendamentos. Até então, as interfaces estavam concentradas no painel Blade. Usuários de aplicativos de loja poderiam permanecer meses com uma versão antiga.

## Opções consideradas

- API REST com versão na URL, como `/api/v1`.
- Versão no header: discutida, mas preterida porque a URL era mais simples para visualizar nos logs, rotear e configurar no app.
- GraphQL aparece como intenção no documento de 2019, não como alternativa comparada na conversa de 2021.

## Decisão

Expor a API no mesmo monólito, em `routes/api.php`, usando REST e versão na URL. Mudanças incompatíveis deveriam usar outra versão, mantendo o contrato anterior durante a atualização dos clientes.

## Consequências positivas

- Contrato explícito para clientes com ciclos de atualização diferentes do servidor.
- Versão identificável diretamente na URL e nos logs.
- Em agosto de 2023, o app 3.0 ainda utilizava a v1, sem necessidade relatada de v2.

## Consequências negativas

A política implica preservar versões anteriores durante a atualização dos clientes. Não há registro de custo operacional medido dessa obrigação nem de uma v2 efetivamente implementada.

## Evidências

- [Slack de arquitetura](../../contexto/slack/arquitetura.md): decisão em 17/02/2021, publicação em 24/03/2021 e continuidade da v1 em 01/08/2023.
- Commits `4381c6b` e `e75f608`, de março de 2021.
- [Rotas da API](../../routes/api.php) e [controlador de autenticação](../../app/Http/Controllers/Api/V1/AuthController.php).
- [Arquitetura de 2019](../ARQUITETURA.md), seção “Próximos passos”: intenção GraphQL.

## Needs Input

Não há justificativa registrada para a mudança da intenção GraphQL para REST nem política detalhada de descontinuação de versões. Não tratar a intenção GraphQL como implementação anterior substituída.
