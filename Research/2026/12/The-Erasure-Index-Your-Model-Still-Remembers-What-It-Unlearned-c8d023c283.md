---
title: "The Erasure Index: Your Model Still Remembers What It Unlearned"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-12-04T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.05870"
tags: ["Erasure Index", "机器遗忘", "重学习成本"]
---

# The Erasure Index: Your Model Still Remembers What It Unlearned

提出用重学习成本区分遗忘与隐藏的Erasure Index，审计发现事实多是被隐藏而非删除。

[阅读原文](https://arxiv.org/abs/2612.05870)

## 内容

arXiv:2612.05870v1 Announce Type: new
Abstract: Unlearning benchmarks check whether a model stops producing target facts, which cannot separate removed from hidden knowledge. We show that the cost of relearning can tell them apart. The Erasure Index (EI) divides the steps to relearn forgotten facts by the steps the model needed before unlearning to learn invented facts. We audit three model families (4B to 8B), six methods and three factual question-answering benchmarks, after fine-tuning each model to answer the forget and retain facts. Where this can be settled, facts are hidden, not removed. On TOFU, checkpoints that forget cleanly relearn facts in 16-31% of the steps a model trained without them needs. Training on half the forgotten facts restores some of the other half, and repeating the question lifts one checkpoint's forget recall from 0.08 to 0.78. Of the 24 configurations that forget cleanly at every seed, 15 relearn faster than a small invented set is learned, at all seeds. The others relearn more slowly at some or all seeds, but none shows removal: their cost comes with factors such as instability under data shuffling or a diverging optimizer. On RWKU, all four single-seed results that look like erasure come with broken generation, so high relearning cost alone does not show erasure.
