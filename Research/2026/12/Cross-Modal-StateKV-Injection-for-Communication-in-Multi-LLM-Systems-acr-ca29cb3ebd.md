---
title: "Cross-Modal StateKV Injection for Communication in Multi-LLM Systems across Temporal Segments"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22304"
tags: ["StateKV", "多LLM通信", "视频理解"]
---

# Cross-Modal StateKV Injection for Communication in Multi-LLM Systems across Temporal Segments

研究跨模态StateKV注入，用文本Token位置的KV状态在多LLM间传递互补视频观测，在MLVU和Video-MME上获得任务相关增益。

[阅读原文](https://arxiv.org/abs/2611.22304)

## 内容

arXiv:2611.22304v2 Announce Type: replace
Abstract: Video understanding with multiple multimodal language models requires a communication interface that can transfer complementary visual observations. Text-based communication is interpretable, but introduces an intermediate generation stage and can omit information relevant to subsequent reasoning. We study Cross-Modal StateKV Injection, a provider--carrier framework that communicates through key--value (KV) states at the text-token positions that follow the visual input. Provider models observe complementary video frames; because the shared prompt tokens attend to each model's preceding visual tokens, their KV states carry visual-context-conditioned information. The provider's text-span states are projected into the carrier representation space and integrated into the corresponding carrier text-token entries through gated residual updates, leaving the carrier's visual-token entries unchanged. Injection preserves the carrier KV-cache sequence length, while retaining the additional computation required by the providers and the communication module. The reported experiments on MLVU and Video-MME compare carrier-only inference, text-based communication, and StateKV with two provider architectures. Results show modest, task-dependent accuracy gains and lower reported latency than the evaluated text-communication baseline, with some categories remaining unchanged or decreasing. Increasing provider-side frame coverage offers additional gains on selected tasks without extending the carrier cache. These findings motivate further study of KV-state communication of visual context under explicitly controlled observation and computation budgets.
