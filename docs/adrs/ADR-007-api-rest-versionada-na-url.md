# ADR-007 — API REST versionada na URL

- Status: Accepted
- Data: 2021-02-17
- relates to: [ADR-001](ADR-001-monolito-laravel-com-blade.md)

## Contexto

Pacientes poderiam manter versões antigas do app por meses. A equipe precisava evoluir contratos sem forçar uma atualização.

## Opções consideradas

Versão no header ou na URL. GraphQL era uma intenção em 2019, não uma alternativa comprovadamente debatida nessa reunião.

## Decisão

Expor REST no próprio monólito sob `/api/v1`. Mudança incompatível justificaria outra versão, mantendo a anterior durante a transição.

## Consequências positivas

Versão visível nos logs, roteamento direto e configuração por URL base. O app 3.0 ainda usava v1 em agosto de 2023.

## Consequências negativas

O compromisso de compatibilidade exige sustentar a versão anterior caso surja uma quebra. Não há v2 nas rotas atuais.

## Evidências

`contexto/slack/arquitetura.md`, 2021-02-17 10:00–16 e 10:30, 2023-08-01; `e75f608`, `c1f87bc`, `5d1b376` em `routes/api.php`; `docs/ARQUITETURA.md`, Próximos passos.
