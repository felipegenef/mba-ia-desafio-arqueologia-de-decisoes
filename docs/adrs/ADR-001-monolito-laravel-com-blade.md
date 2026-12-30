# ADR-001 — Monólito Laravel com Blade

- Status: Accepted
- Data: 2019-04-02

## Contexto

Duas pessoas tinham três meses até a primeira mensalidade. A recepção precisava sobretudo de formulários e listagens.

## Opções consideradas

PHP/Laravel com renderização no servidor ou Node com SPA React. A equipe já dominava a primeira opção e não tinha experiência prática na segunda.

## Decisão

Manter telas Blade e regras no mesmo projeto Laravel. O esqueleto já existia em 1º de abril; a data aqui é a da decisão formal na ata.

## Consequências positivas

Dispensa manter dois projetos e aprender outra stack durante o MVP.

## Consequências negativas

A ata condiciona a solução à simplicidade das telas e admite reavaliá-la para um front mais rico. **Needs Input:** não registra um custo negativo medido.

## Evidências

`contexto/atas/2019-04-02-kickoff-tecnico.md`, §2. `c5c258b` em `composer.json` e `92b00f0` na retirada do front do esqueleto; `5a498bb` introduz o layout. `docs/ARQUITETURA.md` confirma a renderização.
