---
title: "KwaiSQL: Preference-Optimized Selection for Enhanced Text-to-SQL Generation"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 80
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.37106"
tags: ["KwaiSQL", "Text-to-SQL", "偏好优化"]
---

# KwaiSQL: Preference-Optimized Selection for Enhanced Text-to-SQL Generation

让生成与选择共享同一模型，用偏好学习训练候选选择，BIRD Dev上生成pass@16从81.79%升至82.83%，执行准确率74.67%。

[阅读原文](https://arxiv.org/abs/2611.37106)

## 内容

arXiv:2611.37106v1 Announce Type: new
Abstract: Text-to-SQL systems increasingly combine candidate generation with query selection. When these two roles share a model, can learning to select better queries also improve generation? Both tasks require judging how faithfully SQL operations express a natural-language question, making candidate comparison a potential source of supervision for generation. We investigate this connection by training a shared model for SQL generation and selection. Starting from a tool-using generator trained with execution rewards, we apply preference learning to candidate selection and use the resulting checkpoint for both roles. We analyze how selection updates can benefit generation through shared parameters and evaluate the generated candidate pools before selection, using the same tools and sampling settings. On BIRD Dev, selection preference training raises generation-only pass@16 from 81.79% to 82.83%, increasing the coverage of questions with at least one correct candidate. The resulting model achieves 74.67% execution accuracy when used for both generation and selection. These findings show that learning to compare SQL candidates provides a training signal that improves candidate generation and raises the ceiling for final query selection.Our model is publicly available at https://huggingface.co/Kwai-AutoSQL/Kwai-AutoSQL-27B.
