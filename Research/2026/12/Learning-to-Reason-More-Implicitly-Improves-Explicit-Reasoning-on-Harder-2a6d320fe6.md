---
title: "Learning to Reason More Implicitly Improves Explicit Reasoning on Harder Problems"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-12-02T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.01625"
tags: ["SeDo", "思维链", "隐式推理"]
---

# Learning to Reason More Implicitly Improves Explicit Reasoning on Harder Problems

提出步骤丢弃训练SeDo，在完整与残缺思维链上联合训练，提升模型对更难问题的隐式多步推理与外推。

[阅读原文](https://arxiv.org/abs/2612.01625)

## 内容

arXiv:2612.01625v1 Announce Type: cross
Abstract: Large language models (LLMs) trained on chain of thoughts (CoT) of simpler problems often struggle with harder problems that require extrapolating familiar reasoning steps to longer horizons. We analyze how Transformers use an increasingly longer CoT and identify two challenges: to predict the next step, a model needs to retrieve relevant results from earlier positions and infer omitted results needed for the current step. On harder problems, both become more challenging: longer CoTs make retrieval harder, and give models more opportunities to skip needed intermediate steps. We propose to address both challenges by training models to reason implicitly from incomplete CoTs. Concretely, we introduce step dropout (SeDo), which trains models on both complete CoTs and CoTs with randomly omitted steps. Complete CoTs teach models the individual reasoning steps, while incomplete CoTs encourage them to perform several of these steps in a single forward pass. As a result, SeDo trains models to infer omitted steps when needed and encourages them to retrieve existing earlier steps more accurately. Across five models and four tasks, SeDo makes implicit multi-step reasoning substantially easier to learn and improves generalization to harder problems. Our analyses show that SeDo indeed mitigates both challenges: given complete and correct CoT prefixes, SeDo models retrieve earlier intermediate results more accurately and predict later steps better; and when a needed intermediate result is absent, they compute it internally and then use it for later steps. Finally, we show that more implicit computation improves explicit reasoning beyond SeDo: in looped LLMs, more loops improve single-step accuracy within a CoT, even on calculations they solve perfectly in isolation with one loop.
