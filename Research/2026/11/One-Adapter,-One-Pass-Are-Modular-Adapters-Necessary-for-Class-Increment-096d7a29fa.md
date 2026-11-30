---
title: "One Adapter, One Pass: Are Modular Adapters Necessary for Class-Incremental Learning?"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 77
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36251"
tags: ["单适配器", "类增量学习", "漂移补偿"]
---

# One Adapter, One Pass: Are Modular Adapters Necessary for Class-Incremental Learning?

证明单适配器遗忘主要源于分类器过时，闭式漂移补偿后单适配器优于多适配器且能耗降低约11倍。

[阅读原文](https://arxiv.org/abs/2611.36251)

## 内容

arXiv:2611.36251v1 Announce Type: cross
Abstract: Pre-trained models ease class-incremental learning, in which new classes must be learned over time without forgetting previous ones, since a frozen backbone can be complemented with a lightweight adapter and an analytic classifier. However, if the adapter keeps learning, the statistics stored by the classifier become obsolete, and a growing trend instead isolates knowledge in additional adapters. In this work, we question whether multiple adapters are necessary. We show that a substantial part of the forgetting of a single adapter that keeps learning stems from classifier obsolescence rather than from a loss of representation quality. Once this obsolescence is corrected through closed-form drift compensation and feature distillation, a single adapter outperforms multi-adapter methods on all three benchmarks, with one forward pass instead of one per task and about 11x less energy consumption. Finally, a controlled study shows that isolating knowledge in separate adapters only helps when tasks are clearly distinct; otherwise, even ideal isolation suffers from classifier obsolescence, whereas a single adapter remains stable.
