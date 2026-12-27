# Python, Pandas ou Spark?

A escolha deve considerar formato da carga, memória disponível, complexidade, janela de execução e custo operacional. Não há corte universal de volume que determine a adoção de Spark.

## Quando começar com Python/Pandas

- A carga cabe confortavelmente na memória, incluindo overhead.
- O processamento em um nó atende à janela.
- A concorrência é baixa ou controlável.
- As transformações são relativamente simples.
- A operação não exige distribuição entre nós.

Antes de concluir que Pandas não atende, avalie leitura em chunks, projeção de colunas, filtros antecipados, tipos adequados e algoritmos que evitem cópias desnecessárias.

## Quando avaliar Spark

- Dados ou intermediários não cabem em memória de um nó com margem operacional.
- A janela não é atendida após otimizações locais razoáveis.
- Joins, agregações ou ordenações se beneficiam de paralelismo distribuído.
- Muitas cargas concorrentes precisam de isolamento e escala horizontal.
- O ecossistema já usa Spark e o custo incremental é justificável.

Spark não elimina gargalos automaticamente. Shuffle, skew, arquivos pequenos, UDFs, serialização e leitura ineficiente podem tornar um job distribuído lento ou caro.

## Processo de decisão

1. Construa uma versão simples e correta.
2. Use amostra representativa, incluindo distribuição e casos extremos.
3. Meça tempo, pico de memória, CPU, I/O e custo.
4. Otimize leitura, projeção, filtros, joins e escrita.
5. Compare Spark com o mesmo resultado lógico e condições comparáveis.
6. Inclua infraestrutura, inicialização, observabilidade e operação no custo.

| Critério | Python/Pandas | Spark |
|---|---|---|
| Execução | Normalmente em um processo/nó | Distribuída em executors |
| Memória | Limitada ao ambiente local | Distribuída, com overhead e shuffle |
| Inicialização | Geralmente simples | Pode envolver cluster/runtime |
| Operação | Menor complexidade inicial | Mais componentes e tuning |
| Cenário | Carga local gerenciável | Carga que se beneficia de distribuição |

Uma carga de 8 GB pode ser difícil em uma máquina com pouca memória e trivial em outra com memória suficiente. Uma carga de 200 GB pode ser processada localmente em etapas, mas não caberá integralmente em memória. O número isolado não decide.

**Pergunta correta:** qual é o footprint real durante a transformação e qual é a janela/custo aceitável?

Migre quando medições repetidas mostrarem memória próxima do limite, tempo acima da janela após otimizações ou necessidade comprovada de paralelismo. Se origem, rede ou escrita forem o gargalo, distribuir o processamento pode não resolver.

## Documentação

- [Spark SQL Performance Tuning](https://spark.apache.org/docs/latest/sql-performance-tuning.html)
- [Spark Configuration](https://spark.apache.org/docs/latest/configuration.html)
- [Pandas — Scaling to large datasets](https://pandas.pydata.org/docs/user_guide/scale.html)
