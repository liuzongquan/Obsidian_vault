---
title: "Do Language Models Need Sleep? Offline Recurrence for Improved Online Inference"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2605.26099"
tags: ["LLM休眠机制", "离线循环", "KV缓存"]
---

# Do Language Models Need Sleep? Offline Recurrence for Improved Online Inference

提出类似睡眠的离线循环机制，用N次离线递推把上下文写入快权重SSM再清空KV缓存，推理延迟不变。

[阅读原文](https://arxiv.org/abs/2605.26099)

## 内容

arXiv:2605.26099v4 Announce Type: replace-cross
Abstract: Transformer-based large language models are increasingly used for long-horizon tasks; however, their attention mechanism scales poorly with context length. To handle this, we study a sleep-like consolidation mechanism in which a model periodically converts recent context into persistent fast weights before clearing its key-value cache. During the sleep, the model performs N offline recurrent passes over the accumulated context and updates the fast weights in its state-space model (SSM) blocks through a learned local rule. During inference, this shifts extra computation to the sleep while preserving the latency of wake-time prediction. We test our method on controlled synthetic tasks, including cellular automata and multi-hop graph retrieval, as well as a realistic math reasoning task, on which SSM-attention hybrid models fail. We then show that increasing sleep duration N for our models improves performance, with the largest gains on examples that require deeper reasoning. Code available at https://github.com/sangyun884/llm-sleep
