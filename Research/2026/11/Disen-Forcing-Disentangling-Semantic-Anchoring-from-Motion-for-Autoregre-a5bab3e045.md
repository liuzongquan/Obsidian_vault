---
title: "Disen-Forcing: Disentangling Semantic Anchoring from Motion for Autoregressive Video Diffusion"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.02822"
tags: ["Disen-Forcing", "自回归视频扩散", "运动解耦"]
---

# Disen-Forcing: Disentangling Semantic Anchoring from Motion for Autoregressive Video Diffusion

发现长程一致性由稀疏注意力头锚定，提出解耦上下文路由与运动解耦正则，兼顾一致性与动态性。

[阅读原文](https://arxiv.org/abs/2611.02822)

## 内容

arXiv:2611.02822v1 Announce Type: new
Abstract: Autoregressive video diffusion models (AR-VDMs) enable real-time, long-horizon video generation but degrade rapidly once the inference horizon outruns the training horizon, due to compounding exposure bias. To stabilize long rollouts, recent methods heuristically adopt frame sink, keeping initial frames as a persistent model context, inspired by attention sinks in LLMs. We revisit this design and find that the mechanism by which initial frames stabilize long-range consistency in AR-VDMs is not an LLM-style attention sink; instead, long-range consistency is anchored through a sparse subset of attention heads, while the majority of heads predominantly capture local temporal dynamics. This observation reveals an over-conditioning pathology in existing frame-sink strategies: by universally exposing every head to the pinned initial-frame context, the model becomes prone to collapsing motion toward the low-dynamic modes of the teacher during model distillation. We propose Disen-Forcing, a distillation-time plug-in for AR-VDMs that disentangles and reinforces this head specialization through disentangled context routing and motion-disentangling regularization. On long-horizon video generation benchmarks, Disen-Forcing simultaneously improves long-range consistency and motion dynamics of base AR-VDMs, a trade-off that sink-based methods fail to balance.
