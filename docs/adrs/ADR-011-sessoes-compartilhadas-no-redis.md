# ADR-011 — Sessões compartilhadas no Redis

- Status: Accepted
- Data: 2021-08-10
- relates to: [ADR-009](ADR-009-migracao-da-vps-para-aws.md)
- relates to: [ADR-010](ADR-010-anexos-privados-no-s3.md)

## Contexto

Ao alternar entre instâncias, o painel perdia a sessão em arquivo e pedia novo login.

## Opções consideradas

Arquivos locais existentes ou Redis compartilhado. **Needs Input:** não há outras alternativas registradas.

## Decisão

Usar o Redis já disponível no ElastiCache como driver de sessão do painel.

## Consequências positivas

A equipe recolocou duas instâncias atrás do balanceador em 18/08 sem depender da sessão em disco local.

## Consequências negativas

A sessão passa a depender da conexão Redis. **Needs Input:** não há registro do impacto em capacidade ou de uma indisponibilidade resultante.

## Evidências

`contexto/slack/arquitetura.md`, 2021-08-10 10:46–11:13 e 18/08 08:50; `4e96d46` em `config/session.php`; `docs/postmortems/2022-04-12-deploy-travado.md`, infraestrutura.
