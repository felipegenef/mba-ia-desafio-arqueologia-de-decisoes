# ADR-015 — WhatsApp Cloud API com fallback para SMS

- Status: Accepted
- Data: 2023-09-12
- amends: [ADR-006](ADR-006-canais-de-lembrete-intercambiaveis-com-sms.md)

## Contexto

No piloto de 40 clínicas, as faltas passaram de 18% para 11%. Rafael citou custo por SMS e leitura menor. A data registra a adoção geral, não o início do piloto.

## Opções consideradas

Manter SMS como principal, contratar um intermediário BSP ou usar a Cloud API diretamente. Dois BSPs adicionariam tarifa e mais um custodiante dos dados.

## Decisão

Tentar WhatsApp da Meta com aceite; sem aceite ou em falha, tentar SMS Twilio. A cadeia emenda a seleção de 2020. O job continua usando a abstração de canal, mas `16d93d2` ampliou o contrato em `app/Lembretes/CanalLembrete.php` com `aceita(Paciente $paciente): bool` para verificar se cada canal pode atender aquele paciente.

## Consequências positivas

A equipe reaproveitou a interface e manteve uma saída para pacientes sem aceite. Os números se restringem ao piloto.

## Consequências negativas

A integração direta exige template aprovado segundo o relato e a cadeia ainda depende do SMS nos casos de fallback. Ambos podem falhar.

## Evidências

`contexto/slack/geral.md`, 2023-09-12 10:00–32; `174d1ba` em `app/Lembretes/Canais/WhatsAppCloud.php`, `e1dc55f` para aceite, `16d93d2` em `app/Lembretes/CanalComFallback.php` e `config/lembretes.php`; testes `0e38e8f`.
