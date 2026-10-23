---
title: "Provably Contractive and High-Quality Denoisers for Convergent Restoration"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-10-23T12:00:00+08:00"
link: "https://arxiv.org/abs/2603.26168"
tags: ["收缩去噪器", "Lipschitz约束", "可证收敛"]
---

# Provably Contractive and High-Quality Denoisers for Convergent Restoration

构造全局Lipschitz常数小于1的可证收缩去噪网络，保证扰动不放大并为即插即用复原提供收敛性。

[阅读原文](https://arxiv.org/abs/2603.26168)

## 内容

arXiv:2603.26168v2 Announce Type: replace
Abstract: Image restoration, the recovery of clean images from degraded measurements, has applications in various domains like surveillance, defense, and medical imaging. While modern convolutional and attention-based networks achieve strong restoration quality, they typically lack explicit stability guarantees under small input perturbations. In this work, we develop provably contractive denoiser networks with global Lipschitz constant smaller than one. Our design composes proximal layers obtained from unfolding techniques, with Lipschitz-controlled convolutional refinements. By contractivity, the proposed denoiser guarantees that input perturbations of strength $\|\delta\|\leq \varepsilon$ induce at most $\varepsilon$ change at the output, whereas strong unconstrained baselines such as DnCNN and Restormer can exhibit larger deviations under the same perturbations. On image denoising, our model substantially improves over prior provably 1-Lipschitz / contractive baselines and narrows the gap to strong unconstrained denoisers. In addition, when used as a prior in Plug-and-Play restoration, the proposed denoiser yields provable convergence and strong empirical performance. Overall, our results show that strict Lipschitz control need not preclude practically competitive restoration quality, and suggest that stable, verifiable restoration models can be achieved without a severe loss in performance. Codes and pretrained models are available at https://github.com/SHUBHI1553/Contractive-Denoisers
