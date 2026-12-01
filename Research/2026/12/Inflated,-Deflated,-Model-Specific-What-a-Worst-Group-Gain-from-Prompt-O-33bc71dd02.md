---
title: "Inflated, Deflated, Model-Specific: What a Worst-Group Gain from Prompt Optimization Measures"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.40858"
tags: ["提示优化", "最差组增益", "统计检验"]
---

# Inflated, Deflated, Model-Specific: What a Worst-Group Gain from Prompt Optimization Measures

用配对自助法分析提示优化的最差组增益，发现多个数据集上增益不显著或不可跨模型复现，给出七项检查。

[阅读原文](https://arxiv.org/abs/2611.40858)

## 内容

arXiv:2611.40858v1 Announce Type: new
Abstract: Prompt optimization for robustness across subgroups is often evaluated by the worst-group gain of the best prompt. This statistic selects both the best prompt and the lowest-scoring group from noisy estimates. We analyze what it measures on CivilComments, MultiNLI, and multilingual toxicity, comparing a seed prompt with optimizer-selected prompts and one-line strictness controls. We use a paired bootstrap to estimate the best gain expected by chance and track performance on the initially worst group separately. On CivilComments, the best of 36 prompts gains 1.9 percentage points, below the 2.7 points expected under the selection null. Prompts shift predictions, but no prompt significantly improves whole-test balanced accuracy. On multilingual toxicity, the initially worst language gains 6.1 points, while the worst-group gain is not significant because the minimum moves to another language. On MultiNLI, repartitioning the same examples into ten random groups reduces the number of significant gains from 17 to zero at a fixed test budget. None of four significant group-specific gains on Gemma 3 12B replicates on either of two alternative models, and all eight cross-model effect differences are significant. We provide seven checks for interpreting reported gains, six of which use only existing predictions.
