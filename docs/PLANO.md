# Plano mínimo para resolver o DESAFIO.md

## Objetivo e limites

Entregar somente a documentação obrigatória do desafio, sustentada por código, histórico e rastros. Usar o fork e a branch existentes, sem criar outro ambiente de trabalho, modificar a aplicação ou reescrever o histórico.

Esta solicitação cobre apenas elaborar e salvar o plano em `docs/PLANO.md`. Executar o desafio, criar commits e publicar na `main` dependem de solicitação posterior.

## Entregáveis

| Caminho | Conteúdo mínimo |
|---|---|
| `docs/adrs/ADR-NNN-titulo-em-kebab-case.md` | 8 ADRs MADR, uma decisão por arquivo, numeradas de 001 a 008 em ordem cronológica. Ampliar somente se necessário para atender às relações obrigatórias entre decisões. Limite absoluto: 16. |
| `docs/adrs/README.md` | Índice cronológico, relações Mermaid e pelo menos 4 candidatos descartados com evidência e justificativa pelos 3 Es. |
| `docs/HLD.md` | As 10 seções exigidas, descrevendo o HEAD e ligando escolhas às ADRs vigentes. |
| `docs/c4/horalis-c1.puml` | Contexto atual. |
| `docs/c4/horalis-c2.puml` | Containers atuais, com tecnologia ou protocolo em todas as relações. |
| `docs/c4/horalis-c3.puml` | Componentes do container da aplicação. |
| `README.md` | Ferramentas de IA utilizadas, organização do trabalho, pelo menos 2 prompts reais, 2 erros reais da IA com evidência e correção, e navegação da entrega. |

Não criar relatórios auxiliares, scripts, automações, novos testes ou outros documentos. Anotações necessárias à investigação ficam na sessão e alimentam diretamente os entregáveis.

## Execução

### 1. Investigar somente o necessário

- Conferir branch, HEAD, histórico completo e alterações preexistentes.
- Ler `contexto/LEIA-ME.md`, atas, e-mail, Slack, `docs/ARQUITETURA.md` e o postmortem.
- Cruzar os candidatos com commits e arquivos. Inspecionar o código atual para o HLD e o C4, sem executar a aplicação por padrão.
- Selecionar 8 decisões pelos 3 Es e pelo menos 4 exclusões justificadas. Não transformar correções pontuais, formatação ou experimentos automaticamente em ADR.
- Registrar na sessão os prompts usados e os erros concretos da IA à medida que ocorrerem, para não inventar o relato do README.

**Cuidados essenciais:** o documento de arquitetura de 2019 não representa o estado atual; datas dos exports não são datas das decisões; a motivação da unificação deve confrontar a ata de 2022 com o relato posterior sobre economia.

### 2. Escrever ADRs e índice

- Para cada ADR: status permitido, data `AAAA-MM-DD` sustentada por fonte, contexto, opções, decisão e consequências positivas e negativas.
- Citar pelo menos um hash existente e um arquivo por ADR, além dos rastros disponíveis para o porquê.
- Usar literalmente **Needs Input** quando faltarem informações; registrar divergências e justificar a fonte adotada.
- Documentar relações sustentadas pelas fontes com links. Substituição e emenda devem aparecer nos dois registros, e uma ADR substituída deve ter status Superseded.
- Produzir a tabela cronológica e o Mermaid a partir dessas mesmas relações, sem arestas adicionais.
- Incluir os 4 candidatos excluídos, com evidência e análise de estrutural, evidente e estável.

### 3. Escrever HLD e C4

- Conferir rotas, controllers, tenancy, models e migrations, filas, lembretes, anexos, eventos e configurações usadas no HEAD.
- Cobrir no HLD: objetivo técnico, arquitetura geral, componentes, fluxo de requisição, modelo de dados, interfaces públicas, escalabilidade, segurança, observabilidade e riscos.
- Usar o Compose como evidência do ambiente local, não como prova da produção. Conferir os serviços `nginx`, `app`, `worker`, `scheduler`, `postgres`, `redis` e `s3`.
- Não apresentar componentes removidos, planos históricos ou infraestrutura não comprovada como atuais.
- Criar os 3 diagramas com a biblioteca C4-PlantUML, coerentes com o HLD. Compilar o primeiro assim que pronto e os três ao final.

### 4. Substituir o README

- Relatar somente ferramentas, prompts, sequência de investigação e erros efetivamente ocorridos.
- Incluir os mínimos exigidos: 2 prompts em blocos de código e 2 erros concretos com evidência e correção.
- Explicar onde estão ADRs, índice, HLD e C4 e a ordem de leitura.
- Linkar o enunciado original, sem modificar os rastros ou depender de adicionar o `DESAFIO.md` local à entrega.

### 5. Conferir os critérios obrigatórios

- ADRs: quantidade, nomes, sequência, datas, seções, status, decisão única, evidências, Needs Input, divergências e relações.
- Validar cada hash com `git cat-file -e` e cada caminho no HEAD ou no histórico de `main`.
- Índice: todas as ADRs, 4 exclusões justificadas e correspondência entre Mermaid e metadados; conferir renderização.
- HLD e C4: mesmo estado atual, nenhuma omissão de container, links para ADRs vigentes e protocolos no C2.
- Compilar os diagramas com o JAR oficial do PlantUML, mantido fora do repositório:

```bash
java -jar "$PLANTUML_JAR" -checkonly "docs/c4/*.puml"
```

`PLANTUML_JAR` deve apontar para o JAR real. O resultado exigido é código 0.

- README: conferir todos os elementos obrigatórios, sem fabricar erros para completar a contagem.
- Conferir a diff e arquivos não rastreados. Não alterar código, configuração, testes, rastros ou histórico do base.
- Somente se a publicação for solicitada: entregar na `main` pública, preservar a ancestralidade do base e conferir os caminhos alterados contra o SHA do base. Não usar uma comparação de `main` consigo mesma após a integração.

## Exceção do plano

O usuário escolheu `docs/PLANO.md`, apesar de esse caminho estar fora dos permitidos pelo desafio. Antes da entrega final, será necessário autorizar sua movimentação para `docs/adrs/plano-de-execucao.md` ou sua retirada da árvore entregue. Não mover ou excluir silenciosamente.

Preservar também o `DESAFIO.md` já existente e não rastreado, sem incluí-lo em commits por acidente.

## Ordem e conclusão

Investigar → ADRs e índice → HLD e C4 → README → conferência final.

O pedido atual termina quando o plano aprovado estiver salvo em `docs/PLANO.md`. A resolução do desafio não começa com essa gravação.
