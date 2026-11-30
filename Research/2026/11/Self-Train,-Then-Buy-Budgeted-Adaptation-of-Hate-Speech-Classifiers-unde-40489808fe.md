---
title: "Self-Train, Then Buy: Budgeted Adaptation of Hate-Speech Classifiers under Cross-Dataset Shift"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37244"
tags: ["仇恨言论检测", "伪标签", "域适应"]
---

# Self-Train, Then Buy: Budgeted Adaptation of Hate-Speech Classifiers under Cross-Dataset Shift

研究LLM伪标签与人工标注结合用于跨数据集仇恨言论适应，混合方案2000标签下平均目标AUC达0.914。

[阅读原文](https://arxiv.org/abs/2611.37244)

## 内容

arXiv:2611.37244v1 Announce Type: new
Abstract: Hate-speech classifiers often perform poorly under cross-dataset shift. Domain adaptation typically relies on costly human annotation of target examples. We ask when human annotation adds value beyond pseudo-labels from large language models (LLMs) and how to combine the two sources of supervision. We consider six cross-dataset adaptation scenarios: transfers among Davidson, HatEval, and HateXplain, with each dataset serving in turn as source and target. In each scenario, a BERT classifier is trained on the source dataset and adapted to the target dataset using LLM-generated labels, human annotations, or both. Fine-tuning the source-trained BERT on LLaMA-3's high-confidence predicted labels raises the mean target ROC AUC from 0.672 to 0.861. We evaluate hybrid adaptation procedures that first adapt BERT using LLM-based supervision and then incorporate batches of human-labeled target examples selected randomly, according to BERT or LLaMA uncertainty, or according to BERT-LLaMA disagreement. The best hybrid arm per transfer achieves 0.914 mean target AUC at 2,000 labels. Across transfers, a hybrid arm first surpasses the strongest zero-human-label policy after 200-800 labels. Our results suggest that under strong LLM supervision, effective adaptation depends more on combining LLM- and human-generated labels than on the particular acquisition strategy, especially at small budgets.
