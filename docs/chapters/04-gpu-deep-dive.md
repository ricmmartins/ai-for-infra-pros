# Capítulo 4 — Mergulho Profundo nas GPUs

Um modelo de 14 GB em FP16 precisa de mais de 90 GB para treinar com Adam. A A100 tem 40 ou 80 GB. É por isso que o job morre com CUDA out of memory.

---

## Conta da memória

Memória total da GPU ≈ Parâmetros + Gradientes + Estados do otimizador + Ativações.

| Componente | 7B FP16 / Adam | O que quebra se ignorar |
|---|---|---|
| Parâmetros | ~14 GB | Subestimar: OOM no passo 1 |
| Gradientes | ~14 GB | Mesmo |
| Estados do otimizador (FP32 Adam) | ~56 GB | Este é o assassino oculto. Uma A100-40GB nunca cabe |
| Ativações | 8–20 GB (depende do batch) | Sequências longas ou batch grande: OOM mais tarde |
| **Total** | **~92–104 GB** | Uma A100-80GB fica apertada. Precisa de duas ou ZeRO |

Quando alguém diz que o modelo tem X GB, está falando do checkpoint. Treinamento precisa de 4–8× isso. Gradient checkpointing troca ~20–30% de velocidade por 60–80% menos memória de ativações.

---

## Precisão

| Formato | Bytes / parâmetro | Uso | O que quebra se errar |
|---|---|---|---|
| FP32 | 4 | Precisão total, pesos master | Treinar modelo grande: não cabe |
| BF16 | 2 | Preferido para treinamento | FP16 sem loss scaling: overflow. FP32: OOM |
| FP16 | 2 | Treinamento com loss scaling, inferência | BF16 preferido; FP16 exige cuidado extra |
| INT8 | 1 | Inferência quantizada | Treinamento: colapso de qualidade |
| INT4 | 0,5 | Quantização agressiva de inferência | Queda de qualidade; não é para treinamento |

| Cenário | Recomendado | O que quebra se errar |
|---|---|---|
| Treinamento do zero ou fine-tune | BF16 mixed | FP32: OOM ou 2× mais lento. INT8: perda de qualidade |
| Inferência sensível a latência | INT8 ou FP16 | FP32: 2–4× menos throughput |
| Inferência sensível a custo | INT4 (GPTQ/AWQ) | Precisão total: 4–8× mais memória e custo |
| Compatibilidade legada | FP32 | Formatos novos: podem quebrar código antigo |

---

## Estratégias multi-GPU

| Tamanho do modelo | Estratégia | GPUs | Rede | O que quebra se errar |
|---|---|---|---|---|
| <1B | Single ou DP | 1–8 | PCIe ok | Superprovisionar InfiniBand: custo desperdiçado |
| 1–10B | DP + ZeRO-2 | 4–16 | NVLink preferido | Sem NVLink: all-reduce lento, GPUs ociosas |
| 10–70B | ZeRO-3 / FSDP | 8–64 | NVLink + InfiniBand | Só Ethernet: utilização colapsa |
| 70B+ | 3D Parallelism | 64–512+ | NVLink + InfiniBand obrigatório | Faltar qualquer um: job não termina em tempo razoável |

Data Parallelism precisa do modelo inteiro em cada GPU. ZeRO-3 / FSDP fragmentam parâmetros, gradientes e estados do otimizador. Tensor Parallelism exige NVLink; sobre PCIe é inútil. Pipeline Parallelism é menos pesado em rede, mas sensível a latência.

Se `nvidia-smi topo -m` mostrar PIX ou PHB em vez de NV#, você está em PCIe. Treinamento multi-GPU vai ser lento. Confirme o SKU antes de depurar o modelo.

---

## Quando usar / quando não usar

| Situação | Escolha | O que quebra se errar |
|-----------|---------|-----------------------|
| Treinamento 7B, uma A100-40GB | Não cabe | OOM. Precisa de ZeRO ou GPU maior |
| Multi-GPU dentro de um nó | SKU com NVLink | PCIe: gargalo de all-reduce |
| Treinamento multi-nó | InfiniBand | Ethernet: queda de 30–50% na utilização |
| Só inferência | Quantizar + GPU menor | SKU de treinamento: paga capacidade não usada |
| Precisa de máxima economia de memória | ZeRO-3 ou FSDP | Só Data Parallel: modelo não cabe |

Handbook irmão para as decisões arquiteturais (quando open weights mudam a equação, serving híbrido, custo de agents): [AI for Architects](https://github.com/ricmmartins/ai-infrastructure-for-architects).
