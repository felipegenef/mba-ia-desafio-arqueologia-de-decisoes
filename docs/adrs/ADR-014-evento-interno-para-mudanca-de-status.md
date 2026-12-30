# ADR-014 — Evento interno para mudança de status

- Status: Accepted
- Data: 2022-10-04

## Contexto

A mudança aparece no modelo e nos dois pontos de entrada HTTP. A data é a introdução do evento. **Needs Input:** qual problema levou a equipe a escolher eventos?

## Opções consideradas

O histórico mostra o evento Laravel. **Needs Input:** não há registro de alternativas debatidas.

## Decisão

Publicar `AgendamentoStatusAlterado` no modelo e ligar os consumidores pelo provedor de eventos do monólito.

## Consequências positivas

O mesmo sinal passou a alimentar o log e, em 2023, o tratamento da lista de espera em cancelamentos.

## Consequências negativas

Os dois listeners executam no fluxo da alteração, incluindo atualizações de espera. **Needs Input:** os rastros não informam se foi medido o impacto na latência.

## Evidências

`8aad4ed` em `app/Events/AgendamentoStatusAlterado.php` e `app/Models/Agendamento.php`; `9c5c3ab` em `app/Listeners/RegistrarMudancaDeStatus.php`; `3f24942` em `app/Listeners/AvisarListaEspera.php`; registro em `app/Providers/EventServiceProvider.php`.
