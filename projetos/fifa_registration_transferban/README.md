# FIFA Registration Transfer Ban

Pipeline no Databricks que acompanha os clubes punidos pela FIFA com proibição de registrar jogadores.

## Fonte
Endpoint JSON `registrationBans` da FIFA.

## Estrutura
- `src/bronze/request_json`: ingestão para `dev.futebol.bronze_fifa_registration_bans`

## Próximos passos
- Coluna `regularizado` (true quando o registro deixa de existir na fonte)
- Camadas silver e gold
- Job de orquestração