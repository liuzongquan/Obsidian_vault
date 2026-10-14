---
title: "Think Before You Speak: Enabling Training-Free Latent Communication Between Language Models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-10-14T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.16165"
tags: ["CacheFuse", "KV缓存", "潜在通信"]
---

# Think Before You Speak: Enabling Training-Free Latent Communication Between Language Models

提出免训练CacheFuse通过线性插值融合上游KV缓存，准确率提升最多8.6点、TTFT加速12.2倍。

[阅读原文](https://arxiv.org/abs/2610.16165)

## 内容

arXiv:2610.16165v1 Announce Type: new
Abstract: Large language models (LLMs) have demonstrated remarkable capabilities in solving complex tasks in coding, mathematical logic, and iterative reasoning, especially by coordinating effectively within multi-agent systems (MAS). However, language agents traditionally communicate via text exchange, which introduces a bottleneck in information transfer and adds prefill latency for downstream agents. Recent work proposes that directly sharing the key-value (KV) cache between language models can enable efficient latent collaboration, entirely bypassing standard text-based communication. To enable latent communication between heterogeneous models of different sizes, prior work introduces trained fusion adapters for each model pair, which limits practical deployment. We introduce CacheFuse, a training-free method which demonstrates that augmenting a downstream model with an upstream model's KV cache using linear interpolation consistently enables superior performance than the standalone downstream model can achieve. We systematically analyze CacheFuse across four reasoning and knowledge benchmarks and demonstrate up to 8.6 percentage points higher accuracy compared to single-model baselines and up to 12.2x TTFT speedup compared to text-based communication in multi-model inference.
