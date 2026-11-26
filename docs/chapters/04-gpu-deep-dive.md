# Chapter 4 — The GPU Deep Dive

A 14 GB model in FP16 needs more than 90 GB to train with Adam. The A100 has 40 or 80 GB. That is why the job dies with CUDA out of memory.

---

## Memory math

Total GPU memory ≈ Parameters + Gradients + Optimizer States + Activations.

| Component | 7B FP16 / Adam | What breaks if ignored |
|---|---|---|
| Parameters | ~14 GB | Underestimate: OOM at step 1 |
| Gradients | ~14 GB | Same |
| Optimizer states (FP32 Adam) | ~56 GB | This is the hidden killer. Single A100-40GB never fits |
| Activations | 8–20 GB (batch-dependent) | Long sequences or large batch: OOM later in the run |
| **Total** | **~92–104 GB** | One A100-80GB is tight. Two or ZeRO required |

When someone says the model is X GB, they mean the checkpoint. Training needs 4–8× that. Gradient checkpointing trades ~20–30% speed for 60–80% less activation memory.

---

## Precision

| Format | Bytes / param | Use | What breaks if wrong |
|---|---|---|---|
| FP32 | 4 | Full precision, master weights | Training large model: does not fit |
| BF16 | 2 | Preferred for training | FP16 without loss scaling: overflow. FP32: OOM |
| FP16 | 2 | Training with loss scaling, inference | BF16 preferred; FP16 needs extra care |
| INT8 | 1 | Quantized inference | Training: quality collapse |
| INT4 | 0.5 | Aggressive inference quantization | Quality drop; not for training |

| Scenario | Recommended | What breaks if wrong |
|---|---|---|
| Training from scratch or fine-tune | BF16 mixed | FP32: OOM or 2× slower. INT8: quality loss |
| Latency-sensitive inference | INT8 or FP16 | FP32: 2–4× lower throughput |
| Cost-sensitive inference | INT4 (GPTQ/AWQ) | Full precision: 4–8× more memory and cost |
| Legacy compatibility | FP32 | Newer formats: may break old code |

---

## Multi-GPU strategies

| Model size | Strategy | GPUs | Network | What breaks if wrong |
|---|---|---|---|---|
| <1B | Single or DP | 1–8 | PCIe ok | Over-provision InfiniBand: wasted cost |
| 1–10B | DP + ZeRO-2 | 4–16 | NVLink preferred | No NVLink: all-reduce slow, GPUs idle |
| 10–70B | ZeRO-3 / FSDP | 8–64 | NVLink + InfiniBand | Ethernet only: utilization collapses |
| 70B+ | 3D Parallelism | 64–512+ | NVLink + InfiniBand required | Missing either: job does not finish in reasonable time |

Data Parallelism needs the full model on every GPU. ZeRO-3 / FSDP shards parameters, gradients, and optimizer states. Tensor Parallelism needs NVLink; over PCIe it is useless. Pipeline Parallelism is less network-heavy but sensitive to latency.

If `nvidia-smi topo -m` shows PIX or PHB instead of NV#, you are on PCIe. Multi-GPU training will be slow. Confirm the SKU before debugging the model.

---

## When to use / when not to use

| Situation | Choice | What breaks if wrong |
|-----------|--------|----------------------|
| 7B training, one A100-40GB | Does not fit | OOM. Need ZeRO or larger GPU |
| Multi-GPU inside one node | NVLink SKU | PCIe: all-reduce bottleneck |
| Multi-node training | InfiniBand | Ethernet: 30–50% utilization drop |
| Inference only | Quantize + smaller GPU | Training SKU: overpay for unused capacity |
| Need maximum memory savings | ZeRO-3 or FSDP | Data Parallel alone: model does not fit |

Sibling handbook for the architectural decisions (when open weights change the equation, hybrid serving, agent cost): [AI for Architects](https://github.com/ricmmartins/ai-infrastructure-for-architects).
