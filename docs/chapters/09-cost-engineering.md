# Capítulo 9 — Engenharia de Custos para Cargas de Trabalho de IA

A nuvem não tem um problema de gastos. Tem um problema de visibilidade. Uma única ND96isr_H100_v5 deixada ligada no fim de semana custa cerca de $4.700. O mesmo erro em uma VM de uso geral custa $9.

---

## Por que o custo de IA é diferente

VMs com GPU custam 10–500× mais que VMs de uso geral. Treinamento é intermitente: zero GPUs por duas semanas, depois 64 por cinco dias. Precificação por tokens adiciona uma segunda variável que escala com o tamanho do prompt e os steps do agent. A experimentação precisa continuar rápida; os guardrails têm que ser automáticos.

---

## Modelagem de custo de GPU

| SKU da VM | GPU | Qtd | Memória | Custo Aprox./Hora | Uso principal | O que quebra se errar |
|---|---|---|---|---|---|---|
| NC4as_T4_v3 | T4 | 1 | 16 GB | ~$0,53 | Inferência, fine-tuning leve | Modelo >16 GB: OOM. Treinamento grande: lento demais |
| NC24ads_A100_v4 | A100 | 1 | 80 GB | ~$3,67 | Treinamento, inferência | H100 para isso: 25× mais caro |
| ND96asr_v4 | A100 | 8 | 320 GB | ~$27,20 | Treinamento em larga escala | Só inferência: paga InfiniBand que não usa |
| ND96isr_H100_v5 | H100 | 8 | 640 GB | ~$98,00 | Treinamento de fronteira | Qualquer coisa menor: 3–4× mais que A100 para ganho marginal |

Custo de treinamento ≈ quantidade de GPUs × horas × preço/GPU-hora + armazenamento + rede.

Custo de inferência ≈ requests × tokens médios × preço por 1K tokens.

Fine-tuning de um modelo 7B em 2× A100 por 18 horas é ~$135. Pré-treinamento de um 70B em 8 VMs H100 por 72 horas é ~$56k. O dimensionamento certo é a diferença.

---

## Modelos de compra

| Fator | Pay-as-you-go | Reserved 1 ano | Reserved 3 anos | Spot VMs | O que quebra se errar |
|---|---|---|---|---|---|
| Desconto | 0% | ~30–40% | ~50–60% | ~60–90% | Reservar cedo: paga ocioso. Spot sem checkpoint: perde trabalho e pode custar mais |
| Compromisso | Nenhum | 1 ano | 3 anos | Nenhum | Compromisso longo em treinamento intermitente: trava em capacidade não usada |
| Risco de evicção | Nenhum | Nenhum | Nenhum | Alto | Spot em inferência de produção: outages |
| Ideal para | Experimentação | Inferência estável | Clusters de longo prazo | Treinamento tolerante a falhas | Combinação errada: ou paga a mais ou perde prazo |

Não reserve até ter 2–3 meses de dados de utilização. Comece com pay-as-you-go, meça e reserve apenas a base que tem certeza de sustentar.

---

## Spot para treinamento

Spot só é seguro quando o framework suporta checkpoint-and-resume para armazenamento durável. Sem isso, toda evicção reinicia do zero e pode custar mais que pay-as-you-go.

Não use Spot quando prazos são fixos, checkpointing não está implementado, jobs têm menos de 1 hora ou você está servindo inferência de produção.

Faça checkpoint a cada 15 minutos se o job custa $50/hora para limitar o retrabalho a ~$12,50. Grave em Blob ou Azure Files, não em SSD local. Spot pode dar 30 segundos de aviso; uma escrita de checkpoint de 5 minutos se perde.

Mesmo com evicção ocasional, Spot tipicamente entrega 50–80% de economia líquida em treinamento tolerante a falhas.

---

## Dimensionamento certo

A GPU mais cara é a que não faz nada ou faz trabalho que uma GPU mais barata faria igualmente bem.

| Carga | SKU inicial | O que quebra se maior |
|---|---|---|
| Inferência ≤13B | NC T4 | A100/H100: 5–185× mais caro sem ganho |
| Inferência 13B–70B | NC A100 | H100: paga capacidade que não precisa |
| Fine-tune ≤13B | 1–2× A100 | Multi-nó H100: custo desnecessário |
| Fine-tune 70B+ | ND A100 8× | GPU menor única: OOM |
| Pré-treinamento | ND H100 | Só A100: pode não terminar no prazo ou não caber |

Se a utilização de compute da GPU fica abaixo de 30% ou a memória abaixo de 50%, o SKU está superdimensionado ou o pipeline de dados é o gargalo. Meça antes de escalar.

Toda VM de GPU de dev/test deve ter auto-shutdown. Um nó H100 deixado da sexta à noite até segunda de manhã é ~$4.700. Tag todo experimento com owner e data de fim esperada. Desaloque se a data passar e ninguém responder.

---

## Azure OpenAI: Standard vs PTU

| Fator | Standard (pay-per-token) | PTU | O que quebra se errar |
|---|---|---|---|
| Preço | Por 1K tokens | Fixo por hora/mês | Standard em volume sustentado alto: custo cresce linear. PTU em volume baixo: paga capacidade ociosa |
| Ideal para | Tráfego variável | Volume alto estável | Escolha errada: ou surpresa na conta ou reserva desperdiçada |
| Latência | Compartilhada, variável | Dedicada, consistente | Standard em pico: 429s. PTU superdimensionado: paga throughput não usado |
| Escala a zero | Sim | Não | PTU sem tráfego: custo fixo sem benefício |

PTU geralmente começa a valer quando a utilização se sustenta em torno de 60–70%+ do throughput reservado para aquele modelo e forma de request. Use a calculadora de capacidade. O break-even depende do modelo, região, taxa de cache e preço atual. Não trate 60–70% como lei universal.

Híbrido funciona: PTU para a base, Standard para picos.

---

## Quando usar / quando não usar

| Situação | Abordagem | O que quebra se errar |
|-----------|-----------|-----------------------|
| Experimentos imprevisíveis | Pay-as-you-go + auto-shutdown | Reservar cedo: trava em capacidade ociosa. Sem auto-shutdown: conta de fim de semana |
| Base de inferência estável | Reserved ou PTU | Pay-as-you-go: custo unitário mais alto. PTU superdimensionado: gasto ocioso |
| Treinamento tolerante a falhas | Spot + checkpoint | Spot sem checkpoint: retrabalho supera a economia. Inferência de produção em Spot: outages |
| Volume alto sustentado de tokens | PTU depois da calculadora | Ficar no Standard: custo escala com o tráfego. PTU cedo demais: paga capacidade não usada |
| GPU de dev/test | Auto-shutdown + tagging | Sem política: surpresas de $4k+ no fim de semana |

Handbook irmão para a camada arquitetural (quando open weights mudam a equação de custo, limites de steps de agents, roteamento híbrido): [AI for Architects](https://github.com/ricmmartins/ai-infrastructure-for-architects).
