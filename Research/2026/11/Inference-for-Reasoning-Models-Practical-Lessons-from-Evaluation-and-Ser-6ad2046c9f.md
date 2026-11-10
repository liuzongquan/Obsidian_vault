---
title: "Inference for Reasoning Models: Practical Lessons from Evaluation and Serving"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10845"
tags: ["推理模型", "推理服务", "评估"]
---

# Inference for Reasoning Models: Practical Lessons from Evaluation and Serving

书籍讨论推理模型评估与服务设置如何影响基准分数、成本与可复现性。

[阅读原文](https://arxiv.org/abs/2611.10845)

## 内容

arXiv:2611.10845v1 Announce Type: new
Abstract: Running a language model involves more than its trained weights. The same model can receive very different benchmark scores, produce different answers, or cost more to serve depending on how it is evaluated and run. In one experiment in this book, changing only the maximum response length moved accuracy on a math benchmark from 0.08% to 93.18%.
This book explains how inference settings shape the results we report and the systems we deploy. We begin with evaluation, including generation limits, answer extraction, scoring methods, and quantization. We then examine why outputs can change across batches, attention backends, and caching, even when sampling is disabled. The next chapters cover serving performance, including batching, memory capacity, latency, throughput, and cost. We also study structured outputs, tool calls, reasoning budgets, and long-context tasks, showing what these controls and benchmarks do and do not establish.
The book concludes with practical guidance for recording inference runs, checking evaluations, estimating capacity, and comparing systems fairly. Written for researchers and engineers working with language models, it aims to make inference results easier to understand, reproduce, and trust.
