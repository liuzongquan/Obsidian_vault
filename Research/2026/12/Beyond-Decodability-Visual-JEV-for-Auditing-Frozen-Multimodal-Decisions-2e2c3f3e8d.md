---
title: "Beyond Decodability: Visual-JEV for Auditing Frozen Multimodal Decisions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.03252"
tags: ["Visual-JEV", "冻结模型审计", "视觉问答"]
---

# Beyond Decodability: Visual-JEV for Auditing Frozen Multimodal Decisions

论文提出Visual-JEV框架，将外部视觉表示注入冻结决策模型，在多个VQA基准上平均相对准确率提升40.31%、端到端延迟加速11.61倍。

[阅读原文](https://arxiv.org/abs/2612.03252)

## 内容

arXiv:2612.03252v1 Announce Type: cross
Abstract: Visual-JEV is a framework for transferring external visual representations into frozen decision models and auditing the resulting judgments. A trainable interface maps encoder features into the image slots of an Open-JEV receiver while preserving its backbone, LoRA, and candidate-scoring head. This design accommodates different visual encoders and produces candidate decisions without autoregressive answer decoding. To evaluate transferability, we combine complete-split benchmarks with fixed-weight spatial interventions, validation-controlled probes, and label-changing image pairs. Comparative experiments on multiple visual question-answering benchmarks demonstrate an average relative accuracy improvement of 40.31% across four encoders over their original models' outputs. On the full matched timing benchmark, Visual-JEV achieves an 11.61X speedup in mean end-to-end latency over explicit rationale generation. Controlled experiments further show that preserving spatial correspondence improves visual transfer, while successful decisions also depend on how the frozen receiver uses the transferred evidence. Our study provides an experimental basis for diagnosing transfer failures and evaluating visual interfaces for frozen decision models. Source code is available at https://github.com/staryzj/jev\_visual
