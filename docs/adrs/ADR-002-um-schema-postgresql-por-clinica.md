# ADR-002 — Um schema PostgreSQL por clínica

- Status: Superseded
- Data: 2019-04-02
- superseded by: [ADR-013](ADR-013-schema-unico-com-escopo-por-tenant.md)

## Contexto

O advogado recomendou separar dados de saúde de forma que uma consulta sem filtro não expusesse pacientes de outra clínica.

## Opções consideradas

Tabelas comuns com `clinica_id` ou tabelas em schemas separados. A primeira dependia de lembrar o filtro em cada consulta.

## Decisão

Selecionar o schema da clínica pelo usuário e ajustar o `search_path`. Cadastros comuns permaneciam em `public`.

## Consequências positivas

Uma consulta não qualificada usava as tabelas da clínica selecionada.

## Consequências negativas

Provisionamento e migrations próprios por clínica. Em 2022, uma atualização levou cerca de 5h30 para 380 schemas.

## Evidências

`contexto/atas/2019-04-02-kickoff-tecnico.md`, §3; `7a4da6a` em `app/Http/Middleware/DefinirSchemaTenant.php` (histórico); `797ec44` e `47031f4` introduzem comandos. Impacto: `docs/postmortems/2022-04-12-deploy-travado.md`. Remoção: `827b1b7`.
