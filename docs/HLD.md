# Horalis — HLD do estado atual

Referência: HEAD `683762ff17c93179b597bb06c703a80d82d82d06`. Inspeção estática do código e das configurações; aplicação e testes de execução não foram iniciados. O Compose descreve o ambiente local, não a produção. Os relatos de AWS de 2021/2022 são históricos: topologia de produção atual é **Needs Input**.

## 1. Objetivo técnico

Oferecer agenda por clínica, painel de recepção, API para o app do paciente, cadastros, anexos e lembretes de consultas. O app mobile não está neste repositório. A base tecnológica é PHP 8.2/Laravel 10, com HTML Blade e API JSON no mesmo monólito — [ADR-001](adrs/ADR-001-monolito-laravel-com-blade.md) e [ADR-006](adrs/ADR-006-api-rest-versionada.md).

Fontes: [`composer.json`](../composer.json), [`routes/web.php`](../routes/web.php), [`routes/api.php`](../routes/api.php). Capacidade, metas de latência, disponibilidade, RPO/RTO e volume de clínicas na instalação atual: **Needs Input**, não deduzidos do tamanho do código.

## 2. Arquitetura geral

Monólito com processos separados para HTTP, fila e agendamento. Não há evidência de microsserviço da agenda, GraphQL ou Meilisearch vigentes; o documento [`ARQUITETURA.md`](ARQUITETURA.md) é de 2019 e não é uma especificação atual.

| Serviço local | Tecnologia declarada | Papel e comunicação |
|---|---|---|
| `nginx` | Nginx 1.27.5-alpine | Entrada HTTP `localhost:8080`, conteúdo público e FastCGI para `app:9000`. |
| `app` | PHP 8.2.34-FPM, Laravel 10 | Painel/API; PostgreSQL por PDO/SQL, Redis por Predis/RESP, S3Mock por API S3/HTTP. |
| `worker` | Mesma imagem PHP/Laravel | `queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`; Redis, PostgreSQL e adaptadores de envio. |
| `scheduler` | Mesma imagem PHP/Laravel | `schedule:work`; executa o enfileirador, consulta PostgreSQL e usa Redis. |
| `postgres` | PostgreSQL 16.15-alpine | Dados relacionais no schema `public`; volume `postgres-data`. |
| `redis` | Redis 7.2.16-alpine | Filas, cache, locks e sessões compartilhadas. |
| `s3` | Adobe S3Mock 4.7.0 | Bucket local de anexos, API S3/HTTP na porta 9090; download direto por URL temporária. |

Fontes: [`docker-compose.yml`](../docker-compose.yml), [`Dockerfile`](../docker/Dockerfile), [`Nginx`](../docker/nginx/default.conf), [`config/database.php`](../config/database.php), [ADR-004](adrs/ADR-004-fila-redis-para-lembretes.md), [ADR-009](adrs/ADR-009-anexos-em-s3-privado.md), [ADR-010](adrs/ADR-010-sessoes-compartilhadas-no-redis.md).

O entrypoint do FPM espera o banco, executa migrations e seed e cria um arquivo de prontidão. O seed não repete a carga quando já existe tenant. Worker e scheduler aguardam o healthcheck do app. Só PostgreSQL tem volume persistente explícito; não presumir durabilidade de Redis/S3Mock após recriação. Fonte: [`entrypoint.sh`](../docker/entrypoint.sh), [`DatabaseSeeder.php`](../database/seeders/DatabaseSeeder.php).

Integrações externas implementadas: Meta WhatsApp Cloud API por HTTPS/JSON; Twilio por HTTPS/formulário; Sentry via SDK se houver DSN. No [exemplo local](../.env.example), canais são `log` e DSN está vazio: implementação não equivale a tráfego real. Campo de link de teleconsulta não comprova integração com plataforma de vídeo.

Diagramas do mesmo recorte: [C1](c4/horalis-c1.puml), [C2](c4/horalis-c2.puml), [C3](c4/horalis-c3.puml). A [ADR-008](adrs/ADR-008-migracao-da-operacao-para-aws.md) registra migração histórica para AWS, não uma afirmação de que o Compose reproduz a produção.

## 3. Componentes

| Agrupamento | Implementação e responsabilidade |
|---|---|
| Entrada HTTP e autenticação | [`Kernel`](../app/Http/Kernel.php), rotas e controllers; guard web para equipe, Sanctum para a API de pacientes. |
| Contexto de clínica | [`IdentificarTenant`](../app/Http/Middleware/IdentificarTenant.php), [`TenantContext`](../app/Tenancy/TenantContext.php), [`BelongsToTenant`](../app/Tenancy/BelongsToTenant.php) e [`TenantScope`](../app/Tenancy/TenantScope.php). |
| Agenda e API | Controllers de agenda/agendamento, horários e [`AgendamentoResource`](../app/Http/Resources/AgendamentoResource.php). |
| Disponibilidade | [`Agenda/Disponibilidade`](../app/Agenda/Disponibilidade.php): faixas semanais, duração, compromissos, bloqueios e feriados. |
| Persistência e proteção de campos | Models Eloquent, casts de criptografia/senha e [`HashCpf`](../app/Criptografia/HashCpf.php). |
| Anexos | [`AnexoController`](../app/Http/Controllers/AnexoController.php) e [`ArmazenamentoAnexos`](../app/Anexos/ArmazenamentoAnexos.php): metadados SQL e bytes no S3. |
| Mudança de status | [`AgendamentoStatusAlterado`](../app/Events/AgendamentoStatusAlterado.php), [`RegistrarMudancaDeStatus`](../app/Listeners/RegistrarMudancaDeStatus.php) e [`AvisarListaEspera`](../app/Listeners/AvisarListaEspera.php). |
| Execução fora do HTTP | [`Console/Kernel`](../app/Console/Kernel.php), comandos, [`EnviarLembreteAgendamento`](../app/Jobs/EnviarLembreteAgendamento.php), fábrica e canais de lembrete. Executados em scheduler/worker/CLI, não dentro do FPM. |

São agrupamentos documentais de classes existentes, não novos serviços nem módulos com isolamento formal.

O isolamento vigente é por tabelas compartilhadas e `tenant_id` — [ADR-013](adrs/ADR-013-tabelas-compartilhadas-com-tenant-id.md). O middleware obtém a clínica do principal autenticado e define o contexto; o scope global só restringe consultas **quando existe contexto**. O trait também preenche o tenant na criação. Não há troca de schema por clínica no HEAD.

Console e fila não passam pelo middleware HTTP: o enfileirador percorre tenants com filtro explícito; o relatório filtra por tenant; o job leva ID global do agendamento e o carrega sem configurar contexto tenant. A intenção histórica de transportar tenant no payload não deve ser confundida com essa implementação.

## 4. Fluxo de requisição e processamento

**Painel:** navegador → Nginx → FastCGI/FPM → stack web (cookies, sessão, CSRF) → autenticação → identificação de tenant → controller → Eloquent/PostgreSQL → Blade ou redirect. Login regenera sessão; logout a invalida. Fonte: [`LoginController`](../app/Http/Controllers/Auth/LoginController.php).

**API:** app externo → `/api/v1/auth/token`, informando clínica por slug, email e senha → contexto da clínica → validação do paciente → token Sanctum. Chamadas protegidas passam por `auth:sanctum` e depois `tenant`; a clínica é derivada do principal autenticado, não de um header livre. Ver [ADR-007](adrs/ADR-007-tokens-opacos-com-sanctum.md) e [`AuthController`](../app/Http/Controllers/Api/V1/AuthController.php).

Criação/reagendamento na API usa transação e `lockForUpdate()` no profissional; conflito responde 409, slot fora da agenda 422. Reagendamento cria o novo registro e cancela o anterior na mesma transação. No painel, checagem de bloqueio/conflito precede inserção sem lock/transação equivalente; não afirmar garantia universal contra duplo agendamento. Fontes: controllers de [API](../app/Http/Controllers/Api/V1/AgendamentoController.php) e [painel](../app/Http/Controllers/AgendamentoController.php).

**Lembretes:** scheduler roda `lembretes:enfileirar` a cada dez minutos com `withoutOverlapping`. Por clínica, busca próximos eventos em janela de 24 horas, status agendado/confirmado e sem envio registrado; `Cache::add` deduplica por uma hora antes de publicar na fila. O worker consome o job, reconsulta estado, envia por canal elegível e só então grava `lembrete_enviado_em`.

O job define três tentativas, timeout de 30 segundos e backoff `[30,120,300]`; o worker tem timeout declarado de 60 segundos. Ordem vigente WhatsApp com opt-in → SMS, com fallback em falha; ambos inaptos/falhos produzem exceção. Com drivers locais `log`, somente há registro, mas o job ainda marca envio. Fontes: [`EnfileirarLembretes`](../app/Console/Commands/EnfileirarLembretes.php), [`job`](../app/Jobs/EnviarLembreteAgendamento.php), [`config/lembretes.php`](../config/lembretes.php), [ADR-005](adrs/ADR-005-interface-de-canais-de-lembrete.md), [ADR-015](adrs/ADR-015-whatsapp-com-fallback-para-sms.md), [ADR-016](adrs/ADR-016-remocao-do-canal-de-email.md). Não há canal de e-mail de lembrete vigente.

**Eventos e lista de espera:** `alterarStatus()` persiste e despacha evento interno somente quando o status muda. Os listeners são síncronos, sem `ShouldQueue` nem broadcast. Cancelamento procura entradas da mesma clínica/data, profissional igual ou indiferente, marca todas as elegíveis como avisadas e escreve log; não filtra serviço, não reserva vaga e não envia WhatsApp/SMS. Fonte: [`AvisarListaEspera`](../app/Listeners/AvisarListaEspera.php), [ADR-014](adrs/ADR-014-eventos-de-mudanca-de-status.md).

**Anexos:** controller valida arquivo, serviço envia bytes ao disco explicitamente `s3` e grava metadados; download devolve redirect para URL temporária de dez minutos. O navegador baixa diretamente do endpoint público do S3Mock local. `FILESYSTEM_DISK=local` não muda o disco fixado por esse serviço.

## 5. Modelo de dados

| Entidades | Relações e dados relevantes |
|---|---|
| `tenants`, `users` | Clínica, fuso e equipe; usuário com tenant e papel; email de usuário globalmente único. |
| `pacientes`, `profissionais`, `servicos` | Cadastros da clínica; paciente tem senha, CPF cifrado, `cpf_hash` e opt-in de WhatsApp. |
| `disponibilidades`, `bloqueios` | Faixas semanais por profissional e bloqueios pontuais/por período; bloqueio pode ser geral. |
| `agendamentos` | Paciente, profissional e serviço; início/fim, status, convênio, notas cifradas, URL de teleconsulta e marcador de lembrete. |
| `anexos` | Referência ao agendamento e metadados do objeto, não os bytes. |
| `lista_espera` | Tenant/paciente, profissional/serviço opcionais, data desejada, observação e `avisado_em`. |
| Infraestrutura | `personal_access_tokens`, `failed_jobs`, `password_resets` e controle de migrations. Fila de execução é Redis, não tabela SQL de jobs. |

Fontes: [`migrations`](../database/migrations), [`Models`](../app/Models), [`config/queue.php`](../config/queue.php).

Sete tabelas clínicas receberam `tenant_id` nullable e índices na [migração de unificação](../database/migrations/2022_06_09_162000_add_tenant_id_to_tabelas_da_clinica.php); `lista_espera` já nasce com tenant obrigatório. `tenants.schema` foi [removido](../database/migrations/2022_06_28_113000_remove_schema_from_tenants_table.php). Email de paciente é único por tenant; `cpf_hash` tem índice não único e a aplicação checa duplicidade. FKs por IDs simples não impõem igualdade de tenant entre entidades, e não há RLS nas migrations examinadas.

As migrations descrevem estrutura pretendida; não comprovam execução numa base existente nem conversão de dados antigos. O comando [`pacientes:criptografar`](../app/Console/Commands/CriptografarDadosPacientes.php) deve ser distinguido do entrypoint: este não o chama.

## 6. Interfaces públicas

| Interface | Operações declaradas |
|---|---|
| Público web | `GET /health`; `GET /login`, `POST /login` para guest. |
| Painel autenticado | `POST /logout`; `GET /` e `/agenda`; `GET /agendamentos/novo`; `POST /agendamentos`; `PATCH /agendamentos/{id}/status`. |
| Cadastros/anexos | `GET /pacientes`, `/pacientes/busca`, `/pacientes/{id}`; `POST /pacientes`; `GET /profissionais`, `/lista-espera`; `POST /agendamentos/{id}/anexos`; `GET /anexos/{id}`. |
| API sem token prévio | `POST /api/v1/auth/token`. |
| API autenticada e tenant | `GET /api/v1/horarios`; `GET /api/v1/agendamentos` (20 por página); `POST /api/v1/agendamentos` (inclui `reagendar_de`); `DELETE /api/v1/agendamentos/{id}` (cancelamento lógico). |
| CLI | `php artisan lembretes:enfileirar`; `php artisan relatorios:faltas {clinica} {--mes=}` (slug e mês opcional `AAAA-MM`); `php artisan pacientes:criptografar`. |

Fontes: [`routes/web.php`](../routes/web.php), [`routes/api.php`](../routes/api.php), [`RouteServiceProvider`](../app/Providers/RouteServiceProvider.php), [`Commands`](../app/Console/Commands).

A API usa JSON e limite configurado de 60 requisições/minuto por usuário resolvido ou IP. Não há nessas rotas refresh/revogação de token, cadastro público de paciente ou webhook de entrega. O HLD não presume interfaces existentes só porque o framework permite implementá-las.

## 7. Escalabilidade

Fila separa tempo de entrega do caminho HTTP; sessões/cache centralizados e anexos externos retiram dependências locais do FPM. A separação decorre das [ADRs 004](adrs/ADR-004-fila-redis-para-lembretes.md), [009](adrs/ADR-009-anexos-em-s3-privado.md) e [010](adrs/ADR-010-sessoes-compartilhadas-no-redis.md). O uso desses mecanismos não comprova múltiplas réplicas em produção atual.

O Compose declara uma instância por serviço, sem política de HA/autoscaling. PostgreSQL concentra dados de todas as clínicas; Redis concentra filas, locks, cache e sessões. A API serializa escritas concorrentes por profissional; o painel não adere ao mesmo lock. Há paginação em parte das consultas, mas agenda e listas usam `get()`. Fontes: [`Compose`](../docker-compose.yml), [`AgendaController`](../app/Http/Controllers/AgendaController.php), [`ListaEsperaController`](../app/Http/Controllers/ListaEsperaController.php).

Limites de carga, tamanho dos índices, métricas de contenção, estratégia de réplicas, dimensionamento de workers e políticas de retenção: **Needs Input**. Não se propõe nova infraestrutura neste documento.

## 8. Segurança

Painel usa autenticação de sessão, cookies e CSRF; senhas usam cast `hashed` com bcrypt configurado. Pacientes usam tokens opacos Sanctum; expiração global é `null` e a emissão não define validade. A configuração mantém guard `web`, portanto não se afirma exclusividade absoluta de Bearer em toda condição. Fontes: [`config/auth.php`](../config/auth.php), [`config/sanctum.php`](../config/sanctum.php), [`Kernel`](../app/Http/Kernel.php).

CPF e notas clínicas usam casts `encrypted` com cipher AES-256-CBC configurado. Busca exata usa HMAC-SHA256 com chave própria e normalização de dígitos; não se pesquisa o ciphertext. [ADR-011](adrs/ADR-011-criptografia-de-campos-sensiveis.md) e [ADR-012](adrs/ADR-012-busca-de-cpf-com-hmac.md). Criptografia de campo não substitui isolamento: a própria aplicação consegue descriptografar os registros que consulta.

Anexos aceitam PDF/JPG/JPEG/PNG/TXT até 10 MiB na aplicação, embora Nginx/PHP admitam 20M. URLs temporárias reduzem exposição permanente, mas são credenciais de acesso até expirar. Não há evidência suficiente de antivírus, retenção ou rotação de chaves. Fonte: [`AnexoController`](../app/Http/Controllers/AnexoController.php).

Papéis estão no model, mas rotas não aplicam autorização por papel e policies estão vazias. O exemplo local habilita debug, usa HTTP e contém material de desenvolvimento que não é reproduzido aqui. CORS permite origens/métodos/headers amplos, sem credenciais. Isso não comprova configuração de produção. Fontes: [`User`](../app/Models/User.php), [`AuthServiceProvider`](../app/Providers/AuthServiceProvider.php), [`config/cors.php`](../config/cors.php), [`.env.example`](../.env.example).

## 9. Observabilidade

O exemplo local usa logs `stderr/debug`; o default do arquivo é `stack → single`, não a configuração `daily` apenas disponível. Mudanças de status registram IDs, tenant, antes/depois e usuário; fallback registra falhas; canal `log` registra telefone e conteúdo do lembrete. Fontes: [`config/logging.php`](../config/logging.php), [`RegistrarMudancaDeStatus`](../app/Listeners/RegistrarMudancaDeStatus.php), [`CanalComFallback`](../app/Lembretes/CanalComFallback.php), [`LogCanal`](../app/Lembretes/Canais/LogCanal.php).

[`Handler`](../app/Exceptions/Handler.php) integra captura Sentry; DSN vazio no exemplo e tracing sample rate zero não comprovam exportação de telemetria. `/health` retorna JSON constante e não verifica banco/fila; healthcheck do Compose verifica arquivo de prontidão criado na inicialização. Não foram localizados endpoints próprios de métricas, dashboards, alertas ou SLOs nos arquivos inspecionados. Operação real: **Needs Input**.

## 10. Riscos e lacunas

São observações do código, não novas decisões nem falhas reproduzidas em runtime.

| Risco observado | Evidência / limite |
|---|---|
| Isolamento depende de contexto ativo e disciplina fora do HTTP | [`TenantScope`](../app/Tenancy/TenantScope.php) não filtra sem contexto; contexto singleton tem `limpar()`, sem chamada observada em `app/`; job usa ID global. SQL cru pode escapar do scope, como já reconhecido na ADR-013. |
| Integridade cruzada de clínicas não é assegurada pelo banco | Tenant nullable em tabelas antigas e FKs simples; não foram encontradas constraints compostas de tenant/RLS. |
| Duplo agendamento por concorrência no painel | Check e insert separados no [`controller`](../app/Http/Controllers/AgendamentoController.php); lock da API não protege caminhos que não o usam. |
| Lembretes não têm entrega exactly-once | Envio precede marcador SQL; falha entre ambos permite duplicação. Cache é marcado antes do dispatch e pode atrasar nova publicação; job atrasado não compara horário atual da consulta. |
| Lista de espera marcada sem comunicação efetiva | [`Listener`](../app/Listeners/AvisarListaEspera.php) registra log e `avisado_em`, sem envio/reserva; executa sincronamente, inclusive durante transação da API. |
| Anexos podem ficar órfãos | Upload S3 precede insert SQL sem compensação no [`serviço`](../app/Anexos/ArmazenamentoAnexos.php); não há atomicidade entre os dois armazenamentos. |
| Persistência e readiness locais limitadas | Redis/S3Mock sem volume explícito; arquivo de prontidão não monitora continuamente dependências. |
| Autorização e ciclo de vida de tokens incompletamente definidos | Papéis sem políticas aplicadas; token sem validade automática configurada; regras operacionais são **Needs Input**. |
| Dados pessoais em logs e query string | Driver `log` grava telefone/conteúdo; busca de CPF usa GET. Retenção/acesso aos logs são **Needs Input**. |
| Calendário e fusos | App e tenant têm fusos; migrations usam timestamps sem timezone; feriados móveis em [`config/feriados.php`](../config/feriados.php) cobrem apenas 2019/2020. Não afirmar normalização universal UTC. |

Permanecem **Needs Input**: ambiente e overrides efetivos, produção atual, backups, RPO/RTO, gestão/rotação de segredos, estado real das migrations e conversões, provedores habilitados, callbacks de entrega, retenção/consentimento e requisitos de autorização. A ausência dessas fontes não autoriza completar a arquitetura com práticas presumidas.
