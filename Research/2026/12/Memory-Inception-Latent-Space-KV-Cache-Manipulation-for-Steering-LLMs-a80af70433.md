---
title: "Memory Inception: Latent-Space KV Cache Manipulation for Steering LLMs"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 83
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.06225"
tags: ["Memory Inception", "KV缓存", "激活引导"]
---

# Memory Inception: Latent-Space KV Cache Manipulation for Steering LLMs

免训练地在选定层插入文本派生KV库实现引导，结构化推理优于提示且KV存储最多降118倍。

[阅读原文](https://arxiv.org/abs/2605.06225)

## 内容

arXiv:2605.06225v3 Announce Type: replace-cross
Abstract: Steering large language models (LLMs) is usually done by either instruction prompting or activation steering. Prompting often gives strong control, but caches guidance tokens at every layer and can clutter long interactions; activation steering is compact but typically weaker and does not support large structured reminders. We introduce memory inception (MI), a training-free method that steers in latent attention space by inserting text-derived key-value (KV) banks only at selected layers. Rather than materializing reminder content throughout the prompt cache, MI treats steering as selective KV allocation, injecting latent slots only where the model routes to them. On matched personality-steering tasks, MI gives the best overall control--drift trade-off, remaining competitive with prompting while consistently outperforming CAA. On updateable guidance, MI supports mid-conversation behavior shifts without rewriting the visible transcript, achieving the highest post-shift alignment on Qwen3. On structured reasoning, MI outperforms visible prompting on HARDMath and PHYSICS (10/12 subject$\times$mode cells), serving as proxies for structured reasoning in verifiable domains, while cutting content-matched KV storage by up to 118$\times$. These results position MI as a powerful steering method when guidance is persistent, structured, or expensive to keep in the visible transcript.
