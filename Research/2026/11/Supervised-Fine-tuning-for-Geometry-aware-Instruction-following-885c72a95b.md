---
title: "Supervised Fine-tuning for Geometry-aware Instruction-following"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2510.26183"
tags: ["对比输入编码", "指令遵循", "SDM校准"]
---

# Supervised Fine-tuning for Geometry-aware Instruction-following

提出遮蔽错误生成的对比输入编码微调，提升指令遵循在高概率区的接受率。

[阅读原文](https://arxiv.org/abs/2510.26183)

## 内容

arXiv:2510.26183v2 Announce Type: replace
Abstract: We examine a contrastive input encoding scheme for supervised fine-tuning of language models (LMs) that masks the content of incorrect generations up to a classification control token. This small-scale study, using a variation of the classic word ordering diagnostic task, suggests this straightforward approach generally preserves the generation accuracy of supervised fine-tuning that uses only positive examples, while increasing the admission rate of generations in the calibrated high-probability region of a Similarity-Distance-Magnitude (SDM) estimator for binary classification of instruction-following. At the same time, we corroborate existing evidence that constructing a calibrated SDM estimator, which models the geometry of the feature-representation space, is not strictly dependent on specialized fine-tuning of the underlying LM's parameters.
