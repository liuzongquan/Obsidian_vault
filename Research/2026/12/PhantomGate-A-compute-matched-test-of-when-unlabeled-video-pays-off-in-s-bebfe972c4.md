---
title: "PhantomGate: A compute-matched test of when unlabeled video pays off in surgical instrument segmentation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01739"
tags: ["PhantomGate", "半监督自训练", "器械分割"]
---

# PhantomGate: A compute-matched test of when unlabeled video pays off in surgical instrument segmentation

用算力匹配对照揭示手术器械分割半监督的虚假增益，并提出是否部署学生的决策规则PhantomGate。

[阅读原文](https://arxiv.org/abs/2612.01739)

## 内容

arXiv:2612.01739v1 Announce Type: cross
Abstract: Instrument segmentation models, central to computer-assisted surgery, are trained on pixel-level masks drawn by experts. Self-training alleviates this burden by pseudo-labeling video with a teacher trained on these masks and training a student on the enlarged dataset. Such pipelines are typically judged against the teacher, a comparison that grants the student far more training. On the EndoVis-2018 clasper, longer training alone accounts for 71% of one student's advantage, which we call a phantom gain. We introduce the compute-matched control, a supervised model trained on the same masks for as long as teacher and student combined, and pair it with each student over ten seeds with a $\pm$0.02 tie margin in mask average precision (AP). With 150 expert masks, supervised training saturates, as doubling it changes AP by less than 0.01 on Robust-MIS and the clasper. A student given equal compute and 1,200 teacher-labeled frames gains 0.0444 AP on Robust-MIS and 0.0259 on the clasper over its control, and at least 0.0226 and 0.0235 over four stronger controls. A two-by-two design shows that longer training improves a student equivalent to its control more efficiently than new video. The Robust-MIS gains persist on new patients and an unseen surgery type in the official test release. Building on these findings, we introduce PhantomGate, a decision rule that tells a team whether to deploy, retry, keep the teacher or add seeds. With 50 expert masks, PhantomGate holds back a student that underperforms its control in every seed, which the teacher comparison misses.
