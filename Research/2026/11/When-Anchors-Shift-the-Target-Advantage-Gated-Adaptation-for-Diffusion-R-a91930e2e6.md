---
title: "When Anchors Shift the Target: Advantage-Gated Adaptation for Diffusion Reinforcement Learning"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 83
published: "2026-11-18T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.23038"
tags: ["AGA", "扩散强化学习", "优势门控"]
---

# When Anchors Shift the Target: Advantage-Gated Adaptation for Diffusion Reinforcement Learning

论文提出AGA优势门控适配，解耦扩散强化学习中正负样本的移动锚点冲突，在组合生成与偏好对齐任务上改善奖励与质量权衡。

[阅读原文](https://arxiv.org/abs/2611.23038)

## 内容

arXiv:2611.23038v1 Announce Type: new
Abstract: Forward-process reinforcement learning adapts diffusion and flow-matching models by re-noising rewarded generations into regression targets. Because negative advantages induce concave updates with unbounded repulsive gradients, existing methods stabilize training using cached predictions from a moving policy copy, yet these anchors also alter what positive feedback teaches the model to fit. We formalize this conflict as anchor coupling: after separating frozen-reference regularizers, affine moving-anchor rules cannot eliminate negative curvature while preserving every positive regression target. We propose Advantage-Gated Adaptation (AGA) to decouple these roles. Positive samples retain standard target fitting, whose self-limiting update vanishes at the observed target independently of the moving anchor. Negative samples instead use the first-order tangent of the concave objective at the moving-policy prediction, preserving the local repulsion direction with a prediction-independent gradient. Within the quadratic-anchor family, these requirements uniquely determine the parameter-free gate $\omega(a)=\max(-a,0)$. Because the moving copy provides local linearization rather than retention, AGA assigns long-horizon behavior preservation to a frozen pretrained reference regularized at its operating classifier-free guidance scale, interpreted through an implicit-reward lens. Across compositional generation, text rendering, and preference alignment, our experiments show that displacing positive targets degrades visual quality and heightens sensitivity to policy-copy schedules, whereas AGA consistently improves the reward--quality trade-off.
