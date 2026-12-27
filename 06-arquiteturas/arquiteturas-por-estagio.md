# Arquiteturas por estágio de maturidade

Volume ajuda a dimensionar, mas não determina sozinho a arquitetura. Maturidade deve acompanhar latência, confiabilidade, governança, concorrência e capacidade operacional.

## Estágio 1 — Carga simples e controlada

Poucas fontes, execução periódica, volume administrável e janela confortável.

Possível desenho: extração agendada; transformação Python/SQL; Parquet ou banco analítico existente; validações de schema, contagem e regras críticas; logs, alertas e reprocessamento por período.

Evite cluster distribuído, Kafka e múltiplas camadas sem requisito que justifique.

## Estágio 2 — Crescimento e múltiplos consumidores

Maior volume, mais fontes, dependências e necessidade de histórico/reprocessamento.

Possível desenho: object storage; Parquet e/ou Delta; engine distribuída quando medição justificar; orquestrador; camadas bronze/silver/gold quando agregarem governança; observabilidade, catálogo e controle de acesso.

## Estágio 3 — Eventos e múltiplos domínios

Freshness baixa, produtores e consumidores independentes, grande concorrência e operação madura.

Possível desenho: plataforma de eventos quando replay e desacoplamento forem necessários; streaming/micro-batch conforme latência; tabelas transacionais; contratos de eventos; governança; SLOs, monitoramento de lag, capacidade, segurança e recuperação testada.

## Gatilhos de evolução

| Gatilho medido | Investigue |
|---|---|
| Janela batch não atendida | Otimização, paralelismo, engine |
| Memória local insuficiente | Leitura e distribuição |
| Freshness excede requisito | Frequência, micro-batch, streaming |
| Reprocessamento lento/arriscado | Checkpoints, particionamento, idempotência |
| Consumidores acoplados | Contratos, eventos, serving |
| Custo imprevisível | Autoscaling, retenção, layout e uso |

Evolua uma dimensão por vez. Identifique o gargalo e selecione a menor mudança capaz de removê-lo. Registre custo operacional e novas responsabilidades.
