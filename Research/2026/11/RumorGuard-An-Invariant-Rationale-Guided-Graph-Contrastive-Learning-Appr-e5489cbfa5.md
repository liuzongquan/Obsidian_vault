---
title: "RumorGuard: An Invariant Rationale Guided Graph Contrastive Learning Approach for Robust Rumor Detection"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37126"
tags: ["RumorGuard", "谣言检测", "图对比学习"]
---

# RumorGuard: An Invariant Rationale Guided Graph Contrastive Learning Approach for Robust Rumor Detection

提出基于理由不变性生成器的图对比学习谣言检测框架RumorGuard，在五个基准上优于现有方法。

[阅读原文](https://arxiv.org/abs/2611.37126)

## 内容

arXiv:2611.37126v1 Announce Type: new
Abstract: Graph contrastive learning (GCL) has achieved strong performance in rumor detection by leveraging graph augmentation. Existing view-generation strategies generally fall into two categories: random augmentation, which risks distorting critical semantic information, and knowledge-guided augmentation, which may introduce inductive biases that degrade model performance. To address these limitations, we propose RumorGuard, a rumor detection framework grounded in the principles of rationale sufficiency and independence. Specifically, RumorGuard employs a rationale-invariant generator to identify salient nodes within rumor propagation graphs and construct rationale-aware augmented views for contrastive learning. This design effectively produces high-quality positive and negative pairs, facilitating more discriminative representation learning. By focusing on informative nodes while filtering out structural and semantic noise, RumorGuard improves detection accuracy while enhancing interpretability. Extensive experiments on five public benchmark datasets demonstrate that RumorGuard consistently outperforms state-of-the-art baselines. Additionally, early detection experiments demonstrate RumorGuard's effectiveness as comments accumulate, while a qualitative case study illustrates how the learned node scores highlight informative replies.
