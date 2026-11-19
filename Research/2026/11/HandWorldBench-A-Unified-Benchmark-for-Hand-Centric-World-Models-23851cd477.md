---
title: "HandWorldBench: A Unified Benchmark for Hand-Centric World Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 81
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24731"
tags: ["HandWorldBench", "手物交互", "世界模型"]
---

# HandWorldBench: A Unified Benchmark for Hand-Centric World Models

提出HandWorldBench从六维度评估人手与灵巧手世界模型，基于500个片段测试11个模型，揭示手姿控制与物体状态演化不一致。

[阅读原文](https://arxiv.org/abs/2611.24731)

## 内容

arXiv:2611.24731v1 Announce Type: new
Abstract: Recent advances in world models are opening new possibilities for fine-grained embodied tasks, with hand-object interaction offering a particularly demanding setting. Modeling these interactions involves capturing how hand actions change objects and how the resulting states persist over time. Yet systematic evaluation tailored to these hand-centric capabilities remains underdeveloped. To address this gap, we introduce HandWorldBench, a unified benchmark that systematically evaluates hand-centric world models across human hands, simulated dexterous hands, and real dexterous hands along six dimensions: visual quality, hand fidelity, appearance consistency, instruction following, physical consistency, and temporal coherence. To construct the benchmark, we develop a data curation pipeline that extracts hand-object interaction clips and screens them for quality, yielding 20,500 high-quality egocentric clips from over 600 hours of footage. We then manually select 500 clips covering seven task families for evaluation. Benchmarking eleven models under a unified protocol reveals that stronger hand-pose control does not consistently translate into coherent object-state evolution and persistence or robust cross-embodiment performance, with several specialized hand-control models underperforming general-purpose text/image-to-video generators on dexterous-hand tasks.
