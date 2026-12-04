# ADR-012 — Busca de CPF com HMAC

- Status: Accepted
- Data: 2022-05-04
- amends: [ADR-011](ADR-011-criptografia-de-campos-sensiveis.md)

## Contexto

A recepção pesquisava pacientes por CPF, mas a criptografia de campo impediria comparar diretamente o número com o valor persistido. A DPO sugeriu uma impressão digital determinística calculada com chave secreta; Rafael aceitou a abordagem em 04/05.

## Opções consideradas

- Pesquisar diretamente o CPF criptografado: identificado como inviável para preservar o fluxo descrito.
- Persistir um hash com chave para comparação: abordagem aceita.
- **Needs Input:** não há comparação registrada de algoritmos, índices cegos de bibliotecas ou criptografia determinística.

## Decisão

Manter `cpf_hash` ao lado do CPF criptografado. A implementação de 12/05 usa HMAC-SHA256 sobre os dígitos normalizados, com chave própria configurada por `CPF_HASH_KEY`, separada do banco.

A data registra o aceite da abordagem; a escolha concreta de HMAC-SHA256 está comprovada no código de 12/05 e na ata de 20/05, não explicitamente no aceite inicial.

## Consequências positivas

- Preserva busca exata por CPF comparando a impressão digital.
- A normalização remove diferenças de pontuação antes do cálculo.
- O CPF pode permanecer criptografado; o hash não substitui esse campo.

## Consequências negativas

A solução acrescenta uma coluna derivada e outra chave à operação. A determinismo permite a comparação exigida pela busca; não fornece busca parcial nem é um mecanismo de armazenamento de senhas.

## Evidências

- [E-mail da DPO](../../contexto/emails/2022-05-03-dpo-criptografia.md), item 3 e resposta de 04/05.
- Commit `98ff77d`, de 12/05/2022.
- [HashCpf](../../app/Criptografia/HashCpf.php), [Paciente](../../app/Models/Paciente.php) e [configuração da chave](../../config/app.php).
- [Ata de tenancy](../../contexto/atas/2022-05-20-reuniao-tenancy.md), condição para migração: HMAC-SHA256 com chave própria.

## Needs Input

Não há justificativa registrada para SHA-256 em particular nem procedimento de rotação da chave e recálculo dos hashes. Não tratar o mecanismo como SHA-256 simples ou como criptografia reversível.
