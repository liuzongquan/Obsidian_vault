---
title: "Object-Centric Learning for Part-Whole Hierarchies: Promises, Limitations, and Open Challenges"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40894"
tags: ["对象中心学习", "部件整体", "Slot Attention"]
---

# Object-Centric Learning for Part-Whole Hierarchies: Promises, Limitations, and Open Challenges

研究层次化Slot Attention对部件-整体建模的作用，发现收益依赖架构、任务和骨干。

[阅读原文](https://arxiv.org/abs/2611.40894)

## 内容

arXiv:2611.40894v1 Announce Type: new
Abstract: Object-centric (OC) learning aims to decompose visual scenes into reusable entity-like representations, making it a natural candidate for modeling part-whole structure. However, most OC methods produce a flat set of slots rather than an explicit hierarchy. We study this gap through two hierarchical Slot Attention variants: a top-down model that first forms object-level slots and then extracts finer slots within each object region, and a bottom-up model that first forms part-level slots and then groups them into object-level slots. We evaluate the resulting representations on captioning and visual question answering (VQA) tasks and observe that hierarchical slots can provide useful multi-level representations, with modest captioning gains and clearer VQA gains for the top-down model. However, hierarchy does not by itself provide a general advantage in downstream tasks, and its benefits depend on the architecture, representation level, task, and backbone. These models also show limited alignment with annotated parts and their parent relationships despite their downstream usefulness. We use these results as a case study to discuss the broader limitations of current OC learning for part-whole modeling.
