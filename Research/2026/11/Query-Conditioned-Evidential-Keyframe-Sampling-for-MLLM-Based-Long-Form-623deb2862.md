---
title: "Query-Conditioned Evidential Keyframe Sampling for MLLM-Based Long-Form Video Understanding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 82
published: "2026-11-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2604.01002"
tags: ["关键帧采样", "MLLM", "LVBench+10.1"]
---

# Query-Conditioned Evidential Keyframe Sampling for MLLM-Based Long-Form Video Understanding

提出查询条件化证据打分网络的长视频关键帧采样框架，32帧预算下LVBench提升10.1分。

[阅读原文](https://arxiv.org/abs/2604.01002)

## 内容

arXiv:2604.01002v2 Announce Type: replace-cross
Abstract: Multimodal Large Language Models (MLLMs) have shown strong performance on video question answering, but their application to long-form videos is constrained by limited context length and computational cost, making keyframe sampling essential. Existing approaches typically rely on semantic relevance or reinforcement learning, which either fail to capture evidential clues or suffer from inefficient combinatorial optimization. In this work, we propose an evidence-driven keyframe sampling framework motivated by an information-theoretic perspective. We consider maximizing the conditional mutual information between the selected frames and the answer given the query as an idealized objective, and use a modular singleton-gain surrogate to motivate a tractable frame-wise selection criterion. Guided by this motivation, we train a query-conditioned evidence scoring network using annotated answer-supporting segments. A contrastive objective encourages greater aggregate score mass on frames from evidence regions than on background frames, providing a practical evidence-based criterion beyond semantic similarity. Experiments on long-form video understanding benchmarks show that our method consistently outperforms prior sampling strategies under comparable frame budgets. With Qwen2.5-VL-7B under the same 32-frame budget, our method improves over uniform sampling by 10.1 points on LVBench and 4.4 points on the long-video subset of VideoMME.
