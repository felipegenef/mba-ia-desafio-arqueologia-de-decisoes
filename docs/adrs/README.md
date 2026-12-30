# Decisões da Horalis

Leia pela data da escolha, não pela data de exportação dos rastros. Onde não há ata, a ADR identifica o marco observável. `Accepted` não significa que todo detalhe original continua igual: confira as emendas.

## Linha do tempo

Número | Título | Status | Data
---|---|---|---
[ADR-001](ADR-001-monolito-laravel-com-blade.md) | Monólito Laravel com Blade | Accepted | 2019-04-02
[ADR-002](ADR-002-um-schema-postgresql-por-clinica.md) | Um schema PostgreSQL por clínica | Superseded | 2019-04-02
[ADR-003](ADR-003-envio-sincrono-de-lembretes-por-e-mail.md) | Envio síncrono de lembretes por e-mail | Superseded | 2019-06-03
[ADR-004](ADR-004-captura-de-excecoes-com-sentry.md) | Captura de exceções com Sentry | Accepted | 2019-09-10
[ADR-005](ADR-005-fila-redis-para-lembretes.md) | Fila Redis para lembretes | Accepted | 2020-02-12
[ADR-006](ADR-006-canais-de-lembrete-intercambiaveis-com-sms.md) | Canais de lembrete intercambiáveis com SMS | Accepted | 2020-03-10
[ADR-007](ADR-007-api-rest-versionada-na-url.md) | API REST versionada na URL | Accepted | 2021-02-17
[ADR-008](ADR-008-tokens-revogaveis-com-sanctum.md) | Tokens revogáveis com Sanctum | Accepted | 2021-02-17
[ADR-009](ADR-009-migracao-da-vps-para-aws.md) | Migração da VPS para AWS | Accepted | 2021-06-07
[ADR-010](ADR-010-anexos-privados-no-s3.md) | Anexos privados no S3 | Accepted | 2021-08-10
[ADR-011](ADR-011-sessoes-compartilhadas-no-redis.md) | Sessões compartilhadas no Redis | Accepted | 2021-08-10
[ADR-012](ADR-012-criptografia-de-campos-com-busca-por-cpf.md) | Criptografia de campos com busca por CPF | Accepted | 2022-05-04
[ADR-013](ADR-013-schema-unico-com-escopo-por-tenant.md) | Schema único com escopo por tenant | Accepted | 2022-05-20
[ADR-014](ADR-014-evento-interno-para-mudanca-de-status.md) | Evento interno para mudança de status | Accepted | 2022-10-04
[ADR-015](ADR-015-whatsapp-cloud-api-com-fallback-para-sms.md) | WhatsApp Cloud API com fallback para SMS | Accepted | 2023-09-12

## Relações

Leia da origem para o destino. Os vínculos inversos de substituição e emenda usam a mesma seta. Nós sem seta não têm relação formal demonstrada.

```mermaid
flowchart TD
    A1["001 · Monólito Laravel com Blade"]
    A2["002 · Um schema PostgreSQL por clínica"]
    A3["003 · Envio síncrono de lembretes por e-mail"]
    A4["004 · Captura de exceções com Sentry"]
    A5["005 · Fila Redis para lembretes"]
    A6["006 · Canais de lembrete intercambiáveis com SMS"]
    A7["007 · API REST versionada na URL"]
    A8["008 · Tokens revogáveis com Sanctum"]
    A9["009 · Migração da VPS para AWS"]
    A10["010 · Anexos privados no S3"]
    A11["011 · Sessões compartilhadas no Redis"]
    A12["012 · Criptografia de campos com busca por CPF"]
    A13["013 · Schema único com escopo por tenant"]
    A14["014 · Evento interno para mudança de status"]
    A15["015 · WhatsApp Cloud API com fallback para SMS"]
    A5 -->|supersedes| A3
    A6 -->|depends on| A5
    A7 -->|relates to| A1
    A8 -->|depends on| A7
    A9 -->|relates to| A5
    A10 -->|relates to| A9
    A11 -->|relates to| A9
    A11 -->|relates to| A10
    A13 -->|supersedes| A2
    A13 -->|depends on| A12
    A13 -->|relates to| A8
    A15 -->|amends| A6
```

## Por que manter três decisões com lacunas?

Os 3 Es orientam a seleção abaixo. São critérios desta reconstrução, não motivos atribuídos à equipe original. Nas três ADRs, `Needs Input` sinaliza o que faltou nas fontes.

| Registro | Estrutural: o que mudou? | Evidente: por que preservar o contexto? | Estável: o que persistiu? |
|---|---|---|---|
| [004 · Sentry](ADR-004-captura-de-excecoes-com-sentry.md) | O tratamento central de exceções passou a integrar um serviço externo (`2bc64ae`). | O [postmortem](../postmortems/2022-04-12-deploy-travado.md) atribui ao Sentry a detecção e o agrupamento das falhas, algo que o log local sozinho não explica. | A integração de 2019 aparece no incidente de 2022, na atualização de 2024 (`4e03756`) e no [handler atual](../../app/Exceptions/Handler.php). |
| [009 · AWS](ADR-009-migracao-da-vps-para-aws.md) | A hospedagem mudou da VPS para aplicação e worker na AWS, com banco e Redis gerenciados. | Distinguir o ambiente relatado em produção do Compose local explica por que a equipe já dispunha de ElastiCache ao mover as sessões. | O [anúncio de 07/06/2021](../../contexto/slack/arquitetura.md) e a remoção do deploy antigo (`cad4e26`) são corroborados pela infraestrutura descrita no postmortem de 2022. Não se deduz daí a topologia exata de hoje. |
| [014 · Evento de status](ADR-014-evento-interno-para-mudanca-de-status.md) | O modelo publica um evento comum ao painel e à API (`8aad4ed`). | Ler apenas os controllers não revela que um cancelamento também atualiza a lista de espera. | O log de 2022 (`9c5c3ab`) e a reação de 2023 (`3f24942`) continuam ligados ao mesmo evento no [provedor](../../app/Providers/EventServiceProvider.php). |

## Candidatos descartados

O filtro dos 3 Es pergunta se a escolha muda a estrutura, se é evidente a necessidade de preservar seu motivo e se o compromisso é estável. Uma mudança duradoura, sozinha, não basta.

| Candidato e evidência | Estrutural? | Evidente? | Estável? |
|---|---|---|---|
| Horário adiantado, `81c9949`, #geral 2022-11-08 | Não: corrigiu a comparação de fuso. | O defeito pede teste de regressão, não justificativa de arquitetura. | A correção permanece, sem política nova. |
| Troca para Pint, `d179407` e `97ab0bf` | Não muda execução ou integração. | A configuração explica a convenção. | Pode durar, mas é estilo. |
| Scout e Meilisearch, `a08461f`, `a9de541`, `307e564`, `c99efbb`, #geral 2023-06-06 | O teste introduziu um serviço. | O resultado do experimento interessa à equipe. | Não: era uma prova de conceito e foi revertida, não uma arquitetura adotada. |
| Timeout e tentativas, `83763e2`, #arquitetura 2024-03-12 | Não: os mesmos jobs e fila continuam. | Os valores explicam um incidente operacional. | Parâmetros ajustáveis à latência do provedor. |
| Laravel 10 e PHP 8.2, `40d1dc9`, #arquitetura 2023-07-05 | Não mudou o contrato nem separou o sistema. | O registro de versões explica a manutenção. | Versão sujeita a upgrades. |
| Extração de disponibilidade, `e3b2252` e `8cd4f7d` | Reuso interno, sem novo processo ou contrato externo. | O código mostra os chamadores; não há indicação de um padrão obrigatório. | O serviço permanece, mas a extração é local. |
| Tags fixas do Compose, `989d7cc` | Não muda a topologia. | A versão está no próprio Compose. | Tags são substituíveis em manutenção. |

Os marcos de 2024 e 2025 foram avaliados mesmo sem gerar nova ADR. Veja o [HLD](../HLD.md) para o resultado atual.
