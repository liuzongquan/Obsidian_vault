---
title: "One Sequence Is Enough: Fingerprinting Language Models from Fixed-Length Integer Sequences"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 76
published: "2026-11-11T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.14010"
tags: ["NumPrint", "模型指纹", "整数序列"]
---

# One Sequence Is Enough: Fingerprinting Language Models from Fixed-Length Integer Sequences

提出NumPrint基准与SMCT模型，用单条定长整数序列识别51个模型，闭集准确率92.72%。

[阅读原文](https://arxiv.org/abs/2611.14010)

## 内容

arXiv:2611.14010v1 Announce Type: new
Abstract: Users of model APIs and third-party platforms often rely on the declared model name to identify the model responding to their requests. However, the actual model may differ from the declared one, motivating identity verification based on observable outputs. Previous studies have shown that preferences in simple numerical-choice tasks can serve as model fingerprints. We investigate whether a single fixed-length integer sequence can combine multiple numerical observations to identify its source model. For this task, we introduce NumPrint, a benchmark of 5,036 answers from 51 models, collected using Chinese, Japanese, and English prompts that request 294 integers between 1 and 355 in one response. We propose the Shallow MLP and Causal Transformer (SMCT) to capture aggregate numerical preferences and behavioral patterns in generated sequences. In 51-class closed-set evaluation, SMCT achieves 92.72% accuracy from a single sequence, outperforming all methods compared in this study. Using two and four answers increases accuracy to 96.06% and 97.12%, respectively. These results show that a single integer sequence contains useful model fingerprints and that additional answers further improve identification.
