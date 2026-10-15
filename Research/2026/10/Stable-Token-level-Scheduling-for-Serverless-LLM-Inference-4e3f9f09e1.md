---
title: "Stable Token-level Scheduling for Serverless LLM Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.17689"
tags: ["TWP", "无服务器推理", "Token级调度"]
---

# Stable Token-level Scheduling for Serverless LLM Inference

提出Token Window Pacing闭环调度框架，在Token级而非批次级调控请求准入，吞吐较ServerlessLLM最高提升45%。

[阅读原文](https://arxiv.org/abs/2610.17689)

## 内容

arXiv:2610.17689v1 Announce Type: new
Abstract: Serverless inference is emerging as an efficient deployment model for Large Language Models (LLMs) due to its ability to elastically scale resources, improve GPU utilization through resource sharing, and reduce infrastructure costs. However, existing approaches primarily optimize time to first token (TTFT) while overlooking inter-token latency (ITL), a key determinant of user experience during response generation. We observe that LLM inference comprises a computation-intensive prefill stage and a bandwidth-bound decode stage, where admitting new requests can disrupt ongoing decoding and increase latency. To address this, we propose Token Window Pacing (TWP), a closed-loop scheduling framework that leverages runtime feedback from ITL, queue depth, and workload characteristics to regulate request admission at the token level instead of the batch level. TWP dynamically adjusts a selfregulating token window and incorporates chunk-based prefill to minimize interference from incoming requests. Experiments on realistic serverless workloads show that TWP delivers stable TTFT, significantly reduces latency spikes, lowers P99 tail latency, minimizes ITL variation, and improves throughput by up to 45% over ServerlessLLM and 58% over conventional schedulers. These results demonstrate that feedback-driven tokenlevel scheduling enables stable, high-throughput serverless LLM inference without modifying the underlying model.
