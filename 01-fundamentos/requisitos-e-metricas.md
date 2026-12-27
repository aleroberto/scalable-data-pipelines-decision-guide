# Requisitos e métricas antes da arquitetura

Uma arquitetura escalável começa com requisitos explícitos. Sem isso, decisões como escolher Spark, Kafka ou streaming tendem a ser baseadas em preferência, não em necessidade.

## Caracterize a carga

| Dimensão | O que medir | Por que importa |
|---|---|---|
| Volume | GB/TB por lote e por dia | Estima I/O, armazenamento e custo |
| Registros | Linhas e tamanho médio | Ajuda a entender overhead e cardinalidade |
| Frequência | Execuções por hora/dia | Determina concorrência e janela |
| Crescimento | Variação semanal/mensal | Evita dimensionar só para o presente |
| Formato | CSV, JSON, Parquet, Avro etc. | Afeta leitura, compressão e schema |
| Transformação | Filtros, joins, agregações, UDFs | Determina CPU, memória e shuffle |
| Chaves | Cardinalidade e distribuição | Afeta joins e paralelismo |
| Consumo | Consultas, concorrência e retenção | Influencia layout e serving |

Não confunda tamanho comprimido em disco com tamanho em memória. Um CSV comprimido pode ocupar muito mais memória após parsing. Formatos colunares permitem leitura seletiva, mas o custo depende do plano e das colunas utilizadas.

## Requisitos não funcionais

- **Freshness:** tempo máximo entre origem e disponibilidade.
- **SLA:** janela máxima para concluir o processamento.
- **Disponibilidade:** percentual de execuções dentro da janela.
- **RPO:** perda máxima de dados tolerada.
- **RTO:** tempo máximo para recuperação.
- **Reprocessamento:** capacidade de reconstruir período ou subconjunto.
- **Idempotência:** repetir a entrada produz o mesmo estado lógico.
- **Segurança:** classificação, criptografia, auditoria e acesso.
- **Custo:** orçamento por execução, dia ou unidade processada.

## Construa uma linha de base

Meça tempo de leitura, transformação e escrita; CPU, memória e I/O; volume lido/gravado; quantidade e tamanho dos arquivos; retries, falhas e recuperação; custo por execução, quando disponível.

Separe espera, leitura, processamento e escrita. Um job lento nem sempre precisa de mais workers: pode estar limitado por rede, origem, skew, arquivos pequenos ou serialização.

## Matriz de decisão inicial

| Sinal observado | Investigue primeiro | Possível resposta |
|---|---|---|
| Processo local atende à janela | Otimização SQL/Python e I/O | Manter execução simples |
| Memória local insuficiente | Chunks, filtros e projeções | Reduzir footprint ou distribuir |
| Joins/agregações dominam | Plano, cardinalidade e skew | Otimizar ou distribuir |
| Muitas cargas independentes | Concorrência e isolamento | Paralelismo controlado |
| Freshness exige segundos | Latência ponta a ponta | Avaliar streaming/eventos |
| Falhas exigem intervenção | Checkpoints, retries, observabilidade | Melhorar orquestração |
| Custo cresce mais que volume | Recursos, small files, reprocessamento | Rever layout e estratégia |

A resposta é hipótese, não decisão automática. Valide com métricas e prova de conceito.

## Registre a decisão

Documente contexto, requisitos, métricas, alternativas, decisão, justificativa, trade-offs, riscos, forma de validação e gatilhos para reavaliar. Uma decisão madura também declara quando **não** usar determinada tecnologia.
