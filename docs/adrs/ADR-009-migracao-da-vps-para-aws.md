# ADR-009 — Migração da VPS para AWS

- Status: Accepted
- Data: 2021-06-07
- relates to: [ADR-005](ADR-005-fila-redis-para-lembretes.md)

## Contexto

A arquitetura de 2019 colocava os serviços numa VPS. Em 11/05/2021, `69b2887` preparou a aplicação para um balanceador, sem identificar o provedor. A data do registro é 07/06, quando Rafael confirmou no canal a conclusão da migração na sexta anterior. **Needs Input:** quando a equipe aprovou a mudança e qual foi a motivação original?

## Opções consideradas

Origem e destino são conhecidos. **Needs Input:** não há comparação documentada de provedores ou justificativa para sair da VPS.

## Decisão

Hospedar aplicação e worker na AWS, com PostgreSQL no RDS e Redis no ElastiCache. O script da VPS saiu no dia seguinte ao anúncio.

## Consequências positivas

A equipe pôde reaproveitar o ElastiCache para sessões e operar com duas instâncias após externalizar o estado.

## Consequências negativas

O limite de conexões do RDS já era preocupação na reunião de 2022. **Needs Input:** não há balanço financeiro da migração.

## Evidências

`docs/ARQUITETURA.md`, Infraestrutura; `contexto/slack/arquitetura.md`, 2021-06-07 09:35 e 2021-08-10/18; `69b2887` em `app/Http/Middleware/TrustProxies.php`, `cad4e26` remove `scripts/deploy.sh`; `docs/postmortems/2022-04-12-deploy-travado.md` e `contexto/atas/2022-05-20-reuniao-tenancy.md`, opção b. O Git sozinho não identifica o provedor.
