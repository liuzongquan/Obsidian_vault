---
title: "Selection Is Not Learning: Choosing Model Futures"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 80
published: "2026-10-17T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.22029"
tags: ["HeirCommit", "自进化模型", "EvoHeir"]
---

# Selection Is Not Learning: Choosing Model Futures

指出自进化LLM的「选择即学习」偏差，提出用新题评估决定是否继承权重，EvoHeir数学均分较Agent0高5.3%。

[阅读原文](https://arxiv.org/abs/2610.22029)

## 内容

arXiv:2610.22029v1 Announce Type: cross
Abstract: Self-evolving language models train on tasks they generate, so every round must decide which updated model the next round inherits. Current loops such as R-Zero, Agent0, and Skill Self-Play make this decision through the task, admitting tasks that look learnable and inheriting every resulting update. We identify a selection-to-update gap in these loops, where a task that looks learnable need not produce a useful update. Most updates on verified tasks fail to make correct answers more likely, yet these loops inherit them all. HeirCommit freezes the updated model and uses fresh evaluation questions to decide whether to inherit it or retain the current model. EvoHeir separates parameter inheritance from experience inheritance, using current and archived experience to repair failures and preserve successes before final confirmation. Our analysis characterizes selection-induced optimism and decomposes regret into selection, absorption, and confirmation errors. HeirCommit cuts the harmful share of accepted updates by 68-83% relative to random inheritance at the same acceptance rate. Across four backbones, EvoHeir achieves the best mathematics and general-reasoning averages, raising the math average by 5.3% relative to the strongest baseline, Agent0. The framework lets useful experience persist even when the model that produced it is not inherited.
