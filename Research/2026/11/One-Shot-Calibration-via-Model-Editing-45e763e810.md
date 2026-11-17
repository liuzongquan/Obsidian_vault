---
title: "One-Shot Calibration via Model Editing"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.20562"
tags: ["SoftEdit", "模型编辑", "不确定性校准"]
---

# One-Shot Calibration via Model Editing

提出SoftEdit，利用用户反馈中的不确定性做一次性校准式模型编辑，在多模型多数据集上达SOTA。

[阅读原文](https://arxiv.org/abs/2611.20562)

## 内容

arXiv:2611.20562v1 Announce Type: cross
Abstract: Model editing aims to correct errors in large, pretrained models by replacing model generations with user-provided responses. Existing editors assume a single target answer for each edit. However, many real tasks inherently entail uncertainty, resulting in multiple plausible answers with varying likelihoods in user feedback. Such feedback forms a target distribution to not only correct but also calibrate model generations. We therefore propose SoftEdit, the first model editor to leverage uncertainty in user responses and perform one-shot calibration during editing. To generalize calibration to unseen samples, SoftEdit uses co-plausibility relationships between answers while preserving real distributional shifts, balancing the new distributional generality-locality tradeoff. Across three language models, three vision-language models, and two large datasets, SoftEdit achieves state-of-the-art performance, ultimately showing that uncertainty in user responses enables generalizable calibration of pretrained models beyond single-answer corrections.
