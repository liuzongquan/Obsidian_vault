---
title: "Do the Numbers Match the Plot? Statistical-Visual Verification for Automated Exploratory Data Analysis"
source: "arXiv Papers(cs.CV)"
category: "Research"
score: 76
published: "2026-11-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.00004"
tags: ["EDAgent", "VisPlan", "自动化EDA"]
---

# Do the Numbers Match the Plot? Statistical-Visual Verification for Automated Exploratory Data Analysis

EDAgent在报告合成前做统计-视觉交叉验证，VisPlan 8B模型提升图表规划与整体评分。

[阅读原文](https://arxiv.org/abs/2611.00004)

## 内容

arXiv:2611.00004v1 Announce Type: cross
Abstract: Automated exploratory data analysis (EDA) systems can execute statistics correctly while producing misleading interpretations. For example, correlations may be driven by influential observations, and mean differences may arise from skewness, overlap, or sparse subgroups rather than broad distributional shifts. We present EDAgent, a sequential framework that performs targeted visual verification before report synthesis. For each finding, the system records the statistical result, generates a visualization request identifying relevant distributional features, creates the corresponding chart, and uses the observed pattern to retain, qualify, or reconsider the interpretation. We call this process statistical-visual verification. EDAgent includes VisPlan, an 8B-parameter model that converts visualization rationales into detailed chart plans. We evaluate 87 end-to-end reports on EDA-Bench using a six-dimension rubric and GPT-5.1 multimodal evaluation. Maximum-score proportions reached 87.4% for factuality and visual consistency, 93.1% for statistical-visual cross-validation, and 96.6% for analytical narrative. On 166 open-ended VisEval tasks, VisPlan improved the mean overall score from 4.55 (Qwen3-8B) to 4.62, with the largest gain in aesthetics. These descriptive results indicate that visual verification can make automated EDA reports more transparent about how statistical findings relate to underlying data structure.
