# Scalable Data Pipelines — Decision Guide

Um guia prático para tomar decisões de arquitetura em Engenharia de Dados com base em requisitos mensuráveis, comportamento da carga, custo operacional e documentação técnica oficial.

O objetivo não é recomendar uma ferramenta universal. É ajudar a responder: quando Python/Pandas é suficiente e quando Spark faz sentido? Como estimar memória e partições? Quando usar batch, micro-batch ou streaming? Quando escolher Parquet, Delta Lake ou um warehouse? Quando Airflow, workflows gerenciados ou Kafka são necessários?

## Princípio central

**Escolha a arquitetura mais simples que atende aos requisitos atuais e ao crescimento previsível.** Evolua quando medições mostrarem que ela deixou de atender — não apenas porque uma tecnologia é popular.

Não existe um limite universal de GB que determine quando Spark, Kafka ou streaming devem ser adotados. Volume é apenas uma variável: frequência, formato, transformações, SLA, concorrência, memória, custo e capacidade operacional também importam.

## Como usar

1. Defina requisitos funcionais e não funcionais.
2. Meça bytes, linhas, largura média, frequência, crescimento e concorrência.
3. Estabeleça metas de latência, disponibilidade, recuperação e custo.
4. Compare alternativas com os critérios apresentados.
5. Faça uma prova de conceito representativa.
6. Registre métricas, premissas, limites e gatilhos para reavaliar.

## Conteúdo

| Área | Pergunta principal |
|---|---|
| [Fundamentos e requisitos](01-fundamentos/requisitos-e-metricas.md) | O que medir antes de escolher tecnologia? |
| [Python, Pandas e Spark](02-computacao/python-pandas-spark.md) | Quando processamento distribuído se justifica? |
| [Dimensionamento de partições](02-computacao/dimensionamento-de-particoes.md) | Como estimar e validar partições? |
| [Batch e streaming](03-processamento/batch-vs-streaming.md) | Qual latência realmente é necessária? |
| [Particionamento](03-processamento/particionamento-de-dados.md) | Como evitar small files e skew? |
| [Parquet, Delta e Warehouse](04-armazenamento/parquet-delta-warehouse.md) | Qual formato e camada escolher? |
| [Orquestração e mensageria](05-orquestracao/orquestracao-vs-mensageria.md) | Quando usar Airflow, workflows e Kafka? |
| [Arquiteturas por estágio](06-arquiteturas/arquiteturas-por-estagio.md) | Como evoluir sem antecipar complexidade? |
| [Referências oficiais](references/documentacao-oficial.md) | Onde validar detalhes e limites? |

## Critérios

- Diferenciar regra prática, estimativa inicial e limite oficial.
- Explicitar unidades e premissas dos cálculos.
- Não tratar números de referência como garantias.
- Considerar custo de computação, armazenamento, tráfego, operação e pessoas.
- Priorizar documentação oficial e indicar dependência de versão/serviço.
- Revisar decisões quando volume, SLA, acesso ou governança mudarem.

## Escopo

Este repositório é um guia de decisão e dimensionamento. Não é uma implementação de pipeline nem um benchmark universal. Exemplos são ilustrativos e devem ser recalibrados com dados representativos do ambiente.
