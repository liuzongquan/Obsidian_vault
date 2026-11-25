---
title: "Making Evaluation Explicit Is Not Enough: Supervising the Evaluation Process in Generative Reward Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 79
published: "2026-11-25T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32161"
tags: ["STEP-GRM", "生成式奖励模型", "过程监督"]
---

# Making Evaluation Explicit Is Not Enough: Supervising the Evaluation Process in Generative Reward Models

为评分细则型生成式奖励模型增加细则构造与条目级监督，改善中间评估一致性与下游策略优化。

[阅读原文](https://arxiv.org/abs/2611.32161)

## 内容

arXiv:2611.32161v1 Announce Type: cross
Abstract: Generative reward models (GRMs) make language-model evaluation more explicit by generating critiques, rubrics, or intermediate analyses before predicting a final preference. However, explicit evaluation does not necessarily imply a reliable evaluation process: under outcome-only supervision, a model may reach the correct final preference while producing weak or unsupported intermediate judgments, turning the evaluation into a post-hoc rationalization. We introduce STEP-GRM, a framework that directly supervises the intermediate evaluation process of rubric-based GRMs. In addition to conventional preference supervision, STEP-GRM provides structural guidance for rubric construction and local supervision for criterion-level judgments, encouraging the model to learn not only the correct final preference but also a more reliable process for reaching it. Extensive experiments show that STEP-GRM achieves strong performance on standard reward-modeling benchmarks while improving the consistency and correctness of intermediate evaluations. Moreover, reward signals produced by STEP-GRM lead to better downstream policy optimization, demonstrating that more reliable evaluation processes can translate into practical gains beyond reward-model accuracy.
