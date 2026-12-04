# ADR-001 — Monólito Laravel com Blade

- Status: Accepted
- Data: 2019-04-02
- amended by: [ADR-006](ADR-006-api-rest-versionada.md)

## Contexto

O MVP deveria atender três clínicas parceiras em três meses. Rafael e Juliana dominavam PHP e Laravel; as telas previstas eram formulários e listagens. A ata de 02/04 registra a decisão, embora os commits de 01/04 já antecipassem a stack e a retirada do frontend do skeleton.

## Opções consideradas

- Monólito PHP/Laravel com telas Blade.
- Backend Node com SPA React: descartado porque o time não tinha experiência real nessa combinação e o prazo não comportava aprendizado nem manutenção de dois projetos.

## Decisão

Construir uma aplicação Laravel única, renderizando o painel no servidor com Blade, sem frontend separado. A inclusão posterior da API no mesmo monólito emenda esta decisão, sem substituir o painel.

## Consequências positivas

- Aproveitamento da experiência do time e adequação ao prazo e às telas previstas.
- Ausência de um segundo projeto de frontend para manter no MVP.

## Consequências negativas

A ata admite reavaliar a escolha se surgirem um app ou interfaces mais ricas, mas não relata uma limitação concreta já observada. **Needs Input:** consequências negativas efetivamente percebidas pelos responsáveis.

## Evidências

- [Ata do kickoff, seção 2](../../contexto/atas/2019-04-02-kickoff-tecnico.md): decisão e justificativas em 02/04/2019.
- Commits `c5c258b` e `92b00f0`, de 01/04/2019: projeto Laravel e remoção do frontend do skeleton; caminhos históricos `composer.json`, `package.json` e `webpack.mix.js`.
- [Arquitetura de 2019](../ARQUITETURA.md), seção “Visão geral”: monólito com Blade.
- [Manifesto da aplicação](../../composer.json): evidência da continuidade da stack, não da versão histórica do Laravel.

## Needs Input

Não há avaliação quantitativa de produtividade ou registro de consequências negativas da decisão original. Não atribuir ao time uma rejeição geral de SPAs: a rejeição registrada é contextual ao MVP.
