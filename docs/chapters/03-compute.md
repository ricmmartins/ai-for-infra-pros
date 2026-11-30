# Chapter 3 — Compute: Where Intelligence Comes to Life

The difference between a training job that takes two days and one that takes ninety minutes is not a faster GPU. It is knowing which GPU to pick and how to connect them.

---

## Training vs Inference

Before you pick a SKU, know which mode you are serving. The infrastructure profiles are opposite.

| Dimension | Training | Inference | What breaks if you mix them |
|-----------|----------|-----------|----------------------------|
| Workload pattern | Batch, hours to weeks | Real-time, milliseconds | Training on inference cluster: SLA misses. Inference on training cluster: pays idle GPUs |
| GPU demand | Saturates every core | Often single GPU or CPU | Over-provisioned inference: cost. Under-provisioned training: OOM or weeks of runtime |
| Memory pressure | Weights + gradients + optimizer | Forward pass only | Training without enough HBM: OOM. Inference with training SKU: pays for unused capacity |
| Scaling axis | Scale-up + scale-out | Scale-out | Single big node for high QPS: bottleneck. Many small nodes for training: network becomes the limit |
| Cost model | GPU-hours | Cost per request | Wrong model: either budget overrun or unusable latency |
| Failure impact | Restart from checkpoint | Retry the request | No checkpoint: lose hours. No retry: user sees error |
| Network sensitivity | Extremely high (gradient sync) | Moderate | Ethernet for multi-node training: GPUs wait, utilization drops 30-50% |

Not every workload needs a GPU. Small models that fit in RAM and accept >50 ms latency often run fine on D or F series. Ask two questions before provisioning: are we training or serving, and what is the model size in parameters?

---

## Azure GPU VM Families

Choosing the family is the highest-impact decision. Get it wrong and you either wait days or burn money on idle silicon.

| Family | SKU Example | GPUs | GPU Memory | Interconnect | Best For | Approx. Cost/hr | What breaks if wrong choice |
|--------|-------------|------|------------|--------------|----------|-----------------|-----------------------------|
| NC T4 v3 | Standard_NC4as_T4_v3 | 1× T4 | 16 GiB | Ethernet | Cost-efficient inference, light training, dev/test | $0.53 | Model larger than 16 GiB: OOM. Multi-node training: no InfiniBand |
| NC T4 v3 | Standard_NC64as_T4_v3 | 4× T4 | 64 GiB | Ethernet | Multi-model inference, batch scoring | $4.25 | Training large model: no NVLink, slow |
| ND A100 v4 | Standard_ND96asr_v4 | 8× A100 40 GB | 320 GiB | InfiniBand HDR 200 Gb/s per GPU (8 links per VM) | Distributed training, large fine-tuning | $27.20 | Inference only: pays for unused interconnect. Small model: overkill |
| ND H100 v5 | Standard_ND96isr_H100_v5 | 8× H100 80 GB | 640 GiB | InfiniBand NDR [400 Gb/s per GPU (3.2 Tb/s per VM)](https://learn.microsoft.com/azure/virtual-machines/sizes/gpu-accelerated/ndh100v5-series) | Flagship training, LLMs | $98.32 | Anything smaller: 3-4× more expensive than A100 for little gain |
| NV A10 v5 | Standard_NV36ads_A10_v5 | 1× A10 | 24 GiB | Ethernet | Visualization, lightweight AI, dev/test | $1.80 | Production training: no InfiniBand, limited memory |
| D/E/F series | Standard_D16s_v5 | None | — | Accelerated Networking | Preprocessing, data pipelines, CPU inference | $0.77 | Any real training or large inference: too slow |

Prices are approximate pay-as-you-go for East US. Always check the Azure Pricing Calculator.

For inference, start with NC T4 if the model fits in 16 GiB. For training under ~10B parameters, one ND A100 node is often enough. For 70B+ from scratch, you need multiple H100 nodes with InfiniBand. Do not burn ND quota on notebooks.

The original ND-series (P40-based) was retired in September 2023. Templates that reference those SKUs will fail. Verify against current GPU-accelerated VM sizes before provisioning.

Not every ND VM has 8 GPUs. [ND GB200 v6](https://learn.microsoft.com/azure/virtual-machines/sizes/gpu-accelerated/nd-gb200-v6-series) and [ND GB300 v6](https://learn.microsoft.com/azure/virtual-machines/sizes/gpu-accelerated/nd-gb300-v6-series) have 4 GPUs per VM, deployed in NVL72 racks of 18 VMs (72 GPUs). GB300 doubles the InfiniBand bandwidth per GPU to 800 Gb/s. Neither supports Live Migration, Memory Preserving Updates or Service Healing, so plan fault handling around that. (Microsoft Learn, checked November 30, 2026.)

---

## Clustering

Three reasons to distribute: model does not fit in one GPU, training is too slow on one node, or inference QPS exceeds one VM.

| Platform | Best For | What breaks if wrong |
|----------|----------|----------------------|
| AKS | Inference at scale | Training jobs without proper taints and device plugin: pods Pending or GPUs invisible |
| Azure Machine Learning | Managed training | Inference at high QPS: job-based scaling is slower than HPA |
| VMSS | Homogeneous batch | Complex scheduling or mixed workloads: harder than AKS |
| Ray / DeepSpeed / Horovod | Distributed training | On top of wrong networking: GPUs idle waiting for all-reduce |

AKS GPU node pools get the taint `sku=gpu:NoSchedule`. Pods must tolerate it and request `nvidia.com/gpu`. The NVIDIA device plugin exposes the resource. Without it, Kubernetes does not see the GPUs. Many tutorials use the wrong taint key; pods stay Pending.

---

## Networking

Networking is often the bottleneck, not the GPU. Gradient sync after every step generates tens of gigabytes every few seconds. If the network cannot keep up, GPUs sit idle.

InfiniBand on ND SKUs enables RDMA directly between GPU memories. NCCL delivers 10× or more throughput versus TCP Ethernet. Without it, multi-node training utilization drops sharply.

Accelerated Networking drops latency from ~500 μs to ~25 μs on VMs that do not support InfiniBand. No extra cost.

| Feature | Throughput | Latency | Available On | What breaks without it |
|---------|-----------|---------|--------------|------------------------|
| InfiniBand NDR | 400 Gb/s per GPU | < 2 μs | ND H100 v5 | Multi-node LLM training: GPUs wait, job takes days instead of hours |
| InfiniBand HDR | 200 Gb/s per GPU | < 2 μs | ND A100 v4 | Same as above, smaller models |
| Accelerated Networking | Up to 100 Gbps | ~25 μs | Most D/E/F/N | Inference or data movement: higher latency, lower throughput |
| Standard Ethernet | Up to 100 Gbps | ~500 μs | All VMs | Distributed training: severe bottleneck |

Deploying multi-node training across availability zones adds latency that can cut throughput 30-50%. Use a proximity placement group to co-locate nodes.

When training is slow, check `ib_write_bw` between nodes before blaming the model. If a single link shows far less than 200 Gb/s (HDR) or 400 Gb/s (NDR), the network is the problem.

---

## When to use / when not to use

| Situation | Recommendation | What breaks if wrong |
|-----------|----------------|----------------------|
| Model fits in 16 GiB, inference | NC T4 | A100 or H100: pays 5-20× more for no gain |
| Fine-tune <10B | Single ND A100 node | Multiple H100: cost without need. Ethernet only: slow all-reduce |
| Train 70B+ from scratch | Multiple ND H100 + InfiniBand | Fewer or smaller GPUs: OOM or weeks of runtime |
| Dev/test notebooks | NV fractional or CPU | ND series: wastes quota and money |
| High-QPS inference | AKS + continuous batching | Single large node: bottleneck. Training SKU: overpay |
| Multi-node without InfiniBand | Avoid for training | Utilization collapses; job may never finish in reasonable time |

---

Sibling material for architectural decisions (when to choose open weights, hybrid patterns, agent cost amplification): [AI for Architects](https://github.com/ricmmartins/ai-infrastructure-for-architects).
