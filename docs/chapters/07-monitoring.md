# Chapter 7 — Monitoring and Observability for AI Workloads

The dashboard can be green while the model is wrong. Infrastructure healthy does not mean the workload is working.

---

## Six dimensions

| Dimension | What to watch | What breaks if you skip it |
|-----------|---------------|----------------------------|
| Compute | GPU util, HBM, temperature, ECC | OOM or thermal throttle with no warning. Idle GPUs burn money |
| Model | Quality, drift, hallucination rate | Users get bad answers while every infra metric is green |
| Network | InfiniBand health, NCCL throughput | One bad link cuts multi-node training 30–50% |
| Data | Pipeline freshness, schema errors | RAG or training uses stale data; system still runs |
| Cost | GPU-hours, tokens, cost per request | Bill explodes before anyone notices |
| Security | Prompt injection, anomalous token use | Traditional WAF misses it |

Priority: Compute and Cost first (immediate outage or bill). Model and Security next (silent quality or abuse). Network and Data after that.

---

## GPU metrics

| Metric | Warning | Critical | What breaks if ignored |
|--------|---------|----------|------------------------|
| GPU Utilization | <30% sustained | <10% | Paying for idle silicon. Or latency-optimized inference (acceptable) |
| GPU Memory Used | >85% | >95% | OOM on next batch or request |
| Temperature | >78°C | >83°C | Thermal throttle, then crash |
| ECC Uncorrectable | >0 | >0 | Hardware degradation; replace GPU |

Low utilization is not always bad. Latency-sensitive inference often runs cooler on purpose. Training should be high.

DCGM Exporter as DaemonSet + Azure Managed Prometheus is the path. Managed Prometheus does not scrape DCGM just because the pod exists. You need the managed GPU metrics config.

---

## Azure OpenAI

TPM and RPM limits produce 429s. TTFT above 2 s feels slow even if total generation is fine. Sustained 429 rate above 1% needs action: queue, multi-region, or PTU.

Log token usage by deployment and team. An unoptimized prompt that sends 4k tokens instead of 500 multiplies the bill by 8×.

---

## When to use / when not to use

| Situation | Approach | What breaks if wrong |
|-----------|----------|----------------------|
| Training cluster | High GPU util + InfiniBand health + checkpoint success | Only infra metrics: miss stalled ranks |
| Inference service | TTFT, tokens/s, queue depth, quality sample | Only 200 OK: miss quality regression |
| Azure OpenAI | TPM/RPM, 429 rate, token attribution | No token logs: cannot explain the bill |
| RAG or agent | Retrieval freshness + step count + cost per execution | Only GPU metrics: miss stale index or runaway steps |
| Cost control | Alerts at 80% of budget and GPU quota | No alerts: weekend surprise |

Sibling handbook for the decision layer (when to add agent observability, hybrid routing cost, open-weights residency): [AI for Architects](https://github.com/ricmmartins/ai-infrastructure-for-architects).
