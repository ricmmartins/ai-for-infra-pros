# Capítulo 7 — Monitoramento e Observabilidade para Workloads de IA

O dashboard pode estar verde enquanto o modelo está errado. Infraestrutura saudável não significa que o workload está funcionando.

---

## Seis dimensões

| Dimensão | O que observar | O que quebra se pular |
|-----------|----------------|-----------------------|
| Compute | Utilização GPU, HBM, temperatura, ECC | OOM ou thermal throttle sem aviso. GPUs ociosas queimam dinheiro |
| Modelo | Qualidade, drift, taxa de alucinação | Usuários recebem respostas ruins enquanto toda métrica de infra está verde |
| Rede | Saúde do InfiniBand, throughput NCCL | Um link ruim corta treinamento multi-nó em 30–50% |
| Dados | Frescor do pipeline, erros de schema | RAG ou treinamento usa dados velhos; o sistema continua rodando |
| Custo | GPU-hours, tokens, custo por request | A conta explode antes de alguém notar |
| Segurança | Prompt injection, uso anômalo de tokens | WAF tradicional não pega |

Prioridade: Compute e Custo primeiro (outage ou conta imediata). Modelo e Segurança em seguida (qualidade silenciosa ou abuso). Rede e Dados depois.

---

## Métricas de GPU

| Métrica | Aviso | Crítico | O que quebra se ignorar |
|---------|-------|---------|-------------------------|
| Utilização de GPU | <30% sustentado | <10% | Pagando silício ocioso. Ou inferência otimizada para latência (aceitável) |
| Memória de GPU usada | >85% | >95% | OOM no próximo batch ou request |
| Temperatura | >78°C | >83°C | Thermal throttle, depois crash |
| ECC não corrigível | >0 | >0 | Degradação de hardware; troque a GPU |

Baixa utilização nem sempre é ruim. Inferência sensível a latência frequentemente roda mais fria de propósito. Treinamento deve estar alto.

DCGM Exporter como DaemonSet + Azure Managed Prometheus é o caminho. Managed Prometheus não coleta DCGM só porque o pod existe. Você precisa da configuração de métricas gerenciadas de GPU.

---

## Azure OpenAI

Limites de TPM e RPM geram 429s. TTFT acima de 2 s parece lento mesmo se a geração total estiver ok. Taxa sustentada de 429 acima de 1% exige ação: fila, multi-região ou PTU.

Registre uso de tokens por deployment e time. Um prompt não otimizado que manda 4k tokens em vez de 500 multiplica a conta por 8×.

---

## Quando usar / quando não usar

| Situação | Abordagem | O que quebra se errar |
|-----------|-----------|-----------------------|
| Cluster de treinamento | Alta utilização GPU + saúde InfiniBand + sucesso de checkpoint | Só métricas de infra: perde ranks travados |
| Serviço de inferência | TTFT, tokens/s, profundidade de fila, amostra de qualidade | Só 200 OK: perde regressão de qualidade |
| Azure OpenAI | TPM/RPM, taxa de 429, atribuição de tokens | Sem logs de tokens: não explica a conta |
| RAG ou agent | Frescor de retrieval + contagem de steps + custo por execução | Só métricas de GPU: perde índice velho ou steps descontrolados |
| Controle de custo | Alertas em 80% do orçamento e da cota de GPU | Sem alertas: surpresa de fim de semana |

Handbook irmão para a camada de decisão (quando adicionar observabilidade de agents, custo de roteamento híbrido, residência de open weights): [AI for Architects](https://github.com/ricmmartins/ai-infrastructure-for-architects).
