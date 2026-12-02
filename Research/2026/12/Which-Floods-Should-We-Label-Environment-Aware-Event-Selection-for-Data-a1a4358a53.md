---
title: "Which Floods Should We Label? Environment-Aware Event Selection for Data-Efficient Flood Mapping"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 69
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.00052"
tags: ["洪水制图", "数据选择", "Sen1Floods11"]
---

# Which Floods Should We Label? Environment-Aware Event Selection for Data-Efficient Flood Mapping

在Sen1Floods11上研究标注事件选择，用可预先计算的环境描述子做核心集覆盖，紧预算下水量IoU提升0.047。

[阅读原文](https://arxiv.org/abs/2612.00052)

## 内容

arXiv:2612.00052v1 Announce Type: new
Abstract: Expert flood labels are commissioned one disaster at a time, so the choice of which events to annotate is an upstream data-curation decision. Using the 11 hand-labeled events of Sen1Floods11 with a fixed segmentation protocol and leave-one-event-out evaluation, we first measure a large cross-event transfer gap of 0.198 water IoU and show that most of the remaining variation is set by intrinsic target-event difficulty, which bounds what any selection rule can achieve. Within that bound, we represent each candidate event by environmental descriptors computable before annotation and select subsets by core-set coverage. At tight budgets this improves the cost-accuracy frontier: +0.047 water IoU over continental stratification, 10 of 11 held-out events improved (permutation p = 0.032). Training every possible two-event subset shows that this baseline is weak: it falls at the 17th percentile of all pairs, while our selection rules fall between the 50th and 63rd. In this pool our selection also matches the strongest accuracy baseline with 45% fewer labeled chips; because the rule never sees chip counts, this saving is a property of the pool rather than a guarantee. Under matched chip budgets the advantage stays positive but is unresolved at eleven events. Image-only SAR representations behave similarly, suggesting a broader lesson: represent candidate events before annotation, because geographic spread is a poor proxy for useful diversity.
