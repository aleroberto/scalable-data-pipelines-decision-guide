# Orquestração de workflows ou mensageria?

Airflow, serviços gerenciados de workflow e Kafka atuam em camadas diferentes. Compará-los como substitutos diretos leva a arquiteturas confusas.

## Orquestrador

Coordena tarefas, dependências, agendamentos, retries e estado. Use quando precisa agendar pipelines, declarar dependências, controlar backfills e parâmetros, acompanhar histórico e coordenar sistemas. Airflow é uma opção quando DAGs e ecossistema Python atendem. Serviços gerenciados reduzem operação, mas trazem limites e dependência do provedor.

## Mensageria e event streaming

Kafka é uma plataforma distribuída de eventos. Atua como log durável para publicar, armazenar e consumir eventos por tópicos e partições. Avalie quando precisa desacoplar produtores/consumidores, reter e reproduzir eventos, suportar consumidores independentes e escalar throughput.

Kafka não substitui, por si só, um orquestrador de dependências batch.

## Arquitetura combinada

É comum usar orquestrador para iniciar e monitorar workflows e Kafka para transportar eventos. Combine apenas quando os requisitos exigirem ambas as capacidades.

| Necessidade | Categoria |
|---|---|
| Agendar DAG diário | Orquestrador |
| Dependências e backfill | Orquestrador |
| Distribuir eventos a consumidores | Mensageria |
| Reter e reproduzir eventos | Event streaming |
| Transformar dados armazenados | Engine de processamento |
| Contrato e qualidade | Validação/governança |

## Referências

- [Apache Airflow](https://airflow.apache.org/docs/)
- [Apache Kafka](https://kafka.apache.org/documentation/)
- [Azure Data Factory](https://learn.microsoft.com/azure/data-factory/)
