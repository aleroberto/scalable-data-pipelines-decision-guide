# Estimativas iniciais de capacidade

Estas fórmulas ajudam a estruturar uma estimativa. Não substituem benchmark, medição de runtime ou calculadora de custo do provedor.

## 1. Volume diário e retenção

Se o volume médio diário é V e a retenção é R dias:

Armazenamento lógico ≈ V × R

Exemplo: 80 GB/dia × 30 dias = 2.400 GB (2,4 TB em unidade decimal).

A estimativa não inclui réplicas, versões, arquivos temporários, logs, índices, metadados, compressão ou crescimento. Para capacidade física, acrescente esses componentes conforme a plataforma.

## 2. Crescimento

Com taxa de crescimento composta g por período e volume inicial V0:

Vn = V0 × (1 + g)^n

Exemplo: 2 TB com crescimento de 5% ao mês durante 12 meses:

V12 = 2 × 1,05^12 ≈ 3,59 TB.

Use crescimento observado e cenários (conservador, esperado e pico). Não extrapole uma taxa curta sem validar sazonalidade.

## 3. Estimativa de partições de leitura

P ≈ teto(D / S)

D é o volume de bytes lido; S é o alvo aproximado de bytes por tarefa. Exemplo: 500 GiB / 256 MiB ≈ 2.000 partições, usando 1 GiB = 1024 MiB.

O resultado depende de arquivos, formato, compressão, splits e engine. Não confunda partições de leitura com shuffle, armazenamento ou saída. Consulte o capítulo [Dimensionamento de partições](../02-computacao/dimensionamento-de-particoes.md).

## 4. Footprint de memória

Uma estimativa grosseira para dados tabulares carregados em memória é:

Memória necessária ≈ tamanho descomprimido × fator de expansão × margem operacional

O fator depende de tipos, representação, índices, objetos, cópias intermediárias, engine e transformações. Não existe fator universal confiável. Meça pico de RSS/heap com amostra representativa e inclua margem para concorrência e runtime.

Para processamento distribuído, estime por executor e por tarefa; não divida simplesmente o tamanho total pelo número de workers sem considerar shuffle, skew e memória reservada ao sistema.

## 5. Throughput mínimo para cumprir janela

Throughput médio necessário ≈ volume a processar / janela disponível.

Exemplo: 600 GB em 2 horas exige média de 300 GB/h (aproximadamente 83,3 MB/s em unidades decimais), sem contar overhead de leitura, transformação, shuffle e escrita.

Dimensione também para pico e variabilidade. A origem, a rede ou o destino podem limitar o throughput total.

## 6. Custo estimado

Custo de execução ≈ horas de recurso × preço por hora + armazenamento + requests + transferência + serviços auxiliares.

Separe custo fixo e variável. Considere inicialização, ociosidade, retries, ambientes de desenvolvimento, logs, retenção e tráfego entre regiões. Use a calculadora oficial do provedor e preços da região efetiva.

## 7. Como transformar estimativa em decisão

1. Declare unidades e premissas.
2. Calcule cenário médio e pico.
3. Identifique o gargalo provável.
4. Execute prova de conceito com dados representativos.
5. Compare tempo, memória, I/O, custo e qualidade do resultado.
6. Registre limites e gatilhos para reavaliar.

**Estimativa não é dimensionamento final.** A capacidade final deve ser validada por teste e observabilidade no ambiente alvo.
