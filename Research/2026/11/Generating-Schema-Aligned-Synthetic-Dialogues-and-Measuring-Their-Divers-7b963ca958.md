---
title: "Generating Schema-Aligned Synthetic Dialogues and Measuring Their Diversity"
source: "arXiv Papers(cs.CL)"
category: "Research"
score: 72
published: "2026-11-30T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.32631"
tags: ["合成对话", "多样性度量", "医疗对话"]
---

# Generating Schema-Aligned Synthetic Dialogues and Measuring Their Diversity

先采样模式合法记录再生成对话，用变化配置提升多样性，抽取模型字段准确率达64.8%。

[阅读原文](https://arxiv.org/abs/2611.32631)

## 内容

arXiv:2611.32631v2 Announce Type: replace
Abstract: Training or evaluating a model that turns a conversation into a structured record requires paired data, meaning a transcript together with the exact record it should be converted into. Such pairs are expensive to annotate, and in sensitive domains they are also difficult to obtain at all. We therefore build them in the opposite order by sampling a schema-valid record first, then writing a dialogue from it, and optionally synthesizing speech from the dialogue, so the label exists before the text and we need no annotation step. Naively prompting a language model for such dialogues yields small variations of a single conversation, so we add a sampled variation configuration, personas, and a topic plan that orders the fields of the record as explicit mechanisms for variation. We measure the variation that reaches the output through embedding space, where the embedding variance spreads over about two and a half times as many independent directions with our full configuration compared to without (participation ratio 23.3 against 9.2). Two corpora of medical dialogue give values of the same order, with sample size, text length and language being additional factors there. We also show the positive effect of our method in a downstream test, where an 8B extraction model reaches 64.8% field accuracy when fine-tuned on dialogues from our method, against 57.5% from naive generation. We release the generation library and the generated corpus of German clinical dialogues with aligned records.
