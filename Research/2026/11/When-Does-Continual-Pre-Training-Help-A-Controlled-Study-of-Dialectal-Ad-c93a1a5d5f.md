---
title: "When Does Continual Pre-Training Help? A Controlled Study of Dialectal Adaptation for Qu\\'ebec French"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 73
published: "2026-11-19T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.24699"
tags: ["持续预训练", "魁北克法语", "方言适配"]
---

# When Does Continual Pre-Training Help? A Controlled Study of Dialectal Adaptation for Qu\'ebec French

在九个LLM上做3千万token预算匹配的魁北克法语持续预训练对照研究，发现收益取决于基座既有能力与语料构成而非数据量。

[阅读原文](https://arxiv.org/abs/2611.24699)

## 内容

arXiv:2611.24699v1 Announce Type: cross
Abstract: Continual pre-training (CPT) is widely used to adapt pretrained language models to dialectal and non-standard language varieties, yet it remains unclear when this additional training is necessary, what drives its benefits, and whether aggregate evaluation scores adequately capture its effects. In this paper, we present a controlled study of CPT for Qu\'ebec French language understanding across nine LLMs spanning different families and scales. Using a budget-matched protocol of 30M tokens per experiment, our results show that the benefit of CPT depends strongly on the starting model's existing competence in the target variety. When CPT is beneficial, the improvements are driven more by corpus composition than by data volume, with literary text accounting for most of the gain. Paired Qu\'ebec and standard French evaluations further show that CPT primarily improves expression comprehension rather than grammatical competence, and that corpus register determines which regional expressions are acquired. These gains also involve capability-specific trade-offs, including declines in reading comprehension that aggregate scores can conceal. Overall, these findings show that CPT for dialectal adaptation should not be treated as a uniformly beneficial default. Instead, adaptation strategies should begin with a careful assessment of the base model's existing competence, accompanied by source-level data analysis and task-level evaluation.
