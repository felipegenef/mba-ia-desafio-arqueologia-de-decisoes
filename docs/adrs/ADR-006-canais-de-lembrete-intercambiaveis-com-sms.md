# ADR-006 — Canais de lembrete intercambiáveis com SMS

- Status: Accepted
- Data: 2020-03-10
- depends on: [ADR-005](ADR-005-fila-redis-para-lembretes.md)
- amended by: [ADR-015](ADR-015-whatsapp-cloud-api-com-fallback-para-sms.md)

## Contexto

Seis clínicas relataram baixa leitura de e-mail. WhatsApp já era pedido, mas a integração oficial foi considerada burocrática naquele momento.

## Opções consideradas

Ajustar texto e horário do e-mail, integrar Twilio diretamente ao job ou separar os canais atrás de um contrato.

## Decisão

Usar `CanalLembrete` para que o job desconheça o provedor. SMS via Twilio, com API simples e número brasileiro, entrou ao lado do e-mail. Inicialmente havia uma escolha global de canal.

## Consequências positivas

Em 2023 o novo canal entrou com pouca alteração no job, segundo Marcos.

## Consequências negativas

SMS é cobrado por mensagem e a escolha global inicial não diferenciava clínicas. O canal de e-mail foi removido em dezembro de 2023.

## Evidências

`contexto/slack/arquitetura.md`, 2020-03-10 10:02–30 e 11/03; `850b301` em `app/Lembretes/CanalLembrete.php`, `8aad430` em `app/Lembretes/Canais/SmsTwilio.php`; `contexto/slack/geral.md`, 2023-09-12 10:05–18; `5b4aca3`.
