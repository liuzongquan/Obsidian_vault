---
title: "Looped-WAM: Efficient Robotic Manipulation via Looped World Action Modeling"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36219"
tags: ["Looped-WAM", "世界动作模型", "循环Transformer"]
---

# Looped-WAM: Efficient Robotic Manipulation via Looped World Action Modeling

提出Looped-WAM，用循环Transformer共享块参数降低世界动作模型计算开销。

[阅读原文](https://arxiv.org/abs/2611.36219)

## 内容

arXiv:2611.36219v1 Announce Type: cross
Abstract: World Action Models (WAMs) have attracted increasing attention for their ability to jointly model robot actions and their visual consequences. However, their substantial computational and memory demands hinder efficient deployment. Existing acceleration strategies primarily focus on step distillation, feature reuse, and token pruning, with less attention to the parameter efficiency of the underlying architecture. In this paper, we propose Looped-WAM, a parameter-efficient WAM built on a looped Transformer architecture that shares block parameters across recurrent iterations. Looped-WAM matches the performance of larger models with fewer parameters and a smaller memory footprint, while allowing test-time computation to be adjusted through recurrent depth. We further observe that recurrent refinement reduces the number of robot execution steps required for task completion. We introduce an adaptive computation mechanism that varies recurrent depth during inference to further reduce execution steps while maintaining task success rates. Extensive evaluations on the LIBERO-Plus and RoboTwin 2.0 simulation benchmarks, together with real-world manipulation experiments, demonstrate the effectiveness of Looped-WAM in balancing efficiency and manipulation performance. These results establish Looped-WAM as a new baseline for compact and compute-adaptive WAMs, providing a foundation for further exploration of recurrent architectures for robotic manipulation.
