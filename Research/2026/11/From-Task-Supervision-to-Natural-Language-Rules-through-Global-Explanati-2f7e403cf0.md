---
title: "From Task Supervision to Natural-Language Rules through Global Explanation Spaces"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 73
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.36973"
tags: ["解释空间", "客服对话", "规则生成"]
---

# From Task Supervision to Natural-Language Rules through Global Explanation Spaces

学习共享命名维度的全局解释空间刻画对话状态与回复属性，并将回归树路径转为条件规则指导生成。

[阅读原文](https://arxiv.org/abs/2611.36973)

## 内容

arXiv:2611.36973v1 Announce Type: new
Abstract: A customer-service reply depends on what the customer wants and what has already happened in the conversation. We learn global explanation spaces that describe dialogue states and response attributes using named dimensions shared across examples. Feedback from a supervised intent classifier guides revisions to the input dimensions. A mapping learned from demonstrated replies predicts which response attributes to emphasize given the dialogue state. On six ABCD customer-service intents, the revised features achieved a macro-F1 of 0.8615, compared with 0.6593 for TF-IDF. Inaseparatematch ing analysis, a nonlinear mapping improved mean reciprocal rank over ranking by a constant response profile. To guide generation, we approximated the original ridge mapping with a regression tree and translated its seven root-to-leaf paths into conditional rules. Under shared factual constraints, rule guided generation succeeded on 29 of 30 dialogues, compared with 28 for the basic prompt, as judged by roles of the same language model. This exploratory study shows how to use a learned relation ship between dialogue states and response priorities without running a separate feature extractor or numerical mapping for each reply.
