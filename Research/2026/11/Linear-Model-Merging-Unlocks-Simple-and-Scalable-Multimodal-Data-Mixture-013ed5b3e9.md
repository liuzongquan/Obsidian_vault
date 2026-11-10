---
title: "Linear Model Merging Unlocks Simple and Scalable Multimodal Data Mixture Optimization"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2602.04937"
tags: ["模型合并", "数据混合", "多模态SFT"]
---

# Linear Model Merging Unlocks Simple and Scalable Multimodal Data Mixture Optimization

用领域专家模型参数插值作为代理，估计多模态SFT数据混合效果，14个基准验证近最优。

[阅读原文](https://arxiv.org/abs/2602.04937)

## 内容

arXiv:2602.04937v2 Announce Type: replace-cross
Abstract: Selecting the best data mixture is critical for successful Supervised Fine-Tuning (SFT) of Multimodal Large Language Models. However, determining the optimal mixture weights across multiple domain-specific datasets remains a significant bottleneck due to the combinatorial search space and the high cost associated with even a single training run. This is the so-called Data Mixture Optimization (DMO) problem. On the other hand, model merging unifies domain-specific experts through parameter interpolation. This strategy is efficient, as it requires only a single training run per domain, yet it often leads to suboptimal models. In this work, we take the best of both worlds, studying model merging as an efficient strategy for estimating the performance of different data mixtures. We train domain-specific multimodal experts and evaluate their weighted parameter-space combinations to estimate the efficacy of corresponding data mixtures. We conduct extensive experiments on 14 multimodal benchmarks, and empirically demonstrate that the merged proxy models consistently select near-optimal mixtures. This decouples the search for optimal mixtures from the resource-intensive training process, thereby providing a scalable and efficient strategy for navigating the complex landscape of mixture weights. Code is publicly available at https://github.com/BerasiDavide/mLLMs\_merging\_4\_DMO.
