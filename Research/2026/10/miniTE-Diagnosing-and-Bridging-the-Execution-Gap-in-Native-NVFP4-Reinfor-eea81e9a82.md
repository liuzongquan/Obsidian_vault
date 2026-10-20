---
title: "miniTE: Diagnosing and Bridging the Execution Gap in Native NVFP4 Reinforcement Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-10-20T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.23928"
tags: ["miniTE", "NVFP4", "RL训练加速"]
---

# miniTE: Diagnosing and Bridging the Execution Gap in Native NVFP4 Reinforcement Learning

提出miniTE实现跨引擎数值对齐的原生W4A4 LLM强化学习，B300节点吞吐为BF16的1.39倍。

[阅读原文](https://arxiv.org/abs/2610.23928)

## 内容

arXiv:2610.23928v1 Announce Type: cross
Abstract: Native NVFP4 promises to accelerate reinforcement learning (RL) for large language models (LLMs), but achieving stable learning across separate training and sampling engines remains challenging. We show that matching model weights and numerical formats is insufficient to ensure consistent policy evaluation, highlighting the importance of cross-engine numerical execution. We introduce miniTE, a lightweight framework that combines execution diagnostics, cross-engine numerical alignment, and efficient native W4A4 (4-bit weights and activations) GEMM computation for LLM RL. It improves numerical execution consistency without modifying the RL objective, while reducing implementation overhead to realize the benefits of native low-bit computation. Long-horizon RL experiments on Qwen3-30B-A3B demonstrate stable training and benchmark performance close to BF16, outperforming naive Transformer Engine (TE) NVFP4 in evaluation quality. On single NVIDIA B300 GPU node, the optimized learner reaches 33,540 tokens/s, yielding 1.39x and 1.47x the throughput of BF16 and TE NVFP4, respectively, for complete learner updates. We released the framework, kernels, diagnostics, and training configurations to make native low-bit RL easier.
