---
title: "TrajLift: Lifting Memory Recall Trajectories with Latency-Modulated Heat Diffusion"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12197"
tags: ["TrajLift", "记忆检索", "阿尔茨海默"]
---

# TrajLift: Lifting Memory Recall Trajectories with Latency-Modulated Heat Diffusion

提出谱框架TrajLift，用时延调制热扩散建模词语回忆轨迹以辅助阿尔茨海默诊断。

[阅读原文](https://arxiv.org/abs/2611.12197)

## 内容

arXiv:2611.12197v1 Announce Type: cross
Abstract: Verbal memory retrieval carries rich diagnostic information for Alzheimer's disease through the order, hesitation, and categorical organization of recalled words, yet computational modeling of this retrieval process remains largely unexplored. A key challenge is that timing and hierarchical structure are diagnostically entangled: the diagnostic meaning of retrieval timing depends on its hierarchical context. We propose TrajLift, a spectral framework that models verbal recall as timed trajectories on a hierarchical graph. Our central mechanism is latency-modulated heat diffusion on the semantic hierarchy, a unified operator that lifts each recalled word into a representation of both multi-scale hierarchical structure and continuous retrieval timing. Formal analysis shows that the resulting representation is first-order separable into structural and temporal components with spectral selectivity across hierarchical levels. On synthetic benchmarks requiring structure-time interaction, TrajLift stays near-perfect on deep hierarchies where all baselines fail. On real-world clinical data, we show that TrajLift outperforms diverse baselines by jointly modeling timing and semantic structure, with gains that grow as retrieval timing becomes more informative.
