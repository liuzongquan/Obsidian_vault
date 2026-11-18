---
title: "Cross-Modal StateKV Injection for Communication in Multi-LLM Systems across Temporal Segments"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.22304"
tags: ["StateKV", "多LLM通信", "KV注入"]
---

# Cross-Modal StateKV Injection for Communication in Multi-LLM Systems across Temporal Segments

提出在视觉token位置传输KV状态的提供者-承载者框架，替代文本通信，在MLVU与Video-MME上获得有限但任务相关的增益。

[阅读原文](https://arxiv.org/abs/2611.22304)

## 内容

arXiv:2611.22304v1 Announce Type: new
Abstract: Video understanding with multiple multimodal language models requires a communication interface that can transfer complementary visual observations. Text-based communication is interpretable, but introduces an intermediate generation stage and can omit information relevant to subsequent reasoning. We study Cross-Modal StateKV Injection, a provider--carrier framework that communicates through key--value (KV) states at visual-token positions. Provider models observe complementary video frames; their visual KV states are aligned and projected into the carrier representation space and integrated through gated residual updates. Injection preserves the carrier KV-cache sequence length, while retaining the additional computation required by the providers and the communication module. The reported experiments on MLVU and Video-MME compare carrier-only inference, text-based communication, and StateKV with two provider architectures. Results show modest, task-dependent accuracy gains and lower reported latency than the evaluated text-communication baseline, with some categories remaining unchanged or decreasing. Increasing provider-side frame coverage offers additional gains on selected tasks without extending the carrier cache. These findings motivate further study of visual KV communication under explicitly controlled observation and computation budgets.
