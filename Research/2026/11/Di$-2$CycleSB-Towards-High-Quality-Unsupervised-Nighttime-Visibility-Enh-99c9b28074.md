---
title: "Di$^2$CycleSB: Towards High-Quality Unsupervised Nighttime Visibility Enhancement via Schr\\\"odinger Bridge Transformer"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.29043"
tags: ["夜间增强", "薛定谔桥", "光效抑制"]
---

# Di$^2$CycleSB: Towards High-Quality Unsupervised Nighttime Visibility Enhancement via Schr\"odinger Bridge Transformer

提出动态积分图先验引导的循环薛定谔桥Transformer，无监督实现夜间光效抑制与能见度增强。

[阅读原文](https://arxiv.org/abs/2608.29043)

## 内容

arXiv:2608.29043v2 Announce Type: replace
Abstract: Light-effect contamination poses a significant challenge to nighttime visibility enhancement. Most methods suppress light effects by estimating and decomposing them through prior-driven regularization, yet they are often limited by hand-crafted priors and ill-posed nature of decomposition. This work proposes Di$^2$CycleSB, a unsupervised Cycle Schr\"odinger Bridge Transformer framework guided by dynamic integral image priors, for high-quality unsupervised nighttime visibility enhancement. Specifically, a novel light-effect estimator is introduced to parameterize Gaussian-like adaptive priors by aggregating dynamic integral image representations for non-uniform glow estimation. Then, we propose a prior-informed Generator that exploits light-effect representations to guide long-range dependency modeling within our specific Transformer blocks. We formulate light-effect suppression as a Schr\"odinger bridge problem and construct forward and backward bridges with cycle consistency constraints to achieve visually pleasing enhancement. Extensive experiments on real-world datasets demonstrate the remarkable effectiveness of our Di$^2$CycleSB in enhancing nighttime visibility. In particular, it achieves effective end-to-end light-effect suppression without any regularization constraints and image decomposition. The code and models are available at https://github.com/LHTcode/Di2CycleSB.
