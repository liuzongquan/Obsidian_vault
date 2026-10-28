---
title: "HIDRA: Hierarchical Dual-Routing Attention for Replay-Free Lifelong Imitation Learning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36374"
tags: ["HIDRA", "终身模仿学习", "专家路由"]
---

# HIDRA: Hierarchical Dual-Routing Attention for Replay-Free Lifelong Imitation Learning

HIDRA用分层双路由注意力与几何正则，在无回放终身模仿学习中稳定专家选择。

[阅读原文](https://arxiv.org/abs/2610.36374)

## 内容

arXiv:2610.36374v1 Announce Type: cross
Abstract: Robotic agents operating in real-world environments must adapt continuously from a stream of multimodal demonstrations, often under constraints that preclude storing or revisiting past data. In this replay-free, single-pass lifelong imitation learning setting, sequential updates can progressively distort the representation space, making expert-based approaches particularly sensitive to routing interference, causing expert selection to degrade over time. We propose HIDRA, a structured routing framework that mitigates this issue through a hierarchical dual-attention mechanism, which decouples instruction-level expert retrieval from context-dependent refinement. To further stabilize routing under representation drift, HIDRA introduces a key-level geometric regularization that enforces both alignment within tasks and separation across tasks. The resulting approach enables reliable expert selection while supporting an expandable set of experts for continual adaptation. We evaluate HIDRA on several LIBERO benchmark suites, including more challenging variants with heterogeneous task sequences and paraphrased language instructions. Our approach consistently outperforms both replay-free and replay-based baselines, improving AUC and forward transfer while maintaining low forgetting, with stronger gains under high interference and language variation. The code is available at: https://github.com/yfqi/HIDRA.
