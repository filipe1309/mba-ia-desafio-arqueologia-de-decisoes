# ADR-002 — Isolamento por schema de clínica

- Status: Superseded
- Data: 2019-04-02
- superseded by: [ADR-013](ADR-013-tabelas-compartilhadas-com-tenant-id.md)

## Contexto

O sistema armazenaria dados de saúde. No kickoff, Helena apresentou a orientação jurídica de isolar os dados das clínicas para reduzir exposição causada por erros de programação.

## Opções consideradas

- Um schema PostgreSQL `clinica_<slug>` por clínica.
- Tabelas compartilhadas com `clinica_id`: descartadas pelo risco de uma consulta esquecer o filtro e retornar pacientes de outra clínica.

## Decisão

Manter os dados operacionais em schemas por clínica. O usuário autenticado determinava o `search_path`; migrations de clínica eram executadas em cada schema e o provisionamento criava o schema correspondente.

Esta é uma decisão histórica produtiva, não uma POC. Foi substituída pela ADR-013; não descreve a tenancy vigente.

## Consequências positivas

- A separação das tabelas reduzia o risco específico de consultas comuns sem filtro de clínica.
- Atendia à orientação jurídica registrada na ata.

## Consequências negativas

- Migrations precisavam percorrer todos os schemas.
- Em abril de 2022, o processamento serial de 380 schemas levou aproximadamente 5h30 e manteve clínicas em versões diferentes da estrutura durante o deploy, causando erros.

## Evidências

- [Ata do kickoff, seção 3](../../contexto/atas/2019-04-02-kickoff-tecnico.md): decisão em 02/04/2019 e alternativa rejeitada.
- Commit `7a4da6a`, de 08/05/2019: caminhos históricos `app/Http/Middleware/DefinirSchemaTenant.php`, `app/Tenancy/GerenciadorSchemas.php` e `database/migrations/tenant`.
- [Arquitetura de 2019](../ARQUITETURA.md), seção “Banco de dados e clínicas”.
- [Postmortem de abril de 2022](../postmortems/2022-04-12-deploy-travado.md): consequências operacionais.
- Commit `827b1b7`, de 28/06/2022: remoção do mecanismo por schema.

## Needs Input

O parecer jurídico original não está disponível. A ata registra a orientação recebida, não uma obrigação legal universal de utilizar schemas.
