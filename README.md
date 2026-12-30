# Horalis — Arqueologia de decisões com IA

[English version below](#horalis--decision-archaeology-with-ai) · [Enunciado original / Original assignment](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md)

## Descrição

Desafio do **MBA em Engenharia de Software com IA da Full Cycle**. A Horalis é um sistema de agendamento para clínicas. O exercício foi reconstruir por que a arquitetura mudou entre 2019 e 2025 e mostrar como ela funciona hoje, sem alterar a aplicação.

Um exemplo resume o desafio. Em 2023, uma mensagem atribuiu a mudança do banco à redução de custos. A ata de 2022 registra outro motivo: evitar novas falhas durante atualizações. Segundo o [postmortem](docs/postmortems/2022-04-12-deploy-travado.md), as últimas clínicas na ordem de migração ficaram mais de cinco horas sem acesso. A economia foi consequência. A [ADR-013](docs/adrs/ADR-013-schema-unico-com-escopo-por-tenant.md) mostra as duas versões e por que a ata prevaleceu.

## Como navegar

1. [Índice de decisões](docs/adrs/README.md) — linha do tempo, relações e sete candidatos descartados. Cada ADR registra uma decisão, alternativas, consequências e fontes.
2. [HLD](docs/HLD.md) — como o sistema funciona hoje, incluindo riscos e limites do que foi possível verificar.
3. [C1](docs/c4/horalis-c1.puml) → [C2](docs/c4/horalis-c2.puml) → [C3](docs/c4/horalis-c3.puml) — pessoas e integrações, processos e dados, depois componentes da aplicação. São fontes PlantUML com a biblioteca C4.

## Ferramentas e investigação

Usei o **GPT-6.3 Astra no OpenCode** para organizar hipóteses, confrontar fontes, escrever os documentos e revisar referências. Consultei as aulas de Design Docs pelo MCP do Docmost para definir o método. As evidências sobre a Horalis vêm do fork. Git serviu para verificar datas, arquivos e mudanças; PlantUML e Mermaid para gerar e conferir os desenhos.

1. Comecei pela [nota da Camila](contexto/LEIA-ME.md) e percorri os 163 commits da base em ordem cronológica. Separei a data do fato da data em que os documentos foram exportados.
2. Cruzei as alterações com as atas, o e-mail da DPO, os dois canais de Slack, a arquitetura antiga e o postmortem. Apliquei os três critérios: estrutural, evidente e estável. Onde o motivo ou as opções não aparecem, registrei `Needs Input`.
3. Conferi rotas, modelos, configuração, jobs e serviços do Compose. Escrevi as ADRs e o índice, desenhei o C4 e consolidei o HLD a partir desse mesmo levantamento. Usei o código atual como referência no lugar de um FDD.
4. Revisei hashes, caminhos históricos, links, ordem das datas e correspondência entre grafo e metadados. Validei os três arquivos PlantUML com `-checkonly` e gerei SVGs locais. Renderizei o Mermaid localmente em Chromium. A análise foi estática, sem subir a aplicação.

## Prompts adaptados do enunciado

Estes dois prompts são adaptações das instruções do desafio e do trabalho realizado. Foram redigidos para repetir a investigação e a revisão, não como transcrições literais da sessão.

```text
Para cada candidata, separe o que mudou, quando e por quê. Aponte commit,
caminho e trecho datado do rastro. Aplique os 3 Es antes de escrever a ADR.
Se duas fontes discordarem, apresente ambas e justifique a preferência.
Se faltar o motivo ou uma alternativa, escreva Needs Input. Não complete
a história com uma prática que apenas parece razoável.
```

```text
Reconstrua o estado atual a partir dos serviços do Compose e siga uma
reserva e um lembrete pelo código. Confira o que entra e sai de cada
processo. Compare o inventário com HLD e C4. Diferencie padrão local,
integração configurável e relato histórico. Para cada seta do grafo de
ADRs, exija a mesma relação nos metadados.
```

## Erros da IA encontrados na revisão

| Erro | Evidência e correção |
|---|---|
| A primeira versão da ADR-015 dizia que a integração com WhatsApp preservou o contrato do canal. | A auditoria independente apontou que `16d93d2` acrescentou `aceita(Paciente $paciente): bool` à [interface](app/Lembretes/CanalLembrete.php). Conferi o diff e corrigi a ADR: a abstração foi reaproveitada, mas o contrato mudou. |
| O primeiro inventário não identificou o serviço `s3` pelo nome. | O filtro gerado aceitava letras, hífen e sublinhado, mas não dígitos. A imagem `adobe/s3mock` apareceu sem serviço associado. Repeti a leitura incluindo dígitos e registrei `s3` no HLD e no C2. |
| A primeira busca por `sentry` não encontrou a chamada no handler. | A busca distinguia maiúsculas de minúsculas. [Handler](app/Exceptions/Handler.php) importa `Sentry` e chama `Integration::captureUnhandledException`. Corrigi a busca e incluí a integração condicionada à configuração. |

---

# Horalis — Decision archaeology with AI

## Description

This **Full Cycle MBA in Software Engineering with AI** assignment reconstructs how a clinic scheduling system evolved from 2019 to 2025. The goal was to explain past choices and describe the current system without changing application code.

For example, a 2023 chat attributed database consolidation to savings. The 2022 minutes explicitly described savings as a side effect. The team wanted to stop deployment failures while clinics were on different schema versions. [ADR-013](docs/adrs/ADR-013-schema-unico-com-escopo-por-tenant.md) compares the accounts.

## Reading order

1. [Decision index](docs/adrs/README.md): timeline, relationship graph, individual records and seven excluded candidates.
2. [High-level design](docs/HLD.md): current behavior, risks and limits of the evidence.
3. [Context](docs/c4/horalis-c1.puml), [containers](docs/c4/horalis-c2.puml) and [application components](docs/c4/horalis-c3.puml): C4 diagrams in PlantUML.

## Tools and workflow

I used **GPT-6.3 Astra in OpenCode** to organize hypotheses, compare evidence, draft documentation and review references. Docmost course notes supplied the method. The fork supplied the evidence.

I started with Camila’s [export notes](contexto/LEIA-ME.md), reviewed the 163 base commits chronologically and compared changes with minutes, email, Slack, the original design and the incident report. I screened candidates for structural impact, a clear need to preserve the rationale and stability. Missing evidence is marked `Needs Input`.

I checked current routes, models, jobs and Compose services before writing the records and index, drawing C4 and consolidating the HLD. I checked Git references, links, chronology and graph consistency, ran PlantUML `-checkonly`, generated local SVGs and rendered Mermaid locally in Chromium. This was a static review; the application was not started.

## Adapted prompts

These prompts adapt the assignment and the investigation into repeatable instructions. They are not verbatim transcripts of the session.

```text
Separate what changed, when and why. Cite a commit, a file and a dated
source. Screen each candidate before drafting. Explain conflicting accounts
and mark missing reasons or alternatives as Needs Input.
```

```text
Trace one booking and one reminder through today's code. Compare Compose
services with the HLD and C4. Separate local defaults from configurable
integrations and historical reports. Match each graph edge to ADR metadata.
```

## AI errors caught during review

- The first version of ADR-015 claimed the channel contract stayed unchanged. An independent review flagged `16d93d2`. I checked the diff: it added `aceita()` to the channel interface. The corrected record distinguishes reusing an abstraction from keeping its contract unchanged.

- The inventory filter excluded digits and missed the `s3` service name. The orphaned S3Mock image exposed the mistake. Including digits restored the service in C2 and the HLD.
- A case-sensitive search for `sentry` missed the handler integration. The `Sentry` import and exception capture call confirmed the configurable reporting path.
