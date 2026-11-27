---
title: "Architecture-Agnostic Feature Synergy for Universal Defense Against Heterogeneous Generative Threats"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 74
published: "2026-11-27T13:00:00+08:00"
link: "https://arxiv.org/abs/2603.14860"
tags: ["ATFS", "生成内容防护", "特征协同"]
---

# Architecture-Agnostic Feature Synergy for Universal Defense Against Heterogeneous Generative Threats

提出架构无关目标特征协同框架ATFS，统一异构生成模型的特征空间对齐，40次迭代内达到90%以上防护效果。

[阅读原文](https://arxiv.org/abs/2603.14860)

## 内容

arXiv:2603.14860v2 Announce Type: replace-cross
Abstract: Generative AI deployment poses unprecedented challenges to content safety and privacy. However, existing defense mechanisms are often tailored to specific architectures (e.g., Diffusion Models or GANs), creating fragile "defense silos" that fail against heterogeneous generative threats. This paper identifies a fundamental optimization barrier in naive pixel-space ensemble strategies: due to divergent objective functions, pixel-level gradients from heterogeneous generators become statistically orthogonal, causing destructive interference. To overcome this, we observe that despite disparate low-level mechanisms, high-level feature representations of generated content exhibit alignment across architectures. Based on this, we propose the Architecture-Agnostic Targeted Feature Synergy (ATFS) framework. By introducing a target guidance image, ATFS reformulates multi-model defense as a unified feature space alignment task, enabling intrinsic gradient alignment without complex rectification. Extensive experiments show ATFS achieves SOTA protection in heterogeneous scenarios (e.g., Diffusion+GAN). It converges rapidly, reaching over 90% performance within 40 iterations, and maintains strong attack potency even under tight perturbation budgets. The framework seamlessly extends to unseen architectures (e.g., VQ-VAE) by switching the feature extractor, and demonstrates robust resistance to JPEG compression and scaling. Being computationally efficient and lightweight, ATFS offers a viable pathway to dismantle defense silos and enable universal generative security. Code and models are open-sourced for reproducibility.
