# ADR-012 — Criptografia de campos com busca por CPF

- Status: Accepted
- Data: 2022-05-04

## Contexto

A DPO condicionou a unificação à proteção dos dados sensíveis, preservando a busca da recepção. A data é a da aceitação de Rafael, após o parecer de 03/05.

## Opções consideradas

Manter somente a criptografia de disco não impediria leitura direta de tabelas. A alternativa foi criptografar campos antes da persistência.

## Decisão

Usar casts `encrypted` para CPF do paciente e notas do agendamento. Para a comparação exata, a ata de 20/05 especifica `cpf_hash` calculado por HMAC-SHA256 com chave própria. Converter os dados existentes antes da unificação.

## Consequências positivas

A leitura direta das colunas não expõe os valores em claro, e a recepção mantém a busca por CPF.

## Consequências negativas

A busca não pode comparar diretamente o CPF cifrado. É necessário manter o índice derivado e converter todos os schemas. Em 20/05 a confirmação dessa conversão ainda estava pendente.

## Evidências

`contexto/emails/2022-05-03-dpo-criptografia.md`, itens 1–4 e resposta de 04/05 09:15; `contexto/atas/2022-05-20-reuniao-tenancy.md`, Condição; `1be1d22` em `app/Models/Paciente.php` e `app/Models/Agendamento.php`, `98ff77d` em `app/Criptografia/HashCpf.php`, `1896d92` para conversão.
