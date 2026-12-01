---
title: "Success Rates Are Not Model Properties: Controlled Diagnostics for VLA Evaluation"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 84
published: "2026-12-01T13:00:00+08:00"
link: "https://arxiv.org/abs/2611.38676"
tags: ["VLA评测", "执行时域", "初始状态"]
---

# Success Rates Are Not Model Properties: Controlled Diagnostics for VLA Evaluation

研究VLA评测中初始状态、指令和执行时域对成功率的影响，发现可比性随设置变化并提出诊断流程。

[阅读原文](https://arxiv.org/abs/2611.38676)

## 内容

arXiv:2611.38676v1 Announce Type: cross
Abstract: Success rates on standard manipulation benchmarks are the primary evidence for comparing vision-language-action (VLA) models. But a success rate is not a model property: it is measured under conditions fixed by the benchmark or by the configuration distributed with the model. We show that three of these conditions, changed with the model fixed, move success by amounts that are large for some models and small for others. The three are (1) which initial states are tested, (2) what instruction the model receives, and (3) how many predicted actions it executes between observations (the execution horizon). (1) For initial states, X-VLA and $\pi\_{0.5}$ both succeed on about 98% of LIBERO-Object's standard initial states at the same execution horizon, but on 22.1% and 89.5% of placements outside these states on which a separate VLA model succeeds at a high rate. After task-specific fine-tuning of $\pi\_{0.5}$, success on the same placements falls by more than the standard score changes, for every recipe we tested. (2) For the instruction, removing the parameters that LIBERO-Plus appends to most instructions raises the success of the two SmolVLA models by up to 51.7 percentage points and changes that of the other eight models by at most 8.2 points. For these two models, the delivered text, not just the scene, drives success. (3) For execution, a horizon of ten instead of each model's default raises the standard score of five of the six models on LIBERO, while in SimplerEnv each tested configuration performs worst at its shortest horizon. Because models respond differently, these conditions move the margins between models and sometimes reverse which model scores higher, so a comparison made under one setting does not necessarily hold under another. We give an evaluation procedure that reports each model's response to these conditions and states when a comparison holds.
