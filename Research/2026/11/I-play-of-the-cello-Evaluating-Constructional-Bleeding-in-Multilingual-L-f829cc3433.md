---
title: "I play of the cello: Evaluating Constructional Bleeding in Multilingual LLMs with CALQUE"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 79
published: "2026-11-10T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.10266"
tags: ["CALQUE", "跨语言迁移", "构式渗透"]
---

# I play of the cello: Evaluating Constructional Bleeding in Multilingual LLMs with CALQUE

构建CALQUE数据集评估多语言LLM的构式渗透，发现模型常偏好英语派生表达而非母语策略。

[阅读原文](https://arxiv.org/abs/2611.10266)

## 内容

arXiv:2611.10266v1 Announce Type: new
Abstract: Languages use different morphosyntactic strategies to express the same meaning. Speakers of multiple languages are able to apply strategies from one language to another, either by mistake or intentionally, to produce a literal translation, or calque. Considering that large language models (LLMs) have been shown to generalize crosslingually, despite being predominantly trained on English, we investigate whether they overgeneralize constructional strategies from English to other languages. To test this, we create a dataset of 5583 sentence pairs across seven languages, matching literal translations of strategies from English into other languages, and literal translations of the other languages' strategies into English. We then quantify constructional bleeding by measuring how often strategies from English are assigned a higher probability than native strategies. We find that models often fail to assign higher probabilities to native strategies and tend to prefer English-derived strategies even when evaluating sentences in other languages. Our findings highlight the limitations of the current English-dominant training paradigm.
