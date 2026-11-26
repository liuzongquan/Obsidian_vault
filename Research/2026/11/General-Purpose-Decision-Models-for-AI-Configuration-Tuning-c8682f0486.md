---
title: "General-Purpose Decision Models for AI Configuration Tuning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 76
published: "2026-11-26T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.33190"
tags: ["AI配置调优", "决策模型", "Jev"]
---

# General-Purpose Decision Models for AI Configuration Tuning

在八个AI调优任务上对比通用决策模型Jev与传统方法，发现常规优化器在六项中排名第一，Jev仅在区域引导上有收益。

[阅读原文](https://arxiv.org/abs/2611.33190)

## 内容

arXiv:2611.33190v1 Announce Type: new
Abstract: AI configuration tuning searches for settings that improve the performance of AI systems under a limited budget. Existing tuners use different sampling and search policies, making the choice of decision strategy central to both tuning quality and cost. We investigate whether general-purpose decision models can guide tuning, using Jev as a deployed representative that returns structured choices and numeric scores across diverse tasks. To assess where it helps, we compare its use as an optimizer, performance predictor, and region guider against conventional methods and a large language model (LLM) on eight AI tuning tasks. Conventional optimizers attain rank 1 in six of eight comparisons. Similarly, established predictors outperform Jev in seven. Through region guidance, however, it finds configurations with lower perplexity than those selected by the native tuner, offering a quality gain when additional decision time and API fees are acceptable. These findings yield actionable recommendations on selecting the decision role, retaining conventional predictors, and balancing tuning quality against cost.
