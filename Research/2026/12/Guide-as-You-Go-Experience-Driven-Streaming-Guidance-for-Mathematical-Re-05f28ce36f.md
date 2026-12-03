---
title: "Guide as You Go: Experience-Driven Streaming Guidance for Mathematical Reasoning"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-12-03T13:00:00+08:00"
link: "https://arxiv.org/abs/2612.02997"
tags: ["E2SG", "流式引导", "数学推理"]
---

# Guide as You Go: Experience-Driven Streaming Guidance for Mathematical Reasoning

提出E2SG用历史纠错经验做流式引导，四个模型五个题集平均准确率由42.2%升至59.3%。

[阅读原文](https://arxiv.org/abs/2612.02997)

## 内容

arXiv:2612.02997v1 Announce Type: cross
Abstract: In multistep mathematical reasoning, each step builds on earlier ones. An early error can carry over to later steps and compound until the reasoning fails. An important question for reliable reasoning is how to use past corrections to recognize steps that are prone to error and decide when to prompt a model to check its work before it proceeds. We introduce E2SG (Experience to Streaming Guidance), a streaming guidance framework that draws on past solutions and corrections to identify common sources of error and ways to check and revise the reasoning. When the solver agent reaches a step that has caused problems in the past, the guidance agent can use the reasoning so far to prompt the solver to check that step before continuing. Once the answer is complete, the system verifies it, corrects it if needed, and uses the full record to update its experience library. The process requires no updates to model parameters. We evaluate four large language models on five mathematical problem sets, using each set both to accumulate experience and to evaluate performance. Average accuracy rises from 42.2% when the models solve the problems independently to 59.3% with the full E2SG framework. These results support the value of E2SG for mathematical problem solving and illustrate how models revise individual reasoning steps in response to guidance.
