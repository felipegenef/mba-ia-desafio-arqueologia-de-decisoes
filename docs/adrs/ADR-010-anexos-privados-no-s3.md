# ADR-010 — Anexos privados no S3

- Status: Accepted
- Data: 2021-08-10
- relates to: [ADR-009](ADR-009-migracao-da-vps-para-aws.md)

## Contexto

Com duas instâncias, um arquivo recebido por uma delas dava 404 na outra.

## Opções consideradas

O disco local falhou no teste real; a equipe recuou para uma instância até compartilhar objetos. **Needs Input:** outros serviços de armazenamento avaliados.

## Decisão

Guardar anexos em bucket privado S3 e fornecer URL temporária de download, com validade de dez minutos no código atual.

## Consequências positivas

Marcos confirmou o download alternando instâncias após a mudança.

## Consequências negativas

Foi preciso copiar cerca de 41 mil arquivos, ajustar caminhos e conferir contagens antes de apagar as cópias locais.

## Evidências

`contexto/slack/arquitetura.md`, 2021-08-10 10:40–11:13 e 12–19/08; `72295a3` em `config/filesystems.php`, `1eec607` em `app/Anexos/ArmazenamentoAnexos.php`, `220dd2e` para migração.
