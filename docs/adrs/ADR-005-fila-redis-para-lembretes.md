# ADR-005 — Fila Redis para lembretes

- Status: Accepted
- Data: 2020-02-12
- supersedes: [ADR-003](ADR-003-envio-sincrono-de-lembretes-por-e-mail.md)

## Contexto

O envio durava mais do que o intervalo de agendamento. Bloquear sobreposições sozinho pularia execuções e atrasaria entregas.

## Opções consideradas

Driver de banco implicava polling, locks e escolha de schema; SQS exigia abrir conta AWS. Redis cabia na VPS.

## Decisão

Separar seleção e envio: o comando enfileira um job por lembrete em `notificacoes`; um worker dedicado consome Redis. Complementar com trava por agendamento.

## Consequências positivas

A equipe mediu três segundos para enfileirar em 17/02. O postmortem confirma que jobs puderam ser reprocessados.

## Consequências negativas

É preciso operar Redis e worker. Em 2024, divergências de timeout provocaram novas tentativas mesmo após alguns envios.

## Evidências

`contexto/slack/arquitetura.md`, 2020-02-11/12, 17/02 e 2024-03-12; `e4cf1d5` em `docker-compose.yml`, `2fb26b9` em `app/Jobs/EnviarLembreteAgendamento.php`, `d79772d` e `8142e75`; `docs/postmortems/2022-04-12-deploy-travado.md`.
