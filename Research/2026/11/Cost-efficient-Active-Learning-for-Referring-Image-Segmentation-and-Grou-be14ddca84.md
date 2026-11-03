---
title: "Cost-efficient Active Learning for Referring Image Segmentation and Grounding"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2608.30621"
tags: ["主动学习", "指代分割", "标注效率"]
---

# Cost-efficient Active Learning for Referring Image Segmentation and Grounding

在无文本条件下为指代图像分割设计主动学习，用区域歧义采集函数优先选视觉歧义样本，标注快1.6倍。

[阅读原文](https://arxiv.org/abs/2608.30621)

## 内容

arXiv:2608.30621v3 Announce Type: replace-cross
Abstract: Collecting natural-language referring expressions along with region annotations, such as masks or boxes, is a major bottleneck in visual grounding (VG), as annotators must write descriptions that distinguish target regions from visually similar ones. We tackle this by formulating active learning (AL) for VG under the realistic setting where only raw images are available without accompanying text. Since ground-truth text is unavailable, sample selection must estimate which images contain ambiguous regions that would require discriminative referring expressions. To address this, we generate auxiliary region-text pairs using foundation models, and introduce Referred Region Ambiguity, a new acquisition function that measures whether the model's confidence collapses onto a single region or disperses across multiple candidates. It allows our method to prioritize images with strong cross-region competition, which are more informative due to their visual ambiguity. We also design a referring-expression annotation interface that helps annotators quickly focus on writing discriminative language with a few clicks. Experiments on RIS and REC benchmarks show that our AL framework consistently outperforms several AL baselines, while a user study shows up to 1.6X faster description labeling of ours.
