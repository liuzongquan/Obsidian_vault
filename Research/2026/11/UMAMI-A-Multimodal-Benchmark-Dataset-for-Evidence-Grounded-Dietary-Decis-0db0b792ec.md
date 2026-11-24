---
title: "UMAMI: A Multimodal Benchmark Dataset for Evidence-Grounded Dietary Decisions"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 74
published: "2026-11-24T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.31068"
tags: ["UMAMI", "膳食决策", "多模态基准"]
---

# UMAMI: A Multimodal Benchmark Dataset for Evidence-Grounded Dietary Decisions

发布UMAMI多模态数据集与基准，将食物图像、营养档案与个人摄入记录关联，用于评估视觉营养问答、个性化推荐与替代建议三类任务。

[阅读原文](https://arxiv.org/abs/2611.31068)

## 内容

arXiv:2611.31068v1 Announce Type: cross
Abstract: Dietary decisions require identifying a food's nutrient content and considering individual dietary needs, but recognizing food from an image alone does not provide this information. Visually similar foods can have different nutrient profiles, so selecting the wrong food record can lead to incorrect decisions even when nutrient rules are applied correctly. Furthermore, satisfying nutrient constraints does not necessarily establish a food's relevance to a person's intake. Evaluating these challenges together requires connecting food images, nutrient records, and individual intake histories. To support this evaluation, we introduce UMAMI (Unified Multimodal Assessment of Meals and Intake), a multimodal dataset and benchmark linking independently collected food images with nutrient profiles and respondent health and intake records. Using this dataset, we construct three diagnostic tasks covering visual nutrient question answering, personalized food recommendation, and condition-aware food substitution. Paired instances and input controls examine how visual identity and respondent context affect decisions. Our experiments identify errors in both food-record selection and nutrient-rule application, while showing that higher rule compliance does not necessarily improve alignment with subsequent recorded intake. These findings highlight the need to evaluate how multimodal systems select and use structured evidence for dietary decisions. The dataset, code, and dashboard are available at https://umami-benchmark.github.io.
