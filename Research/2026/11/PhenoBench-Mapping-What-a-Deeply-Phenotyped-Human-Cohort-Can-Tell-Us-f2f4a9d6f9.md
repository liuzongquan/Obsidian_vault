---
title: "PhenoBench: Mapping What a Deeply Phenotyped Human Cohort Can Tell Us"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2609.06080"
tags: ["PhenoBench", "深度表型", "可执行基准"]
---

# PhenoBench: Mapping What a Deeply Phenotyped Human Cohort Can Tell Us

基于人类表型计划13000余名参与者，提出PhenoBench可执行基准，定义15领域90项临床任务并比较表格模型与14个语言模型。

[阅读原文](https://arxiv.org/abs/2609.06080)

## 内容

arXiv:2609.06080v3 Announce Type: replace-cross
Abstract: Deeply phenotyped cohorts combine clinical, imaging, molecular, and wearable observations across timescales from seconds to years, but heterogeneous analyses are not directly comparable. We present PhenoBench, an executable benchmark that turns deep-phenotyping measurements into explicit questions and controlled comparisons of information sources and predictive models. It is built around the Human Phenotype Project, with more than 13,000 participants at the initial visit. Each task fixes the target, eligibility, and timing. An evaluation Track specifies the allowed inputs, scored split, and metric. PhenoBench defines 90 clinically grounded tasks across 15 domains and 26 input modalities. Across 160 matched test-set regression comparisons spanning 52 tasks, six pretrained tabular models ranked above the evaluated task-specific baselines, including XGBoost and CatBoost, under a fixed single-estimator protocol with bounded tuning. Giving each task equal weight, their mean advantage over ridge was 0.0103 $R^2$ (95% interval from resampling tasks with fitted results held fixed, 0.0071-0.0136). We also evaluated 14 language models on the validation split, collectively covering 40 task formulations spanning phenotype recovery, classification, follow-up forecasting, and participant ordering. Without cohort-specific fitting, language models made informative predictions on some tasks but showed task-specific capability gaps, shared failures of scale, and rarely surpassed task-specific ridge or logistic regression models fitted on the same input fields. PhenoBench provides a versioned, auditable evaluation system where new questions, measurements, and models can be added without redefining existing comparisons.
