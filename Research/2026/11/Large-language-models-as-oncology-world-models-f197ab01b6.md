---
title: "Large language models as oncology world models"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-17T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.18994"
tags: ["肿瘤学世界模型", "临床状态空间", "LLM"]
---

# Large language models as oncology world models

系统评估LLM的肿瘤学“世界模型”，发现生成病例高度同质，并提出临床状态空间动态表示框架。

[阅读原文](https://arxiv.org/abs/2611.18994)

## 内容

arXiv:2611.18994v1 Announce Type: cross
Abstract: Large language models (LLMs) can synthesize cancer patient cases, but their internal representation of oncology, or world model, has not been explored systematically. By only specifying tumor type, we show that LLMs tend to generate similar patients per cancer, with on average 81.0% to 93.2% of a cancer's patients sharing the most frequent value of each baseline feature. By systematically varying patient features in 12 clinical scenarios, we show that they follow biomarker and treatment logic in 29 of 36 model-scenario assessments, against 1 of 12 when previous treatment or frailty matters. Continuing real patient trajectories, an LLM predicted 89.9% 12-month survival, and 79.2% with similar patients as examples, against 72.2% observed. To represent these trajectories, we developed the Clinical State Space, a dynamic representation framework that we also applied to real patients. Despite the limits we show, improved world models may support digital twins, which our framework can evaluate.
