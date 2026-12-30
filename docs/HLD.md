# Horalis — arquitetura atual

Referência: `683762f`, último commit do projeto-base. Este desenho resulta da leitura estática do código. O Compose descreve desenvolvimento; os relatos de produção não são inventário em tempo real.

## 1. Objetivo técnico

Permitir que a equipe da clínica e o paciente consultem a mesma agenda, respeitando a clínica, o profissional e os horários ocupados. Guardar anexos privados e enviar lembretes fora do atendimento HTTP.

## 2. Arquitetura geral

O [monólito Laravel com Blade](adrs/ADR-001-monolito-laravel-com-blade.md) oferece painel e API no mesmo projeto. Uma imagem PHP 8.2 executa Laravel 10 em três processos separados: aplicação HTTP, agendador e consumidor de fila. A separação é operacional: eles compartilham modelos e banco.

| Serviço em `docker-compose.yml` | Responsabilidade e conexões |
|---|---|
| `nginx` | Entrada HTTP na porta 8080 do host; serve estáticos e encaminha PHP por FastCGI a `app:9000`. |
| `app` | PHP-FPM, autenticação, painel Blade, API JSON e anexos. |
| `scheduler` | `schedule:work` executa a seleção periódica de lembretes. |
| `worker` | `queue:work redis` consome `notificacoes` e `default`, com três tentativas e timeout de 60 s. |
| `postgres` | PostgreSQL 16: dados relacionais compartilhados, tokens e registros de falhas de jobs. |
| `redis` | Redis 7: fila, sessões e cache por padrão, inclusive travas. |
| `s3` | Adobe S3Mock local, porta 9090; representa a API de objetos S3. |

O relato de [migração para AWS](adrs/ADR-009-migracao-da-vps-para-aws.md) e o [postmortem](postmortems/2022-04-12-deploy-travado.md) documentam balanceador, RDS e ElastiCache. O número de réplicas em produção hoje não é demonstrável pelo Compose. A conversa de 2021 menciona MinIO; a imagem declarada hoje é `adobe/s3mock`.

Diagramas: [C1 — contexto](c4/horalis-c1.puml) · [C2 — containers](c4/horalis-c2.puml) · [C3 — componentes de app](c4/horalis-c3.puml).

## 3. Componentes

- **Entrada:** `RouteServiceProvider` separa rotas web e API. Controllers do painel produzem views; `Api/V1` usa respostas JSON e `AgendamentoResource`. `IdentificarTenant` resolve a clínica e define `TenantContext` para os modelos.
- **Agenda:** `app/Agenda/Disponibilidade.php` combina faixas semanais, duração, feriados, bloqueios e ocupações não canceladas. Painel e API compartilham a verificação de conflito.
- **Mudança de status:** o [evento interno](adrs/ADR-014-evento-interno-para-mudanca-de-status.md) aciona `RegistrarMudancaDeStatus` e `AvisarListaEspera`. No cancelamento, este último filtra clínica, data e profissional, grava `avisado_em` e registra log. Não há chamada a mensageria externa nesse listener.
- **Anexos:** `ArmazenamentoAnexos` grava o objeto sob um caminho com clínica e agendamento. O controller consulta os metadados e redireciona o navegador para uma [URL S3 temporária](adrs/ADR-010-anexos-privados-no-s3.md) de dez minutos.
- **Lembretes:** o scheduler e o worker rodam fora do container `app`. A [fila Redis](adrs/ADR-005-fila-redis-para-lembretes.md) separa o comando de seleção do job. A fábrica monta [canais intercambiáveis](adrs/ADR-006-canais-de-lembrete-intercambiaveis-com-sms.md) em ordem de preferência.

## 4. Fluxo de requisição

**Reserva no app** — `app/Http/Controllers/Api/V1/AgendamentoController.php`:

1. Nginx encaminha a chamada ao PHP-FPM. Sanctum autentica o paciente; o middleware seleciona a clínica.
2. O controller valida os campos e calcula o fim a partir da duração do serviço. Se houver `reagendar_de`, procura uma consulta ativa do próprio paciente.
3. Em transação, bloqueia a linha do profissional, verifica conflito (409) e valida o horário na grade (422).
4. Cria o agendamento, cancela o anterior quando aplicável e devolve 201. O cancelamento dispara o evento local.

**Lembrete** — `app/Console/Kernel.php`, `app/Console/Commands/EnfileirarLembretes.php` e `app/Jobs/EnviarLembreteAgendamento.php`:

1. A cada dez minutos, sem sobreposição programada, o comando percorre as clínicas e usa o horário de cada uma. Busca consultas agendadas ou confirmadas nas próximas 24 horas sem registro de envio.
2. Uma chave de cache por consulta limita o despacho por uma hora. O job recebe apenas `agendamentoId`, relê a consulta e interrompe se ausente, inativa ou já enviada.
3. A cadeia tenta [WhatsApp com aceite e SMS como alternativa](adrs/ADR-015-whatsapp-cloud-api-com-fallback-para-sms.md). Ambos requerem telefone. Os drivers reais usam Meta Cloud API e Twilio por HTTPS; os padrões de `config/lembretes.php` usam `LogCanal`, sem entrega externa.
4. Se nenhum canal funcionar, o job falha. Em sucesso, grava `lembrete_enviado_em`. O job declara timeout de 30 s, três tentativas e backoff de 30, 120 e 300 s.

## 5. Modelo de dados

O [schema compartilhado](adrs/ADR-013-schema-unico-com-escopo-por-tenant.md) usa `tenant_id` para vincular dados à clínica. `Tenant` contém a identificação da clínica; `User` representa equipe e `Paciente` é a identidade do app. Tokens pessoais do Sanctum ficam no banco.

Um profissional tem faixas de disponibilidade. Bloqueios podem atingir um profissional ou a clínica. Cada agendamento liga paciente, profissional e serviço, com início, fim, status, convênio, notas e registro de lembrete. Um agendamento pode ter vários anexos: o banco guarda caminho e metadados, não o conteúdo do objeto. A lista de espera relaciona paciente, data desejada e profissional opcional.

## 6. Interfaces públicas

Contratos verificados em [rotas web](../routes/web.php) e [rotas da API](../routes/api.php). “Pública” indica uma fronteira do sistema, não acesso anônimo.

| Interface | Operações |
|---|---|
| Saúde | `GET /health` retorna JSON com status `ok`. A rota não executa testes explícitos das dependências, mas passa pelo grupo `web`, que inicia a sessão com Redis por padrão. |
| Painel | Login, logout, agenda, novo agendamento, mudança de status, upload e download, cadastro e busca de pacientes, profissionais e lista de espera. |
| [REST v1](adrs/ADR-007-api-rest-versionada-na-url.md) | `POST /api/v1/auth/token` identifica a clínica pelo slug e autentica o paciente. |
| API autenticada | Sob `/api/v1`: `GET /horarios`, `GET /agendamentos` (20 por página), `POST /agendamentos` inclusive para reagendar, `DELETE /agendamentos/{id}` para cancelar. |

O app do paciente é um consumidor externo. As demais fronteiras são armazenamento S3, provedores de comunicação e Sentry.

## 7. Escalabilidade

[Sessões no Redis](adrs/ADR-011-sessoes-compartilhadas-no-redis.md) e objetos compartilhados permitem alternar instâncias HTTP. A fila permite variar a capacidade de consumo separadamente. O scheduler ainda percorre clínicas; o tempo de varredura e o atraso dos jobs importam mais que a duração da requisição web para a entrega dos lembretes. Uma alteração de tabela agora é comum às clínicas, sem eliminar a possibilidade de contenção no banco.

## 8. Segurança

O painel usa sessão e proteção CSRF nas rotas web. A API usa [tokens Sanctum](adrs/ADR-008-tokens-revogaveis-com-sanctum.md). Nas rotas protegidas, a clínica vem do usuário autenticado; o cancelamento busca a consulta na relação do paciente. `BelongsToTenant` e `TenantScope` aplicam o contexto aos modelos.

CPF em `Paciente` e notas clínicas em `Agendamento` usam [criptografia de campo](adrs/ADR-012-criptografia-de-campos-com-busca-por-cpf.md). O hash do CPF permite busca exata. O acesso temporário ao objeto é concedido após a consulta autenticada do anexo.

## 9. Observabilidade

`config/logging.php` define por padrão `stack` com `single`. Há registros de mudança de status, lista de espera e falha por canal. `app/Exceptions/Handler.php` integra [Sentry](adrs/ADR-004-captura-de-excecoes-com-sentry.md) para exceções não tratadas quando configurado. Há suporte a jobs falhos e verificação HTTP básica. O repositório não comprova alertas ativos, métricas de entrega ou rastreamento distribuído em produção.

## 10. Riscos

| Risco | Evidência e limite |
|---|---|
| Acesso entre clínicas | `app/Tenancy/TenantScope.php` só filtra quando há contexto ativo. A ata previa `tenant_id` no job, mas o código carrega só o ID da consulta. Isso exige atenção em processamento fora do HTTP; não prova vazamento. |
| Reserva concorrente | A API bloqueia o profissional dentro da transação. Em `app/Http/Controllers/AgendamentoController.php`, o painel verifica conflito e cria sem o mesmo bloqueio explícito. Não se pode generalizar a garantia da API. |
| Envio repetido | O provedor pode aceitar a mensagem antes da gravação de `lembrete_enviado_em`. A trava de despacho não torna as duas operações atômicas. |
| Falso sinal de entrega | O driver de log pode retornar sucesso sem comunicação externa. `avisado_em` da lista de espera também não é recibo de entrega. |
| Dados pessoais nos logs | `app/Lembretes/Canais/LogCanal.php` grava telefone e mensagem integral. `app/Jobs/EnviarLembreteAgendamento.php` inclui clínica, profissional, horário e, quando disponível, link de teleconsulta. Quem tem acesso aos logs desse driver pode ler esses dados. Não há evidência de vazamento. |
| Falha compartilhada | Redis concentra sessão, cache e fila. Um `ok` em `/health` não demonstra que Redis, PostgreSQL, objetos ou provedores estão disponíveis. |
