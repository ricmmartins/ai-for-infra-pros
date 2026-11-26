# Chapter 9 — Cost Engineering for AI Workloads

The cloud does not have a spending problem. It has a visibility problem. A single ND96isr_H100_v5 left running over a weekend costs roughly $4,700. The same mistake on a general-purpose VM costs $9.

---

## Why AI cost is different

GPU VMs cost 10–500× more than general-purpose VMs. Training is bursty: zero GPUs for two weeks, then 64 for five days. Token-based pricing adds a second variable that scales with prompt length and agent steps. Experimentation needs to stay fast; the guardrails have to be automatic.

---

## GPU cost modeling

| VM SKU | GPU | Count | Memory | Approx. Cost/Hour | Primary Use | What breaks if wrong |
|---|---|---|---|---|---|---|
| NC4as_T4_v3 | T4 | 1 | 16 GB | ~$0.53 | Inference, light fine-tuning | Model >16 GB: OOM. Large training: too slow |
| NC24ads_A100_v4 | A100 | 1 | 80 GB | ~$3.67 | Training, inference | H100 for this: 25× more expensive |
| ND96asr_v4 | A100 | 8 | 320 GB | ~$27.20 | Large-scale training | Inference only: pays for InfiniBand you do not use |
| ND96isr_H100_v5 | H100 | 8 | 640 GB | ~$98.00 | Frontier training | Anything smaller: 3–4× more than A100 for marginal gain |

Training cost ≈ GPU count × hours × price/GPU-hour + storage + networking.

Inference cost ≈ requests × average tokens × price per 1K tokens.

Fine-tuning a 7B model on 2× A100 for 18 hours is ~$135. Pre-training a 70B on 8× H100 VMs for 72 hours is ~$56k. Right-sizing is the difference.

---

## Purchasing models

| Factor | Pay-as-you-go | 1-Year Reserved | 3-Year Reserved | Spot VMs | What breaks if wrong |
|---|---|---|---|---|---|
| Discount | 0% | ~30–40% | ~50–60% | ~60–90% | Reserve too early: pay for idle. Spot without checkpoint: lose work and may cost more |
| Commitment | None | 1 year | 3 years | None | Long commitment on bursty training: locked into unused capacity |
| Eviction risk | None | None | None | High | Spot on production inference: outages |
| Best for | Experimentation | Steady inference | Long-term clusters | Fault-tolerant training | Wrong match: either overpay or miss deadlines |

Do not reserve until you have 2–3 months of utilization data. Start pay-as-you-go, measure, then reserve only the baseline you are sure you will sustain.

---

## Spot for training

Spot is safe only when the framework supports checkpoint-and-resume to durable storage. Without it, every eviction restarts from scratch and can cost more than pay-as-you-go.

Do not use Spot when deadlines are fixed, checkpointing is not implemented, jobs are under 1 hour, or you are serving production inference.

Checkpoint every 15 minutes if the job costs $50/hour so you cap rework at ~$12.50. Write to Blob or Azure Files, not local SSD. Spot can give 30 seconds notice; a 5-minute checkpoint write is lost.

Even with occasional eviction, Spot typically delivers 50–80% net savings on fault-tolerant training.

---

## Right-sizing

The most expensive GPU is the one doing nothing or doing work a cheaper GPU could handle.

| Workload | Starting SKU | What breaks if larger |
|---|---|---|
| Inference ≤13B | NC T4 | A100/H100: 5–185× more expensive for no gain |
| Inference 13B–70B | NC A100 | H100: pays for capacity you do not need |
| Fine-tune ≤13B | 1–2× A100 | Multi-node H100: cost without need |
| Fine-tune 70B+ | ND A100 8× | Single smaller GPU: OOM |
| Pre-training | ND H100 | A100 only: may not finish in time or fit |

If GPU compute utilization stays below 30% or memory below 50%, the SKU is oversized or the data pipeline is the bottleneck. Measure before scaling up.

Every dev/test GPU VM should have auto-shutdown. A single H100 node left from Friday evening to Monday morning is ~$4,700. Tag every experiment with owner and expected end date. Deallocate if the date passes and no one responds.

---

## Azure OpenAI: Standard vs PTU

| Factor | Standard (pay-per-token) | PTU | What breaks if wrong |
|---|---|---|---|
| Pricing | Per 1K tokens | Fixed hourly/monthly | Standard at high sustained volume: cost grows linearly. PTU at low volume: pay for idle capacity |
| Best for | Variable traffic | Steady high volume | Wrong choice: either surprise bill or wasted reservation |
| Latency | Shared, variable | Dedicated, consistent | Standard under burst: 429s. PTU oversized: pays for unused throughput |
| Scale to zero | Yes | No | PTU with no traffic: fixed cost with no benefit |

PTU usually starts to win when utilization is sustained at roughly 60–70%+ of the reserved throughput for that model and request shape. Use the capacity calculator. The break-even depends on model, region, cache rate, and current pricing. Do not treat 60–70% as a universal law.

Hybrid works: PTU for the baseline, Standard for bursts.

---

## When to use / when not to use

| Situation | Approach | What breaks if wrong |
|-----------|----------|----------------------|
| Unpredictable experiments | Pay-as-you-go + auto-shutdown | Reserve early: locked into idle capacity. No auto-shutdown: weekend bill |
| Steady inference baseline | Reserved or PTU | Pay-as-you-go: higher unit cost. Oversized PTU: idle spend |
| Fault-tolerant training | Spot + checkpoint | Spot without checkpoint: rework exceeds savings. Production inference on Spot: outages |
| High sustained token volume | PTU after calculator | Stay on Standard: cost scales with traffic. PTU too early: pay for unused capacity |
| Dev/test GPU | Auto-shutdown + tagging | No policy: $4k+ weekend surprises |

Sibling handbook for the architectural layer (when open weights change the cost equation, agent step limits, hybrid routing): [AI for Architects](https://github.com/ricmmartins/ai-infrastructure-for-architects).
