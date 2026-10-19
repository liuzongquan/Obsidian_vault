---
title: "Controlling the Diversity-Quality Trade-Off of LLMs by Merging Models Before and After Alignment"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-10-19T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22999"
tags: ["模型合并", "多样性-质量", "对齐"]
---

# Controlling the Diversity-Quality Trade-Off of LLMs by Merging Models Before and After Alignment

论文提出深度感知FrankenMerging，无需训练调节模型多样性-质量权衡。

[阅读原文](https://arxiv.org/abs/2610.22999)

## 内容

arXiv:2610.22999v1 Announce Type: new
Abstract: Alignment is known to change the output characteristics of large language models (LLMs). Base models tend to generate more diverse outputs, whereas aligned models tend to produce higher-quality outputs. The appropriate balance between the two depends on the task. Existing methods either require costly fine-tuning or, like temperature sampling, mainly improve lexical diversity rather than semantic diversity. We introduce a depth-aware FrankenMerging approach for controlling the diversity--quality trade-off between an aligned model and its base model without additional training. This approach combines the lower layers of an aligned model with the higher layers of its base model based on the hypothesis that lexical diversity is more closely associated with lower layers and semantic diversity with higher layers. Experiments showed that varying the number of layers taken from each model adjusts both diversity and quality. In most cases, the merged models exhibited higher semantic diversity than the aligned model, and at some split positions, they showed higher lexical diversity than both original models. They also demonstrated a better diversity--quality trade-off than temperature sampling in most settings. A supporting ablation, in which we reversed the merging order, yielded results largely consistent with the hypothesis.
