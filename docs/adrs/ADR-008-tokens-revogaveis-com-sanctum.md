# ADR-008 — Tokens revogáveis com Sanctum

- Status: Accepted
- Data: 2021-02-17
- depends on: [ADR-007](ADR-007-api-rest-versionada-na-url.md)

## Contexto

Em caso de perda do aparelho ou bloqueio do paciente, a equipe precisava invalidar o acesso.

## Opções consideradas

JWT com lista de bloqueio ou expiração curta e renovação versus tokens opacos do Sanctum. Rafael avaliou que o primeiro caminho recriaria sessões.

## Decisão

Adotar Sanctum na API com um token por dispositivo e persistência em banco. O painel mantém autenticação por sessão.

**Limite da implementação atual:** `app/Http/Controllers/Api/V1/AuthController.php` usa o dispositivo informado ou `app` como nome ao chamar `createToken()`. Essa emissão não invalida tokens anteriores de mesmo nome nem garante exclusividade por dispositivo.

## Consequências positivas

Revogação por exclusão do registro e uso de um pacote oficial do Laravel.

## Consequências negativas

A tabela de tokens precisava de uma clínica identificada antes da autenticação no desenho original. A solução por schema de 18/02 é histórica; hoje a clínica das chamadas protegidas vem do usuário autenticado.

## Evidências

`contexto/slack/arquitetura.md`, 2021-02-17 10:20–30 e 18/02; `4381c6b` em `composer.json`, `e75f608` em `app/Http/Controllers/Api/V1/AuthController.php`; `9356b12` e `app/Http/Middleware/IdentificarTenant.php`.
