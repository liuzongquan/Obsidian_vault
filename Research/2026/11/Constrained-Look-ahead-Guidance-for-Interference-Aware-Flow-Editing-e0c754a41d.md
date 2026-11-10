---
title: "Constrained Look-ahead Guidance for Interference-Aware Flow Editing"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10751"
tags: ["流编辑", "扩散模型", "前瞻引导"]
---

# Constrained Look-ahead Guidance for Interference-Aware Flow Editing

提出无反转的流模型图像编辑框架，用一步前瞻评估编辑与保真奖励，缓解梯度干扰。

[阅读原文](https://arxiv.org/abs/2611.10751)

## 内容

arXiv:2611.10751v1 Announce Type: cross
Abstract: Diffusion and flow models enable powerful generative modeling, but controlled editing remains challenging due to the need to balance source fidelity and edit compliance along the generative trajectory. We propose a principled, inversion-free framework for flow-based image editing from a trajectory centric perspective. Rather than relying on inversion or heuristic guidance, we introduce a one-step look-ahead mechanism that evaluates the effect of candidate updates on both edit and fidelity rewards estimated via denoising, and adjusts the current update based on this evaluation. At each step, our method applies reward-driven corrections guided by the look-ahead evaluation under an explicit fidelity constraint, resulting in stable and coherent trajectory evolution. This look-ahead design mitigates gradient interference between edit and fidelity objectives by anticipating their interaction in future states, leading to improved trade-offs. Experiments demonstrate that the proposed approach achieves stronger semantic edits while better preserving source content compared to existing strong baselines.
