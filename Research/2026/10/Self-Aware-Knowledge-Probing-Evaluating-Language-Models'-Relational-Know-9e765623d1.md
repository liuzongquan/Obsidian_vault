---
title: "Self-Aware Knowledge Probing: Evaluating Language Models' Relational Knowledge through Confidence Calibration"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-10-12T12:00:00+08:00"
link: "https://arxiv.org/abs/2601.18901"
tags: ["知识探测", "置信度校准", "关系知识"]
---

# Self-Aware Knowledge Probing: Evaluating Language Models' Relational Knowledge through Confidence Calibration

建立闭合答案集下关系知识校准评测框架，分析21个因果与8个掩码LM，发现多数模型过度自信。

[阅读原文](https://arxiv.org/abs/2601.18901)

## 内容

arXiv:2601.18901v2 Announce Type: replace
Abstract: Knowledge probing quantifies how much relational knowledge a language model (LM) has acquired during pre-training. Existing knowledge probes evaluate model capabilities through metrics like prediction accuracy and precision. Such evaluations fail to account for the model's reliability, reflected in the calibration of its confidence scores. In this paper, we establish an empirical framework to evaluate the calibration of relational knowledge in a closed answer-set setting. We cover three modalities of model confidence: (1) intrinsic confidence, (2) paraphrase consistency and (3) linguistic confidence. Our extensive analysis of 21 causal and 8 masked language models reveals that most models, but especially those pre-trained with the masking objective, are overconfident. The best-calibrated scores come from confidence estimates that account for inconsistencies due to statement rephrasing. Moreover, calibration improves when increasing the number of answer options.
