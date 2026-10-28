---
title: "Self-Keyed In-Parameter Memorization for External Memory-Free Dialogue Recall in Frozen Language Models"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 81
published: "2026-10-28T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.36948"
tags: ["SKIM", "参数记忆", "对话召回"]
---

# Self-Keyed In-Parameter Memorization for External Memory-Free Dialogue Recall in Frozen Language Models

提出SKIM让冻结语言模型为每轮对话自生成问题并写入参数作为检索键，无需外部存储即可从参数中召回对话内容。

[阅读原文](https://arxiv.org/abs/2610.36948)

## 内容

arXiv:2610.36948v1 Announce Type: cross
Abstract: A large language model maintains conversational content in an external storage that is outside the model and grows as the dialogue continues. This work assumes an environment where a language model has no external memory and no prior knowledge of the future question or its answer. The motivation is to research whether a dialogue can be stored in the model parameters and later answer a question about it. This work proposes self-keyed in-parameter memorization (SKIM), a closed-form method in which the model generates its own questions about each dialogue turn and writes those questions into its parameters as the keys that later retrieve the turn's content. Generating many varied questions for each turn allows a later user question to match one even when phrased differently, and its answer is recalled from the parameters alone. Evaluated on five language models, SKIM recalls most stored dialogue turns from later user questions, and it answers from the model parameters without any external storage.
