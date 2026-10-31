---
title: "A-RSI: Adaptive Task Refresh for Zero-Data Multimodal Self-Improvement"
source: "arXiv Papers(cs.AI)"
category: "Research"
score: 78
published: "2026-10-30T12:00:00+08:00"
link: "https://arxiv.org/abs/2610.38568"
tags: ["A-RSI", "任务刷新", "多模态自改进"]
---

# A-RSI: Adaptive Task Refresh for Zero-Data Multimodal Self-Improvement

A-RSI依据训练日志中的奖励变化和准确率刷新任务池，并用可独立校验的自生成多模态题进行自我改进。

[阅读原文](https://arxiv.org/abs/2610.38568)

## 内容

arXiv:2610.38568v1 Announce Type: new
Abstract: Recursive self-improvement requires models not only to acquire useful training experience, but also to decide when their current experience has ceased to be useful. Existing methods often focus on what experience to generate next, while paying less attention to when fresh experience should be introduced. Many also construct training targets through self-consistency or majority voting, making supervision depend on the model's own uncertain predictions. We address these two questions separately: training dynamics determine when to acquire new experience, while the answers to new tasks remain independently checkable. A-RSI monitors reward variation and accuracy in training logs to refresh a task pool when its learning signal declines, without consulting validation or test scores. A static library of model-authored programs produces multimodal questions and derives their reference answers; we specify the task-generation contract, automatically verify chosen properties of the reward and refresh rules, and separately audit the generated answers. The training loop uses no external training examples or human-written answer labels. On the primary eleven-benchmark suite, A-RSI raises the performance average from 57.77 to 61.05 with 800 fresh tasks.
