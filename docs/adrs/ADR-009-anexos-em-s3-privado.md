# ADR-009 — Anexos em S3 privado

- Status: Accepted
- Data: 2021-08-10
- relates to: [ADR-008](ADR-008-migracao-da-operacao-para-aws.md)
- relates to: [ADR-010](ADR-010-sessoes-compartilhadas-no-redis.md)

## Contexto

Após ativar uma segunda instância atrás do balanceador, anexos passaram a retornar 404 de forma intermitente. O upload atingia o disco local de uma instância e o download podia atingir a outra. A segunda instância foi retirada até corrigir os estados locais.

## Opções consideradas

- Armazenamento local: solução anterior, demonstrada pelo código e pelo incidente.
- S3 privado: escolhido em 10/08/2021.
- **Needs Input:** não há comparação registrada com filesystem compartilhado ou outros serviços; não apresentá-los como alternativas discutidas.

## Decisão

Armazenar anexos em S3 e entregar downloads por URLs pré-assinadas de curta duração. O serviço introduzido em 11/08 usa dez minutos. A conversa registra bucket com bloqueio de acesso público, criptografia e role da aplicação limitada a put/get. Os arquivos existentes seriam copiados antes da limpeza local.

## Consequências positivas

- Upload e download deixam de depender do disco da instância que recebeu a requisição.
- O arquivo não se torna público permanentemente.
- Em 18/08, o time relatou cerca de 41 mil arquivos copiados e testes alternando instâncias.

## Consequências negativas

Foi necessária migração arquivo a arquivo, com conferência de contagens antes de apagar os originais. A aplicação passou a utilizar o serviço externo para armazenar e entregar anexos.

## Evidências

- [Slack de arquitetura](../../contexto/slack/arquitetura.md): decisão de 10/08/2021 e conclusão em 18–19/08.
- Commits `72295a3`, `1eec607` e `220dd2e`: disco, acesso temporário e comando de migração.
- [Armazenamento de anexos](../../app/Anexos/ArmazenamentoAnexos.php), [controlador](../../app/Http/Controllers/AnexoController.php) e [configuração](../../config/filesystems.php).

## Needs Input

Não foram recuperadas comparação de custos, estratégia de retenção nem configuração provisionada do bucket/role. O relato de segurança não substitui verificação da infraestrutura atual.
