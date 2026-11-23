---
title: "Efficient Natural Language to Temporal Logic Translation for Real-Time Physical AI"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 77
published: "2026-11-23T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.27489"
tags: ["LTL翻译", "时序逻辑", "端侧推理"]
---

# Efficient Natural Language to Temporal Logic Translation for Real-Time Physical AI

论文将自然语言到线性时序逻辑的翻译拆解为预定义问答，用System-One分类器实现，在三个基准上匹配或超过最佳本地LLM且能耗低一个数量级。

[阅读原文](https://arxiv.org/abs/2611.27489)

## 内容

arXiv:2611.27489v1 Announce Type: new
Abstract: Robots can be controlled to perform tasks with guaranteed correctness when the task instructions are stated in a formal language. Large language models (LLMs) have been widely used to allow users to provide such instructions in natural language (NL), by translating NL into formal language. When deploying such translators on a robot, however, we face limited computing and energy resources, while offloading computation or data to the cloud may be infeasible or undesirable. Yet an LLM is a general-purpose text generator, whereas a formula in a fixed formal language fragment follows a well-defined syntax. We therefore ask whether text generation is needed at all. For the formal language of linear temporal logic (LTL), we show that this translation can instead be broken down into answering a set of questions with pre-defined answers. We then construct a System-One model, a recent class of NL-based classifier, to provide such answers and enable us to translate a natural language instruction into an LTL instruction. On three benchmarks, our translator matches or exceeds the accuracy of the best local LLMs available, at up to one order of magnitude lower runtime and energy consumption. We show that it generalizes to unseen atomic propositions and temporal patterns.
