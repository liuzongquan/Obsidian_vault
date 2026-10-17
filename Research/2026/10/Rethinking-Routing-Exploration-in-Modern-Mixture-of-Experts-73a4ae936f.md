---
title: "Rethinking Routing Exploration in Modern Mixture-of-Experts"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22353"
tags: ["MirrorMoE", "MoE路由", "专家细分"]
---

# Rethinking Routing Exploration in Modern Mixture-of-Experts

指出共享专家与细粒度专家细分之间的探索困境，提出MirrorMoE以token自适应抑制专家缩小探索空间。

[阅读原文](https://arxiv.org/abs/2610.22353)

## 内容

arXiv:2610.22353v1 Announce Type: cross
Abstract: Mixture-of-experts (MoE) models have become an important approach for scaling model parameters. Modern MoE architectures increasingly combine two design choices: fine-grained expert segmentation and shared experts. The former increases expressiveness by enabling more expert combinations at a fixed activation ratio, and the latter introduces experts that are active for every token. We identify an exploration dilemma between these designs: shared experts can make routing less exploratory by reducing the variability of token representations. This conflicts with the greater need for exploration induced by fine-grained expert segmentation due to the combinatorially enlarged routing space. Consequently, the additional expressiveness offered by fine-grained segmentation may not be fully realized in practice. MirrorMoE is proposed to reconcile this exploration dilemma by shrinking the exploration space through token-adaptive suppression of unnecessary experts. MirrorMoE consistently improves performance across model scales.
