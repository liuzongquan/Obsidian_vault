---
title: "Equal Difficulty, Unequal Confidence: LLM Calibration and Abstention in African Languages"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.39022"
tags: ["非洲语言", "置信度校准", "弃答"]
---

# Equal Difficulty, Unequal Confidence: LLM Calibration and Abstention in African Languages

在16种非洲语言上研究LLM置信度，AfriMMLU上token概率AUROC仅0.60，而英语为0.82。

[阅读原文](https://arxiv.org/abs/2611.39022)

## 内容

arXiv:2611.39022v1 Announce Type: new
Abstract: Evaluations of large language models in African languages rarely test whether a model's confidence can guide deferral to a human, and cross-lingual confidence comparisons seldom adjust for question difficulty. We study three confidence signals from four model families (1.5-32B) on five multiple-choice benchmarks in 16 African languages and English. On AfriMMLU, token-probability confidence ranks answers far worse in African languages than in English, with an area under the ROC curve (AUROC) of 0.60 vs. 0.82. Restricting English to its hardest questions until accuracy matches almost removes this gap, because English confidence also ranks those questions poorly. At equal English difficulty most of the gap remains, but African accuracy is lower at almost every level, so this comparison cannot separate weaker confidence from questions that are harder for the model. On AfriMMLU, verbalised confidence, stated in words, is worse calibrated than token probability in African languages and not in English. A model held to its English error rate can answer only 7.6% (95% interval 5.1-10.4%) of African AfriMMLU questions, and recalibration that keeps the ranking does not raise it. We recommend that such comparisons report a difficulty-adjusted gap alongside the raw one and name the English questions and difficulty score used.
