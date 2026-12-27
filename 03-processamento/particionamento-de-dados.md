# Particionamento de dados: arquivos e tabelas

Particionar pode reduzir leitura desnecessária e melhorar manutenção. Também pode piorar o sistema quando cria diretórios demais, arquivos minúsculos ou distribuição desigual.

## Escolha da coluna

Uma boa coluna costuma ser usada em filtros, ter cardinalidade moderada, distribuir volume razoavelmente e ser adequada à retenção. Datas são comuns em históricos; timestamp de alta precisão costuma gerar cardinalidade excessiva. Identificadores quase únicos raramente são boas colunas de partição de diretório.

## Exemplo

Se consultas filtram por mês e os dados são organizados por data, ano/mês pode reduzir arquivos candidatos. Se o volume diário é pequeno, particionar por dia pode criar muitos diretórios e arquivos sem benefício. Decida com base no padrão real de consulta e volume por período.

## Small files

Muitos arquivos pequenos aumentam overhead de listagem, planejamento e abertura. Considere compactação e ajuste das partições de saída. Não existe tamanho ideal único para todos os formatos, engines e storages.

## Data skew

Se uma chave concentra grande parte dos registros, algumas partições ficam muito maiores. Investigue distribuição por chave, tamanho e duração das tasks. Salting pode ajudar em casos específicos, mas aumenta complexidade e deve ser justificado por métricas.

## Boas práticas

1. Escolha colunas com base em filtros reais.
2. Avalie cardinalidade e volume por valor.
3. Evite particionar por colunas quase únicas.
4. Monitore quantidade e tamanho dos arquivos.
5. Planeje compactação e retenção.
6. Reavalie o layout quando padrões de consulta mudarem.

## Referências

- [Spark SQL Performance Tuning](https://spark.apache.org/docs/latest/sql-performance-tuning.html)
- [Delta Lake — Optimizations](https://docs.delta.io/optimizations-oss.html)
