---
title: "MultiFair: Multimodal Balanced Fairness-Aware Medical Classification with Dual-Level Gradient Modulation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 71
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2510.07328"
tags: ["MultiFair", "多模态公平", "梯度调制"]
---

# MultiFair: Multimodal Balanced Fairness-Aware Medical Classification with Dual-Level Gradient Modulation

提出双层级梯度调制方法MultiFair，缓解模态间训练不均衡与人群间性能不公平。

[阅读原文](https://arxiv.org/abs/2510.07328)

## 内容

arXiv:2510.07328v3 Announce Type: replace-cross
Abstract: Medical decision systems increasingly rely on data from multiple sources to ensure reliable and unbiased diagnosis. However, existing multimodal learning models fail to achieve this goal because they often overlook two critical challenges. First, various data modalities may learn unevenly, thereby converging to a model biased towards certain modalities. Second, the model may emphasize learning on certain demographic groups causing unfair performances. The two aspects can influence each other, as different data modalities may favor respective groups during optimization, leading to both imbalanced and unfair multimodal learning. This paper proposes a novel approach called MultiFair for multimodal medical classification, which addresses these challenges with a dual-level gradient modulation process. MultiFair dynamically modulates training gradients regarding the optimization direction and magnitude at both data modality and group levels. We evaluate MultiFair on three real-world medical classification datasets with diverse demographic attributes,including multiclass classification and missing-modality settings. Experimental results demonstrate its effectiveness.
