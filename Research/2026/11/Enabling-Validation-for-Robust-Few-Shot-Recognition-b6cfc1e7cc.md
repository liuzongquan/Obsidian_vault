---
title: "Enabling Validation for Robust Few-Shot Recognition"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 72
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2506.04713"
tags: ["VEST", "少样本识别", "多目标验证"]
---

# Enabling Validation for Robust Few-Shot Recognition

把少样本识别的模型选择建模为多目标优化，用检索数据在帕累托前沿选点，提出VEST在五个基准上优于现有方法。

[阅读原文](https://arxiv.org/abs/2506.04713)

## 内容

arXiv:2506.04713v5 Announce Type: replace
Abstract: A key challenge in Few-Shot Recognition (FSR) is the scarcity of labeled task-specific data for training. Contemporary methods mitigate this challenge by exploiting pretrained Vision-Language Models (VLMs) for their learned transferable features. Some recent ones augment the scarce data by retrieving relevant yet out-of-distribution (OOD) examples from external data sources. However, they largely overlook an equally fundamental challenge: the absence of validation data for model selection and hyperparameter tuning. As a result, the adapted VLMs overfit the few-shot training data and generalize poorly to OOD test data. We show that retrieved data provide a natural source of validation, but their direct use creates a fundamental paradox. Since the retrieved samples are inherently OOD w.r.t the few-shot ID training data, adapting a VLM to the ID data constantly degrades its performance on the retrieved data. Consequently, conventional validation relying on the accuracy of retrieved data favors no adaptation and prevents improved generalization. To resolve this dilemma, we formulate validation as a multi-objective optimization (MOO) problem between performance gains on the few-shot ID data and the performance preservation on the retrieved data. We introduce a simple yet effective validation strategy by choosing an operating point on the Pareto front of the MOO problem. This strategy enables hyperparameter tuning, which had been unrealistically done by using test data, thereby mitigating overfitting and improving generalization. We integrate it into a stage-wise finetuning pipeline, termed Validation-Enabled Stage-wise Tuning (VEST). Extensive experiments on five established benchmarks show that VEST consistently outperforms existing approaches on both ID and OOD test data.
