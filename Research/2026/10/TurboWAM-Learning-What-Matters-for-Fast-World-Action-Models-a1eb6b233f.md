---
title: "TurboWAM: Learning What Matters for Fast World Action Models"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-27T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.33941"
tags: ["TurboWAM", "世界动作模型", "机器人操作"]
---

# TurboWAM: Learning What Matters for Fast World Action Models

按动作去噪状态自适应融合世界模型各层表示并缓存，降低推理延迟，多个机器人操作基准保持成功率。

[阅读原文](https://arxiv.org/abs/2610.33941)

## 内容

arXiv:2610.33941v1 Announce Type: new
Abstract: World action models have demonstrated promising performance in robot policy learning, yet their high inference latency remains a critical bottleneck for real-world deployment. Recent approaches have sought to improve inference efficiency by reducing test-time future-frame imagination or accelerating action prediction. However, these methods often leverage representations from all video world model layers without explicitly considering their varying relevance to action prediction, leading to redundant computation and suboptimal representation utilization. In this work, we propose TurboWAM, a fast world action model that efficiently aggregates structured world representations conditioned on action predictions. Specifically, TurboWAM introduces a structured world representation aggregation module that adaptively fuses representations from different world model layers according to their relevance to the evolving action denoising state. Furthermore, TurboWAM employs a structured action supervision mechanism that adaptively modulates gradients from action supervision across different world model layers during backward propagation, facilitating world representation learning. During inference, by reducing the number of world model layers executed and caching relevant representations across action denoising steps, TurboWAM substantially reduces computational overhead. Extensive experiments on multiple robot manipulation benchmarks demonstrate that TurboWAM achieves low inference latency while maintaining competitive task success rates compared with state-of-the-art methods.
