# Parquet, Delta Lake ou Data Warehouse?

Essas tecnologias resolvem problemas relacionados, mas não são substitutas diretas em todos os cenários.

## Parquet

Formato colunar aberto, eficiente para leitura analítica, compressão e projeção de colunas. Adequado para arquivos analíticos em object storage e interoperabilidade. Parquet isoladamente não fornece transações de tabela, histórico de versões ou controle de concorrência.

## Delta Lake

Camada de tabela sobre arquivos Parquet com transaction log, oferecendo recursos como transações ACID, schema enforcement/evolution conforme configuração, time travel e MERGE. Útil quando pipelines precisam de atualizações, deletes, concorrência controlada e confiabilidade transacional no lake. Verifique compatibilidade de runtime, catálogo e versão.

## Data Warehouse

Warehouse gerenciado pode ser apropriado para serving analítico, SQL, concorrência de usuários, governança e operação integrada. Avalie custo de compute, armazenamento, elasticidade, workload management e integração com BI.

| Critério | Parquet | Delta Lake | Data Warehouse |
|---|---|---|---|
| Papel | Formato de arquivo | Camada/formato de tabela | Plataforma analítica |
| Leitura colunar | Sim | Sim, via Parquet | Depende do serviço |
| Transações | Não por si só | Via transaction log | Em geral, pelo serviço |
| MERGE/UPDATE | Não é recurso do arquivo | Suportado pela tabela/engine | Depende do produto |
| Operação | Arquivos e catálogo | Arquivos + log + engine | Serviço gerenciado |

## Como decidir

- Arquivos analíticos abertos e simples? Avalie Parquet.
- Transações, merge, histórico e evolução controlada no lake? Avalie Delta.
- Serving SQL gerenciado para muitos consumidores? Avalie warehouse.
- Precisa dos dois? Lakehouse pode combinar armazenamento aberto, tabelas transacionais e serving.

Liste requisitos de leitura, escrita, concorrência, governança, custo e portabilidade antes de escolher.

## Referências

- [Apache Parquet](https://parquet.apache.org/docs/)
- [Delta Lake](https://docs.delta.io/)
- [Databricks Documentation](https://docs.databricks.com/)
