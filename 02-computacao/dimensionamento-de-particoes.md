# Dimensionamento inicial de partições

O número ideal depende do tamanho efetivamente lido, formato, tamanho dos arquivos, cores disponíveis, custo das tarefas, shuffle e distribuição das chaves.

## Estimativa de leitura

Uma estimativa simples é:

P_leitura ≈ teto(D / S)

- D = bytes de entrada lidos.
- S = tamanho-alvo aproximado por tarefa/split.
- P = partições estimadas.

Exemplo ilustrativo: 500 GiB equivalem a 512.000 MiB (1 GiB = 1024 MiB). Com alvo de 256 MiB por tarefa, a estimativa é 512.000 / 256 = **2.000 partições**.

É apenas um ponto de partida. Spark pode dividir arquivos em múltiplos input splits conforme formato e configuração; arquivos pequenos e formatos não divisíveis se comportam de outra forma.

## Não confunda os tipos

- **Leitura:** tarefas criadas para ler a origem.
- **Shuffle:** redistribuição após joins, aggregations e operações semelhantes.
- **Armazenamento:** diretórios/tabelas organizados por colunas.
- **Saída:** tarefas/arquivos produzidos na escrita.

Essas quantidades não precisam ser iguais. Ajustar uma não dimensiona automaticamente as outras.

## Paralelismo

Como aproximação, slots simultâneos dependem dos cores disponíveis aos executors e recursos reservados ao runtime. Exemplo: 8 executors × 4 cores = 32 slots teóricos. Não significa que 32 tarefas sejam sempre ideais: memória, I/O, concorrência e overhead importam.

Com 2.000 partições e 32 slots, o processamento ocorrerá em várias ondas. O objetivo é ter tarefas suficientes para distribuir o trabalho sem overhead excessivo.

## Shuffle partitions

Em Spark SQL, spark.sql.shuffle.partitions define o número padrão de partições para operações de shuffle SQL. O valor adequado depende do tamanho após shuffle e do paralelismo. Adaptive Query Execution (AQE) pode coalescer partições pequenas e otimizar decisões em runtime, conforme versão e configuração.

Observe tamanho após shuffle, duração das tasks, spill, GC, partições vazias e skew.

## repartition() e coalesce()

- repartition(n) redistribui os dados e normalmente envolve shuffle. Use para aumentar ou redistribuir partições.
- coalesce(n) normalmente reduz partições evitando shuffle completo. Pode gerar distribuição desigual.
- Evite coalesce(1) em grandes volumes como solução padrão: pode concentrar trabalho em uma única tarefa.

## Validação

1. Inspecione o plano físico com explain.
2. Observe Spark UI: stages, tasks, shuffle read/write, spill e duração.
3. Compare mediana e percentis de duração das tasks.
4. Verifique tamanho e quantidade de arquivos de saída.
5. Repita com dados representativos, alterando uma variável por vez.

128–512 MiB por partição aparece em alguns cenários como faixa inicial de experimentação, mas não é regra universal nem garantia. O tamanho ideal muda com formato, compressão, largura das linhas, memória, CPU e transformação.

**A métrica final é o comportamento observado**, não o número calculado isoladamente.

## Referências

- [Spark SQL Performance Tuning](https://spark.apache.org/docs/latest/sql-performance-tuning.html)
- [Spark Configuration](https://spark.apache.org/docs/latest/configuration.html)
