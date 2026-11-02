---
title: "Recycle only when you have to!"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2610.40665"
tags: ["AlphaFold3", "回收预算", "binder筛选"]
---

# Recycle only when you have to!

发现AlphaFold3类模型的置信度指标可在早期回收轮次从主干预测，用作筛选决策信号与幻觉设计目标以降低算力。

[阅读原文](https://arxiv.org/abs/2610.40665)

## 内容

arXiv:2610.40665v1 Announce Type: cross
Abstract: AlphaFold 3-like models (e.g., Boltz, Protenix, etc.) have pushed the frontier of protein binder design. This architecture is used both for the generation of binder candidates (e.g., by hallucination or converting these models into backbone or full atom generative models) as well as for the screening of these candidates for valid binders. In this paper, we start from the observation that AlphaFold 3's confidence metrics (ipSAE, ipTM) as well as structural consistency metrics can be predicted directly from the trunk even at early recycling. Because our proposed predictor is cheap, differentiable, and available at every cycle, it can be used in two distinct ways: as a decision signal to wisely spend the recycling budget for screening and as an objective for hallucination-based design. We show that both applications lead to increased performance at significantly reduced computational cost.
