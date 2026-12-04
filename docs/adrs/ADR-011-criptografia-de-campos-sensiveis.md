# ADR-011 — Criptografia de campos sensíveis

- Status: Accepted
- Data: 2022-05-04
- amended by: [ADR-012](ADR-012-busca-de-cpf-com-hmac.md)

## Contexto

A unificação dos dados retiraria a separação física das clínicas. Em 03/05, a DPO condicionou a mudança à criptografia de CPF e notas clínicas na aplicação. Rafael aceitou expressamente em 04/05, data desta decisão.

## Opções consideradas

- Confiar somente na criptografia em repouso do banco gerenciado: considerada insuficiente pela DPO, pois consultas e acessos autorizados ao banco ainda veem dados em claro.
- Criptografar campos antes de unificar os dados: adotado.
- Unificar e criptografar depois: explicitamente não recomendado.

## Decisão

Criptografar `Paciente.cpf` e `Agendamento.notas_clinicas` com casts `encrypted` do Laravel, e converter os dados existentes antes da migração para tabelas compartilhadas. O mecanismo de busca por CPF é detalhado separadamente na ADR-012.

## Consequências positivas

O conteúdo persistido desses campos deixa de ficar em texto claro para leitura direta da tabela. A decisão cumpre a condição de proteção indicada pela DPO para a unificação.

## Consequências negativas

- A busca direta pelo valor criptografado de CPF deixa de atender ao fluxo da recepção.
- É necessário converter os dados antigos e preservar as chaves fora do banco.
- A aplicação com a chave consegue descriptografar os campos; essa proteção não substitui isolamento entre tenants nem impede, por si só, uma consulta indevida da aplicação.

## Evidências

- [E-mail da DPO e aceite de Rafael](../../contexto/emails/2022-05-03-dpo-criptografia.md): 03–04/05/2022.
- Commits `1be1d22`, `1896d92` e `0b019de`: casts, conversão e testes.
- [Paciente](../../app/Models/Paciente.php) e [Agendamento](../../app/Models/Agendamento.php); caminho histórico `app/Console/Commands/CriptografarDadosPacientes.php`.
- [Ata de tenancy](../../contexto/atas/2022-05-20-reuniao-tenancy.md): informa casts e hash em produção desde 17/05, ainda pendente confirmação integral da conversão.

## Needs Input

Não há comparação de bibliotecas/algoritmos nem política documentada de rotação e recuperação de chaves nas fontes disponíveis.
