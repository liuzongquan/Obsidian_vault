---
title: "OmniDecisionBench: Evaluating and Benchmarking the Multimodal Jev-Style System One Decision Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.28924"
tags: ["决策模型评测", "System One", "概率校准"]
---

# OmniDecisionBench: Evaluating and Benchmarking the Multimodal Jev-Style System One Decision Models

论文发布OmniDecisionBench，用45个数据集评测多模态System One决策模型的准确率与候选概率校准。

[阅读原文](https://arxiv.org/abs/2611.28924)

## 内容

arXiv:2611.28924v1 Announce Type: new
Abstract: Multimodal System One models answer visual tasks with typed decisions and native probabilities, yet no holistic evaluation compares them with general VLMs or maps either class's capability boundaries. We introduce OmniDecisionBench, a holistic benchmark of multimodal System One models. Its main evaluation assigns 45 datasets (192,975 records) to five capability families and twelve primary angles across four typed interfaces, scoring accuracy and candidate-probability calibration. A validation layer adds three single-factor diagnostics varying visual presentation, textual evidence sufficiency, and target dataset. Across three System One models and two general VLMs, three regularities emerge. First, strengths depend on angle and metric: System One models lead discrete tasks overall with lower ECE15 on most perception, reading, and reasoning angles (Jev 1.14: 80.14% accuracy, 4.50% ECE15), while general VLMs lead ordinal grading and outperform Jev 1.14 among the three models tested on direct Box grounding. Second, multi-image and abstract reasoning bound every model, where confidence rather than accuracy separates them. Third, reliability shifts with the input: rendering only options nearly triples Jev 1.14's selective risk at nearly flat mean signed bias, and donor risk cutoffs often exceed target risk across unseen datasets and task families. OmniDecisionBench thus maps which model class suits each angle and where reliability ends. The code and dataset will be available at https://github.com/Glax147/OmniDecisionBench.
