# ADR-013 — Schema único com escopo por tenant

- Status: Accepted
- Data: 2022-05-20
- supersedes: [ADR-002](ADR-002-um-schema-postgresql-por-clinica.md)
- depends on: [ADR-012](ADR-012-criptografia-de-campos-com-busca-por-cpf.md)
- relates to: [ADR-008](ADR-008-tokens-revogaveis-com-sanctum.md)

## Contexto

O deploy de 12/04 durou 5h30 para 380 schemas. Código novo acessava tabelas ainda antigas, causando erros 500 e atrasando lembretes.

## Opções consideradas

Paralelizar ainda deixava versões mistas; bancos separados multiplicavam conexões; RLS exigia controlar estado de sessão no pool sem domínio da equipe. A quarta alternativa era escopo global na aplicação.

## Decisão

Unificar tabelas em `public` com `tenant_id`, preenchimento e filtro pelo Eloquent, após a proteção de campos. A identificação HTTP usa o usuário autenticado.

## Consequências positivas

Uma migration por tabela, sem clínicas em versões diferentes da mesma tabela. A equipe informou contagens coincidentes em 27/06.

## Consequências negativas

SQL direto ou consulta sem escopo pode atravessar clínicas. A ata pede testes e revisão. Ela previa tenant no payload do job; o HEAD recebe apenas o ID do agendamento.

## Evidências

`docs/postmortems/2022-04-12-deploy-travado.md` (`a3612e0`); `contexto/atas/2022-05-20-reuniao-tenancy.md`, opção d; `396964c` em `app/Tenancy/BelongsToTenant.php`, `e75b0d0`, `08fab1a`, `f60eb60`, `f61f605` e `827b1b7`; `contexto/slack/arquitetura.md`, 2022-06-27; `app/Jobs/EnviarLembreteAgendamento.php`.

### Divergência sobre o motivo

Em `contexto/slack/geral.md` (2023-10-17 15:00), Helena atribui a escolha à economia no RDS. Thiago confirma a queda da conta, não a intenção. Adoto a ata de 20/05: é contemporânea, compara as quatro alternativas, responde à ação do postmortem e explicitamente trata a economia como efeito colateral. O motivo foi eliminar o deploy em estado misto e o custo de tempo por clínica.
