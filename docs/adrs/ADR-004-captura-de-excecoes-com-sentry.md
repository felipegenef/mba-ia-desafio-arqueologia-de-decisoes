# ADR-004 — Captura de exceções com Sentry

- Status: Accepted
- Data: 2019-09-10

## Contexto

O commit `abd9fdd` configurou o log diário. Em 10/09, `2bc64ae` integrou o Sentry ao tratamento de exceções da aplicação. A data registra essa implementação. **Needs Input:** qual problema levou a equipe a adotar o serviço? Não há registro da deliberação original.

## Opções consideradas

Sentry é a opção implementada. **Needs Input:** não há registro de fornecedores comparados.

## Decisão

Integrar o tratamento de exceções Laravel ao Sentry.

## Consequências positivas

No incidente de 2022, alertou em dois minutos e agrupou falhas da coluna ausente.

## Consequências negativas

**Needs Input:** os rastros não quantificam custos ou efeitos adversos da integração.

## Evidências

`2bc64ae` em `app/Exceptions/Handler.php` e `composer.json`; atualização `4e03756`; `docs/postmortems/2022-04-12-deploy-travado.md`, “O que funcionou”. O incidente demonstra o uso, não o motivo original.
