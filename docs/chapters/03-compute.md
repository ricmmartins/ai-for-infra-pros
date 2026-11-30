# Capítulo 3 — Compute: Onde a Inteligência Ganha Vida

A diferença entre um job de treinamento de dois dias e um de noventa minutos não é uma GPU mais rápida. É saber qual GPU escolher e como conectá-las.

---

## Treinamento vs Inferência

Antes de escolher o SKU, saiba qual modo você está atendendo. Os perfis de infraestrutura são opostos.

| Dimensão | Treinamento | Inferência | O que quebra se misturar |
|-----------|-------------|------------|--------------------------|
| Padrão de carga | Batch, horas a semanas | Tempo real, milissegundos | Treinamento no cluster de inferência: perde SLA. Inferência no de treinamento: paga GPU ociosa |
| Demanda de GPU | Satura todos os cores | Frequentemente uma GPU ou CPU | Inferência superdimensionada: custo. Treinamento subdimensionado: OOM ou semanas |
| Pressão de memória | Pesos + gradientes + otimizador | Apenas forward pass | Treinamento sem HBM suficiente: OOM. Inferência com SKU de treinamento: paga capacidade não usada |
| Eixo de escala | Scale-up + scale-out | Scale-out | Um nó grande para alto QPS: gargalo. Muitos nós pequenos para treinamento: rede vira limite |
| Modelo de custo | GPU-hours | Custo por request | Modelo errado: ou estoura orçamento ou latência inutilizável |
| Impacto de falha | Reinicia do checkpoint | Retry do request | Sem checkpoint: perde horas. Sem retry: usuário vê erro |
| Sensibilidade à rede | Extremamente alta | Moderada | Ethernet em treinamento multi-nó: GPUs esperam, utilização cai 30-50% |

Nem todo workload precisa de GPU. Modelos pequenos que cabem na RAM e aceitam >50 ms frequentemente rodam bem em séries D ou F. Pergunte duas coisas antes de provisionar: estamos treinando ou servindo, e qual o tamanho do modelo em parâmetros?

---

## Famílias de VMs com GPU no Azure

Escolher a família é a decisão de maior impacto. Erre e você ou espera dias ou queima dinheiro em silício ocioso.

| Família | Exemplo de SKU | GPUs | Memória | Interconexão | Melhor para | Custo/hr | O que quebra se errar |
|---------|----------------|------|---------|--------------|-------------|----------|-----------------------|
| NC T4 v3 | Standard_NC4as_T4_v3 | 1× T4 | 16 GiB | Ethernet | Inferência custo-eficiente, treinamento leve, dev/test | $0,53 | Modelo >16 GiB: OOM. Treinamento multi-nó: sem InfiniBand |
| ND A100 v4 | Standard_ND96asr_v4 | 8× A100 40 GB | 320 GiB | InfiniBand HDR 200 Gb/s por GPU (8 links por VM) | Treinamento distribuído, fine-tuning grande | $27,20 | Só inferência: paga interconexão não usada. Modelo pequeno: overkill |
| ND H100 v5 | Standard_ND96isr_H100_v5 | 8× H100 80 GB | 640 GiB | InfiniBand NDR [400 Gb/s por GPU (3,2 Tb/s por VM)](https://learn.microsoft.com/azure/virtual-machines/sizes/gpu-accelerated/ndh100v5-series) | Treinamento flagship, LLMs | $98,32 | Qualquer coisa menor: 3-4× mais caro que A100 para pouco ganho |
| D/E/F | Standard_D16s_v5 | Nenhuma | — | Accelerated Networking | Pré-processamento, pipelines, inferência CPU | $0,77 | Treinamento ou inferência grande: lento demais |

Preços aproximados pay-as-you-go East US. Sempre confira a Calculadora de Preços.

Para inferência, comece com NC T4 se o modelo cabe em 16 GiB. Para fine-tuning <10B, um nó ND A100 frequentemente basta. Para 70B+ do zero, precisa de múltiplos H100 com InfiniBand. Não queime cota ND em notebooks.

A série ND original (P40) foi descontinuada em setembro de 2023. Templates que a referenciam falham. Verifique a documentação atual antes de provisionar.

Nem toda VM ND tem 8 GPUs. A [ND GB200 v6](https://learn.microsoft.com/azure/virtual-machines/sizes/gpu-accelerated/nd-gb200-v6-series) e a [ND GB300 v6](https://learn.microsoft.com/azure/virtual-machines/sizes/gpu-accelerated/nd-gb300-v6-series) têm 4 GPUs por VM, instaladas em racks NVL72 de 18 VMs (72 GPUs). A GB300 dobra o InfiniBand por GPU para 800 Gb/s. Nenhuma das duas suporta Live Migration, Memory Preserving Updates ou Service Healing; planeje o tratamento de falhas com isso em mente. (Microsoft Learn, verificado em 30/11/2026.)

---

## Clustering e rede

Três motivos para distribuir: o modelo não cabe em uma GPU, o treinamento é lento em um nó, ou o QPS de inferência excede uma VM.

AKS para inferência em escala. Azure Machine Learning para treinamento gerenciado. VMSS para batch homogêneo. Ray/DeepSpeed/Horovod sobre a plataforma correta.

A rede frequentemente é o gargalo, não a GPU. InfiniBand nos SKUs ND permite RDMA direto entre memórias de GPU. NCCL entrega 10× ou mais versus Ethernet TCP. Sem ela, a utilização de treinamento multi-nó cai forte.

Deployar treinamento multi-nó em zonas de disponibilidade diferentes adiciona latência que pode cortar throughput 30-50%. Use proximity placement group.

Quando o treinamento está lento, rode `ib_write_bw` entre nós antes de culpar o modelo. Se um link estiver longe de 200 Gb/s (HDR) ou 400 Gb/s (NDR), a rede é o problema.

---

## Quando usar / quando não usar

| Situação | Recomendação | O que quebra se errar |
|-----------|----------------|-----------------------|
| Modelo cabe em 16 GiB, inferência | NC T4 | A100 ou H100: paga 5-20× mais sem ganho |
| Fine-tune <10B | Um nó ND A100 | Múltiplos H100: custo desnecessário. Só Ethernet: all-reduce lento |
| Treinar 70B+ do zero | Múltiplos ND H100 + InfiniBand | Menos ou menores: OOM ou semanas |
| Dev/test | NV fracionária ou CPU | Série ND: desperdiça cota e dinheiro |
| Alto QPS de inferência | AKS + continuous batching | Um nó grande: gargalo. SKU de treinamento: paga a mais |
| Multi-nó sem InfiniBand | Evitar para treinamento | Utilização colapsa; job pode não terminar em tempo razoável |

Material complementar para decisões arquiteturais (open weights, padrões híbridos, amplificação de custo de agents): [AI for Architects](https://github.com/ricmmartins/ai-infrastructure-for-architects).
