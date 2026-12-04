# ADR-007 — Tokens opacos com Sanctum

- Status: Accepted
- Data: 2021-02-17
- depends on: [ADR-006](ADR-006-api-rest-versionada.md)

## Contexto

A API do paciente precisava autenticar dispositivos e permitir revogação em casos como perda do celular ou bloqueio do paciente.

## Opções consideradas

- JWT com `tymon/jwt-auth`, sugerido pela experiência anterior de Beatriz. Blacklist em cache ou token curto com refresh foram discutidos para permitir revogação.
- Tokens opacos com Laravel Sanctum: escolhido pela revogação por exclusão do registro e por ser solução oficial do Laravel.

## Decisão

Usar Sanctum com um token por dispositivo, armazenado no banco. A decisão de fevereiro foi implementada em março de 2021.

Na implantação por schemas, o app informava a clínica para selecionar o schema antes da autenticação. Após a unificação, o commit `9356b12` passou a autenticar primeiro e identificar o tenant pelo dono do token nas rotas protegidas. Não descrever o antigo header como autoridade atual para essas rotas.

## Consequências positivas

- Revogação direta pela remoção do token.
- Evita a solução de blacklist/refresh discutida para JWT e uma dependência de autenticação de terceiro.

## Consequências negativas

Os tokens precisam ser persistidos em banco, ao contrário da proposta JWT stateless. Os rastros não quantificam o custo dessa persistência.

## Evidências

- [Slack de arquitetura](../../contexto/slack/arquitetura.md): discussão de 17–18/02/2021.
- Commits `4381c6b`, de 02/03/2021, e `e75f608`, de 04/03/2021.
- [Configuração Sanctum](../../config/sanctum.php), [rotas](../../routes/api.php) e [controlador de autenticação](../../app/Http/Controllers/Api/V1/AuthController.php).
- Commit `9356b12`, de 12/07/2022: ordem de autenticação e identificação de tenant.

## Needs Input

Os rastros não definem política de expiração, rotação ou limite de dispositivos. A expressão “um token por dispositivo” registra o acordo; não comprova, isoladamente, uma restrição de unicidade implementada.
