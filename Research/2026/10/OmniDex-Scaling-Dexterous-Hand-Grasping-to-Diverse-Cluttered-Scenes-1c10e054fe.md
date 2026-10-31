---
title: "OmniDex: Scaling Dexterous Hand Grasping to Diverse Cluttered Scenes"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.11194"
tags: ["OmniDex", "灵巧抓取", "杂乱场景"]
---

# OmniDex: Scaling Dexterous Hand Grasping to Diverse Cluttered Scenes

构建超260万杂乱场景抓取基准并提出OmniDex模型，提升灵巧手在多样场景中的抓取泛化。

[阅读原文](https://arxiv.org/abs/2610.11194)

## 内容

arXiv:2610.11194v2 Announce Type: replace-cross
Abstract: Dexterous grasping is the foundational primitive in embodied AI, demanding massive data to train robust models. As real-world data collection is expensive, simulation has become the mainstream paradigm. Yet, while cluttered scenes best reflect real-world applications, learning to grasp within them is bottlenecked by a critical scarcity of large-scale data. To resolve this, we curate high-quality 3D objects and supporting bases, proposing a scalable seed-and-filter strategy that bypasses sluggish scene-level optimization. This yields an unprecedented benchmark comprising over 2.6 million scenes and 0.4B scene-specific grasp ground truths, featuring diverse realistic layouts paired with rich semantic and geometric observations. Furthermore, we introduce the OmniDex model to overcome the grasp multimodality and last-millimeter precision errors plaguing current generative models. By coupling Soft Winner-Takes-All learning with human-inspired physical constraints during training, and utilizing physics-driven ranking, our approach achieves robust dexterous grasping without the latency of post-optimization. Experimental results show that OmniDex model achieves state-of-the-art performance and strong generalization across diverse scenes, views, and unseen objects.
