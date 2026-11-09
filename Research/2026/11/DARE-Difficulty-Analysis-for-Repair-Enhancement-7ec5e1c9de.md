---
title: "DARE: Difficulty Analysis for Repair Enhancement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-09T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.05797"
tags: ["DARE", "代码修复", "难度预测"]
---

# DARE: Difficulty Analysis for Repair Enhancement

提出DARE用151个静态特征预测代码修复任务难度并匹配支持，使高难度任务修复成功率从54.7%升至79.6%。

[阅读原文](https://arxiv.org/abs/2611.05797)

## 内容

arXiv:2611.05797v2 Announce Type: replace-cross
Abstract: LLM-based coding agents are primarily evaluated by their solve rates. However, this metric does not reveal how difficult the solved tasks are or account for differences in task difficulty across benchmarks. Determining the difficulty of individual tasks by repeatedly running multiple agents is costly, while a predicted difficulty score alone provides limited guidance on what support an agent needs. To address these challenges, we propose DARE (Difficulty Analysis for Repair Enhancement), which integrates repair-task difficulty measurement, prediction, feature-group contribution analysis, and task-specific repair support. We define continuous task difficulty as the observed failure rate across multiple coding agents. The DARE difficulty model predicts this difficulty using 151 static features extracted from benchmark artifacts. The framework also analyzes the contributions of seven Repair-Task Feature Groups to identify the characteristics most salient to each task and uses this information to select task-specific agent support. We evaluate DARE on four benchmark partitions comprising 2,594 tasks. The difficulty model's aligned predictions achieve Spearman's $\rho$ = .476-.621 on held-out partitions, and the most salient Feature Groups vary across tasks and benchmarks. Furthermore, coding-agent experiments show that matching support to each task's salient Feature Group raises repair success from 54.7% to 79.6% on nine high-difficulty tasks. These findings demonstrate that difficulty prediction and interpretation can lead to practical improvements in automated program repair (APR), while also providing a basis for difficulty-stratified agent evaluation, cross-benchmark comparisons, and identifying areas of repair capability that warrant further improvement.
