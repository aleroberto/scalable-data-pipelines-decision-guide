# Batch, micro-batch ou streaming?

A decisão começa pelo requisito de freshness — não pela disponibilidade de Kafka ou de um mecanismo de streaming.

## Batch

Escolha quando a informação pode ser disponibilizada em intervalos definidos, a origem entrega arquivos/snapshots, a janela atende ao SLA e reprocessar períodos é importante. Exemplo: consolidar dados diariamente antes do expediente.

## Micro-batch

Processa pequenos intervalos continuamente. Pode atender quando latência de segundos ou minutos é suficiente e a operação tolera lotes curtos. Considere trigger, duração, backlog, checkpoint e recuperação.

## Streaming / event-driven

Avalie quando a latência requerida é baixa e sustentada, eventos disparam ações rapidamente, há fluxo contínuo e o negócio exige janelas ou estado. A complexidade inclui ordenação, duplicidade, late events, retenção, replay, evolução de schema e semântica de entrega.

| Critério | Batch | Micro-batch | Streaming |
|---|---|---|---|
| Latência típica | Minutos a horas | Segundos a minutos | Potencialmente muito baixa |
| Complexidade | Menor | Média | Maior |
| Reprocessamento | Natural por intervalo | Depende de checkpoint/replay | Exige estratégia explícita |
| Casos comuns | Fechamento e integração | Atualização frequente | Eventos e decisões rápidas |

Latências são descrições qualitativas, não garantias.

## Checklist antes de escolher streaming

- Qual decisão de negócio melhora com menor latência?
- Qual o limite de freshness ponta a ponta?
- Qual volume médio e pico de eventos por segundo?
- Como tratar eventos atrasados, duplicados e fora de ordem?
- Como reprocessar um intervalo?
- Qual retenção e política de replay?
- Como monitorar lag, backlog e falhas?
- Qual custo adicional da plataforma?

Se o SLA aceita uma carga a cada 15 minutos, batch bem projetado pode ser mais simples e confiável.

## Documentação

- [Spark Structured Streaming](https://spark.apache.org/docs/latest/streaming/index.html)
- [Apache Kafka](https://kafka.apache.org/documentation/)
