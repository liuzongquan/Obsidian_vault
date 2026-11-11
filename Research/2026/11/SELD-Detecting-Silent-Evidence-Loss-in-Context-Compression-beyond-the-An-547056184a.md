---
title: "SELD: Detecting Silent Evidence Loss in Context Compression beyond the Answer"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.12903"
tags: ["SELD", "上下文压缩", "证据丢失"]
---

# SELD: Detecting Silent Evidence Loss in Context Compression beyond the Answer

提出免训练检测器SELD，通过比较压缩前后未说出答案的偏好识别静默证据丢失，配对识别率83%。

[阅读原文](https://arxiv.org/abs/2611.12903)

## 内容

arXiv:2611.12903v1 Announce Type: cross
Abstract: Context compression is now routine for language models with long inputs, but a compressed context is useful only if it keeps the evidence for the answer. Existing checks compare the reader model's answer or its most likely words, and thus miss a frequent failure, silent evidence loss: key evidence is removed while the answer stays the same, leaving the answer unsupported and risky for other models that reuse the context. To address this challenge, we propose SELD (Silent Evidence Loss Detector), which needs no training and no labels. Its principle is that when evidence is lost, a reader model's preferences among the answers it leaves unsaid shift even if its answer does not, so comparing these preferences before and after compression reveals losses that answer checks cannot see. We also build SEL-Pairs, a benchmark of length-matched evidence and control deletions from three question-answering datasets. Quantitative and qualitative experiments with five reader models on it show that SELD consistently outperforms strong and recent baselines across compressors, compression rates and models, identifying the evidence-removing edit in 83% of matched pairs with unchanged answers, against 70% for the strongest baseline. These results show that evidence loss in compressed contexts can be detected even when the answer is unchanged.
