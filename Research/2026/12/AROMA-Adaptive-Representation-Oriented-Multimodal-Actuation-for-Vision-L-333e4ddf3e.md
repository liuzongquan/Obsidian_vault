---
title: "AROMA: Adaptive Representation-Oriented Multimodal Actuation for Vision-Language Model Control"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.15041"
tags: ["AROMA", "可解释控制", "视觉计数"]
---

# AROMA: Adaptive Representation-Oriented Multimodal Actuation for Vision-Language Model Control

论文提出AROMA框架把因果验证的VLM内部组件转为控制器，用于视觉计数纠错，在7,992道新问题上以0.8%编辑量提升4.3个百分点。

[阅读原文](https://arxiv.org/abs/2611.15041)

## 内容

arXiv:2611.15041v2 Announce Type: replace-cross
Abstract: Mechanistic interpretability can localize where a vision-language model (VLM) computes a behavior, but localization does not by itself yield control. We introduce AROMA (Adaptive Representation-Oriented Multimodal Actuation), a framework that turns a causally validated component of a frozen VLM into a controller, and use visual counting to identify and close three gaps between localization and useful control. Sensitivity is not energy: in a cross-attention head of Llama-3.2-11B-Vision-Instruct, four of 128 dimensions carry 89.8% of cardinality sensitivity but 9.5% of activation energy; a closed-form equal-norm calibration corrects the resulting under-actuation without gain search (+8.0 pp on newly generated data) and outperforms mean-difference and PCA directions at matched displacement. Local is not finite: first-order predictions are near-exact for small edits but not at scale; Minimal-Effort Actuation (MEA), which re-linearizes the target margin at every step, reaches 81% of ground-truth targets versus 15% for a fixed direction, makes the model generate the correct count on 80 of 112 errors, and replicates in a second architecture. Reachable is not useful: once targets are reachable, the target decides deployment utility. A ground-truth-free runner-up target under a selective gate improves the reference policy by 4.3 pp on the 630-question Stage-2 branch of a prespecified cohort of 7,992 new natural questions while editing 0.8% of inputs, and object-existence hallucination, the error the gate isolates, is already readable from the model's own numeral distribution.
