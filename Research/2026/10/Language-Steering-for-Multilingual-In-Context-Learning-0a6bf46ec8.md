---
title: "Language Steering for Multilingual In-Context Learning"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-10-15T12:00:00+08:00"
link: "https://arxiv.org/abs/2602.02326"
tags: ["语言向量", "多语言ICL", "激活干预"]
---

# Language Steering for Multilingual In-Context Learning

提出语言向量，用平行语料激活差均值在推理时偏移隐状态，在19种语言3个任务上提升英语少样本提示的跨语言表现。

[阅读原文](https://arxiv.org/abs/2602.02326)

## 内容

arXiv:2602.02326v3 Announce Type: replace
Abstract: If multilingual language model representations contain separable language-associated structure, then shifting between languages may require only simple activation-space interventions. To test this hypothesis, we study multilingual in-context learning (ICL) as a controlled setting: few-shot demonstrations are provided in English while the test query is in a target language, creating a clear cross-lingual transfer challenge. We propose language vectors, which are computed as mean activation differences between parallel source and target language examples at a particular layer and applied as inference-time offsets to the model's hidden states. Across three tasks spanning 19 languages and three models, our method improves over English few-shot prompting without any parameter updates. Beyond performance, the vectors encode interpretable linguistic structure: closely related languages form tight clusters, and vectors transfer effectively across tasks and languages, with closely related languages' vectors recovering more of the gain than distant ones. Together, these findings suggest that language occupies structured directions in multilingual activation space, and that inference-time interventions on English demonstrations can narrow the cross-lingual ICL gap.
