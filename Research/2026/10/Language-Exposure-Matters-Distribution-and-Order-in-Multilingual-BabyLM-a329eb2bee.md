---
title: "Language Exposure Matters: Distribution and Order in Multilingual BabyLM Pre-training"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 75
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.20102"
tags: ["多语言预训练", "BabyLM", "课程学习"]
---

# Language Exposure Matters: Distribution and Order in Multilingual BabyLM Pre-training

研究多语言BabyLM的语种暴露分布与顺序，发现混合训练优于课程训练，荷兰语主导配置表现最佳。

[阅读原文](https://arxiv.org/abs/2610.20102)

## 内容

arXiv:2610.20102v1 Announce Type: new
Abstract: We investigate two aspects of multilingual pre-training with limited data, namely how language exposure is distributed across English, Dutch, and Chinese, and how that exposure is ordered during training. In particular, we compare balanced multilingual exposure to language-dominant exposure, where one language is exposed with more training data than the others. We also compare mixed training, where multilingual training data is used throughout training, with curriculum training, where monolingual exposure of the dominant language is followed by balanced multilingual exposure. Our results show that multilingual BabyLM performance varies with both the amount and order of language exposure. Mixed training outperforms curriculum learning across all 15 matched configurations, indicating that simultaneous multilingual exposure is more effective than staged exposure in our setting. Several language-dominant mixed training configurations achieve higher scores than the balanced configuration, suggesting that a balanced distribution is not necessarily the highest-performing configuration in our setting. Interestingly, the Dutch-primary configurations achieve the best overall performance.
