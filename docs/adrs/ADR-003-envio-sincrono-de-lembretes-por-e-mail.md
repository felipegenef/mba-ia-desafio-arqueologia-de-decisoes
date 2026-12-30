# ADR-003 — Envio síncrono de lembretes por e-mail

- Status: Superseded
- Data: 2019-06-03
- superseded by: [ADR-005](ADR-005-fila-redis-para-lembretes.md)

## Contexto

O kickoff previa e-mail por cron. Em junho Rafael confirmou explicitamente o envio síncrono pelo pequeno volume de três clínicas.

## Opções consideradas

Envio pelo próprio comando. **Needs Input:** não há comparação com outras formas de execução em 2019.

## Decisão

Executar a cada dez minutos, selecionar consultas nas próximas 24 horas e enviar por SMTP antes de marcar o envio.

## Consequências positivas

Segundo Juliana, a execução inicial levava cerca de 20 segundos.

## Consequências negativas

Com SMTP lento, uma execução de 14 minutos invadiu a seguinte e pacientes receberam duplicatas.

## Evidências

`contexto/atas/2019-04-02-kickoff-tecnico.md`, §2; `contexto/slack/arquitetura.md`, 2019-06-03 15:40–42 e 2020-02-11 09:14–22; `2187466` em `app/Console/Commands/EnviarLembretes.php` (histórico); `docs/ARQUITETURA.md`, Lembretes.
