# Horalis — arqueologia de decisões com IA

Documentação reconstruída a partir de código, histórico e rastros, sem modificar a aplicação. Base examinada: `683762ff17c93179b597bb06c703a80d82d82d06`; checkout completo, sem clone raso. [Enunciado original no repositório base](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md).

**Estado da entrega:** documentos na branch `feature/rebuild-why-legacy`, com commit, push e abertura de PR para `main` autorizados após revisão do usuário. A integração na `main` pública solicitada pelo enunciado permanece uma etapa posterior; merge não foi autorizado.

## Como navegar

| Ordem | Documento | O que consultar |
|---|---|---|
| 1 | [Índice de ADRs](docs/adrs/README.md) | Linha do tempo, ciclo de vida, grafos Mermaid e oito candidatos excluídos pelos 3 Es. |
| 2 | [ADRs 001–016](docs/adrs/README.md#linha-do-tempo) | Uma decisão por arquivo, fontes, alternativas e lacunas. |
| 3 | [HLD atual](docs/HLD.md) | Dez seções sobre o HEAD, com links para decisões vigentes e riscos observáveis. |
| 4 | [C1](docs/c4/horalis-c1.puml), [C2](docs/c4/horalis-c2.puml), [C3](docs/c4/horalis-c3.puml) | Contexto, sete containers locais e componentes da aplicação com runtimes adjacentes. |

[`docs/ARQUITETURA.md`](docs/ARQUITETURA.md), [`contexto/`](contexto) e o [postmortem](docs/postmortems/2022-04-12-deploy-travado.md) são fontes preservadas, não artefatos reescritos. O documento de 2019 não descreve a arquitetura atual.

## Ferramentas e papéis

- **GitHub Copilot App, assistente principal:** coordenação, integração das evidências, índice, HLD, C4 e este relato. A IA não foi tratada como fonte histórica.
- **Subagente `general-purpose` (`historical-evidence`):** investigação local de rastros e commits; depois, redação das 16 ADRs com nomes previamente combinados.
- **Subagente `software-architect` (`current-architecture`):** inspeção estática da arquitetura atual e revisão factual do HLD/C4. Não assumiu que configuração disponível equivale a produção ativa.
- **Git e GitHub CLI:** histórico, blobs históricos, existência de hashes, ancestralidade e consulta da release oficial do PlantUML. A publicação da branch foi autorizada separadamente após a revisão documental.
- **PlantUML oficial 1.2026.10, Java 17 e Graphviz:** compilação C4. O JAR foi mantido fora do repositório e seu SHA-256 comparado ao digest da release.
- **Mermaid CLI com Chrome headless:** renderização local dos quatro grafos em SVG, com ferramentas e saídas somente na sessão, fora do repositório.
- **Python padrão, em comandos de verificação na sessão:** conferência de estrutura, sequência, hashes, caminhos, links e relações. Nenhum script ou teste novo foi adicionado à aplicação.

Não houve execução da aplicação, uso do app mobile, teste de carga nem acesso a ambiente produtivo. Os testes existentes foram apenas fontes de expectativas para a inspeção estática; não se afirma que passaram.

## Organização da investigação

Primeiro foi registrado o estado do checkout: branch existente, base, histórico completo e arquivos preexistentes. O plano foi preservado; sua execução foi autorizada posteriormente e separadamente da gravação inicial.

A investigação então se dividiu em dois escopos independentes: o histórico começou por `contexto/LEIA-ME.md` e leu atas, e-mail, Slack, arquitetura de 2019 e postmortem antes de cruzá-los com commits; a arquitetura atual examinou rotas, controllers, models/migrations, tenancy, jobs, canais, eventos, anexos, Compose e configurações. A escrita não foi paralelizada sobre os mesmos arquivos: um agente escreveu ADRs; o assistente principal integrou os demais documentos.

Foram selecionadas 16 decisões, não apenas oito para cumprir o mínimo. Isso preservou escolhas distintas como criptografia/HMAC, API/autenticação, anexos/sessões e interface de canais/WhatsApp/retirada de e-mail. POCs, formatação, correções e manutenção sem mudança estrutural foram justificadamente excluídas.

Na redação, a evidência de código demonstrou o que foi implementado; rastros contemporâneos sustentaram o porquê. Onde faltaram motivos ou alternativas, ficou **Needs Input**. A ata de 2022 prevaleceu sobre memória posterior de economia como motivação da unificação, com ambas citadas na ADR-013. Exigência da ata sobre tenant no payload foi separada do job atual, que transporta somente ID global.

O C1 foi compilado assim que criado, antes dos níveis seguintes. HLD e diagramas passaram por revisão factual; as correções concretas abaixo foram integradas e a compilação repetida. Em seguida vieram o relato e as verificações documentais. Nenhum erro foi introduzido deliberadamente para atender ao requisito deste README.

## Prompts reais utilizados

Trechos literais dos prompts enviados aos subagentes nesta execução; os escopos completos também proibiam alterações de código/rastros, execução da aplicação e mutações Git.

### Pesquisa histórica

```text
Seu escopo independente: reconstruir TODAS decisões arquiteturais a partir de contexto/**, docs/ARQUITETURA.md, docs/postmortems/** e git log/show (incluindo código histórico quando necessário). Não estudar código atual amplamente: outro agente o fará. Leia contexto/LEIA-ME.md primeiro.
```

### Estado atual

```text
Escopo independente seu: app/** routes/** database/** config/** docker-compose.yml docker/** composer.json .env.example tests/** se necessário. Não pesquisar rastros contexto/** nem git histórico: outro agente reconstrói decisões históricas.
```

### Revisão factual

```text
Verifique nomes literais/assinaturas dos comandos CLI, relações dos containers (especial Sentry scheduler/worker e C3), completude e afirmações sem fonte. Relate problemas relevantes concretos e correção exata, ou aprovação; distinga dúvida de erro.
```

## Erros concretos da IA e correções

### 1. Omissão de runtimes na integração Sentry do C3

A primeira versão do C3 mostrava somente `http → sentry`, embora o C2 já incluísse worker e scheduler. Isso sugeria captura exclusiva do HTTP. A revisão apontou [`app/Exceptions/Handler.php:25–29`](app/Exceptions/Handler.php#L25-L29), cujo callback não depende de requisição HTTP, e a imagem compartilhada no [`docker-compose.yml`](docker-compose.yml).

**Correção:** acrescentadas relações condicionais de worker e scheduler para Sentry no [C3](docs/c4/horalis-c3.puml). A ressalva de DSN vazio no exemplo foi mantida: integração implementada não prova envio local ativo. O erro era uma omissão no diagrama gerado, não um defeito corrigido na aplicação.

### 2. Assinatura de URL representada como operação remota S3

Os rótulos iniciais eram `Envia objetos e assina URLs` no C2 e `Upload e assinatura` no C3, ambos associados ao protocolo `API S3/HTTP`. Isso confundia upload remoto com geração de URL pré-assinada pelo cliente SDK. A evidência foi [`ArmazenamentoAnexos.php:28–30,41–57`](app/Anexos/ArmazenamentoAnexos.php#L28-L57): upload é operação de storage; `temporaryUrl()` gera a URL assinada no cliente.

**Correção:** relações remotas passaram a dizer `Envia objetos`; a descrição do componente registra assinatura local pelo SDK. O caminho navegador → S3Mock após redirect foi preservado. [C2 corrigido](docs/c4/horalis-c2.puml) e [C3 corrigido](docs/c4/horalis-c3.puml).

## Verificações e limites de conclusão

A validação documental verificou numeração 001–016 sem buracos, datas em ordem, status do curso, seções MADR, existência dos hashes, caminhos citados e reciprocidade de substituições/emendas. Os caminhos históricos são conferidos no histórico da `main`, não presumidos inexistentes apenas por terem sido removidos do HEAD. A existência de um hash não basta para provar um motivo: por isso as lacunas continuam explícitas.

Para os diagramas, o comando do avaliador foi executado com o JAR oficial fora da árvore:

```bash
java -jar "$PLANTUML_JAR" -checkonly "docs/c4/*.puml"
```

Os três níveis compilaram com código 0. Não se adicionaram imagens geradas, JARs ou bibliotecas à entrega. A inspeção de conteúdo foi feita separadamente da compilação: sintaxe válida não prova arquitetura correta.

O Mermaid foi dividido em quatro recortes focados, sem grafo com mais de 15 nós, e os quatro foram renderizados localmente em SVG. Seus 13 pares de relações correspondem exatamente aos metadados das ADRs, sem arestas extras; as 16 ADRs aparecem. A ADR-014 permanece isolada por falta de relação sustentada. Usou-se sintaxe padrão de `graph LR`, sem extensões ou temas customizados; não se afirma inspeção da renderização no GitHub remoto.

O fork é público e a base oficial `683762ff17c93179b597bb06c703a80d82d82d06` foi confirmada como ancestral da `main` local. Isso não significa que os novos documentos já estejam na `main` pública: a autorização de publicação cobre branch e PR, sem merge.

### Arquivos preexistentes fora dos caminhos de entrega

`DESAFIO.md` e `docs/PLANO.md` já estavam não rastreados antes desta implementação e foram preservados integralmente no checkout local. Por autorização explícita, ambos ficam fora do commit e do PR, sem exclusão ou movimentação local. O enunciado original está linkado acima, sem depender desses arquivos para navegar a entrega publicada.
