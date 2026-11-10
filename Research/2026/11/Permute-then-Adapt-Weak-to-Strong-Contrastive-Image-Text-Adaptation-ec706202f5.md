---
title: "Permute-then-Adapt: Weak-to-Strong Contrastive Image-Text Adaptation"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10714"
tags: ["PTA", "图文对齐", "对比学习"]
---

# Permute-then-Adapt: Weak-to-Strong Contrastive Image-Text Adaptation

提出PTA用弱模型置换参考校准辅助正样本，改进CLIP式图文对比适配。

[阅读原文](https://arxiv.org/abs/2611.10714)

## 内容

arXiv:2611.10714v1 Announce Type: new
Abstract: Image-text alignment models such as CLIP are typically trained with contrastive learning, where unpaired examples are treated as strict negatives. While this assumption introduces noise by penalising semantically related pairs, existing solutions often rely on heuristic similarity thresholds that lack statistical grounding and sensitivity to dataset-specific noise distributions. In this paper, we propose Permute-then-Adapt (PTA), a framework that leverages efficient weak models to identify missed positives while controlling Type-I error relative to a conditional permutation reference, up to calibration approximation error. Unlike standard distillation or arbitrary thresholding, PTA estimates a random-pairing reference distribution from the weak teacher's similarity scores and uses its upper tail, determined by $\alpha$, to select auxiliary positives. The calibrated positive set is then trained against by a single multi-positive contrastive objective: each anchor maximises the total probability mass it assigns to its positive set. Offline calibration with the weak model adds negligible training overhead. Experiments show gains over heuristic soft-label approaches in object recognition, cross-modal retrieval, and data efficiency. Project repository: https://github.com/JinhaoLee/Permute-then-Adapt.
